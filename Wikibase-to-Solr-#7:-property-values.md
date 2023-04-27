To understand the Wikibase to Solr script, it is useful to first understand the Wikibase JSON structure and how it is interpreted inside Ruby.

Here is a simple program which loads the export.json file into a Ruby variable using the JSON library, and then iterates over each item.

Continuing with example #6, we need to extract the property value from the property array safely without breaking the loop. Property values are stored within `mainsnak`-`datavalue`-`value`, which is found within `item`-`claims`-`[Pxx]`.

Example: `item["claims"]["P16"][]["mainsnak"]["datavalue"]["value"]`

    ## import Ruby functions
    require 'json'
    require 'csv'
    require 'date'
    require 'time'
    require 'optparse'

    dir = File.dirname __FILE__
    importJSONfile = File.expand_path 'export.json', dir

    ## Load the import JSON file into a Ruby array
    data = JSON.load_file importJSONfile

    data.each do |item|
      @id = item["id"]
      @keys = item.keys          # ["type", "id", "labels", "descriptions", "aliases", "claims", "sitelinks", "lastrevid"]
      @claims = item["claims"]
      @claims_keys = @claims.keys
      puts "#{@id} #{@claims_keys}"
      @P16 = @claims["P16"]&.first
      p @P16&.keys
      @P16value = @P16.dig "mainsnak", "datavalue", "value"
      p @P16value
    end

If we traverse the array or dig without checking for nil values, it will cause an error:

    wikibase4.rb:22:in `block in <main>': undefined method `dig' for nil:NilClass (NoMethodError)
    @P16value = @P16.dig "mainsnak", "datavalue", "value"
                    ^^^^
    from wikibase4.rb:14:in `each'
    from wikibase4.rb:14:in `<main>'

Since we never know exactly which items will have certain properties empty, we can safely dig with the following line:

    @P16value = @P16&.dig("mainsnak")&.dig("datavalue")&.dig("value")

The resulting output for querying P16 across all items will look like:

    Q1298 ["P16", "P38", "P5", "P6", "P7", "P8", "P9"]
    ["mainsnak", "type", "id", "rank"]
    {"entity-type"=>"item", "numeric-id"=>2, "id"=>"Q2"}
    Q1299 ["P1", "P16", "P2"]
    ["mainsnak", "type", "id", "rank"]
    {"entity-type"=>"item", "numeric-id"=>1, "id"=>"Q1"}
    Q1300 ["P10", "P12", "P14", "P16", "P18", "P19", "P21", "P23", "P29", "P3", "P30", "P32", "P34", "P35", "P41"]
    ["mainsnak", "type", "id", "rank"]
    {"entity-type"=>"item", "numeric-id"=>3, "id"=>"Q3"}

As you can see, in the case of P16, the value we want - Q1, Q2, Q3 - is actually inside another array. This is the case for all properties that reference a Linked Data Authority term. More on this in a later example.

Now we need to reveal the data within each `property` within each `item`:

    ## import Ruby functions
    require 'json'
    require 'csv'
    require 'date'
    require 'time'
    require 'optparse'

    dir = File.dirname __FILE__
    importJSONfile = File.expand_path 'export.json', dir

    ## Load the import JSON file into a Ruby array
    data = JSON.load_file importJSONfile

    data.each do |item|
      @id = item["id"]
      @keys = item.keys          # ["type", "id", "labels", "descriptions", "aliases", "claims", "sitelinks", "lastrevid"]
      @claims = item["claims"]

      puts @id
      @claims.each_key do |property|
        p property
        @propertyArray = @claims.dig(property)&.first
        @propertyValue = @propertyArray.dig "mainsnak", "datavalue", "value"
        puts @propertyValue
      end 
      puts "--"

    end

In this code, no errors are encountered because we are only exploring the keys that are actually present within each item's claims.

    Q1298
    "P16"
    {"entity-type"=>"item", "numeric-id"=>2, "id"=>"Q2"}
    "P38"
    {"time"=>"+2023-03-17T00:00:00Z", "timezone"=>0, "before"=>0, "after"=>0, "precision"=>11, "calendarmodel"=>"http://www.wikidata.org/entity/Q1985727"}
    "P5"
    University of Pennsylvania
    "P6"
    {"entity-type"=>"item", "numeric-id"=>4, "id"=>"Q4"}
    "P7"
    9950583033503681
    "P8"
    Oversize LJS 268
    "P9"
    https://franklin.library.upenn.edu/catalog/FRANKLIN_9950583033503681
    --
    Q1299
    "P1"
    DS199
    "P16"
    {"entity-type"=>"item", "numeric-id"=>1, "id"=>"Q1"}
    "P2"
    {"entity-type"=>"item", "numeric-id"=>1298, "id"=>"Q1298"}
    --
    Q1300
    "P10"
    Kitāb al-Majisṭī
    "P12"
    Almagest.
    "P14"
    Ptolemy, active 2nd century
    "P16"
    {"entity-type"=>"item", "numeric-id"=>3, "id"=>"Q3"}
    "P18"
    Tables (Data)
    "P19"
    Astronomy--Early works to 1800
    "P21"
    Arabic
    "P23"
    1381
    "P29"
    Extent: i, 174, i leaves : paper ; 280 x 215 (220 x 145) mm bound to 280 x 225 mm.
    "P3"
    {"entity-type"=>"item", "numeric-id"=>1299, "id"=>"Q1299"}
    "P30"
    paper
    "P32"
    Many edges and corners of leaves mended with paper.
    "P34"
    {"time"=>"+2023-03-17T00:00:00Z", "timezone"=>0, "before"=>0, "after"=>0, "precision"=>11, "calendarmodel"=>"http://www.wikidata.org/entity/Q1985727"}
    "P35"
    {"time"=>"+2023-03-17T00:00:00Z", "timezone"=>0, "before"=>0, "after"=>0, "precision"=>11, "calendarmodel"=>"http://www.wikidata.org/entity/Q1985727"}
    "P41"
    https://colenda.library.upenn.edu/phalt/iiif/2/81431-p3ff3m111/manifest
    --

Note the variety of data contained within the property value:

1. A string, e.g. `Many edges and corners of leaves mended with paper.`
2. A time array, e.g. `{"time"=>"+2023-03-17T00:00:00Z", "timezone"=>0, "before"=>0, "after"=>0, "precision"=>11, "calendarmodel"=>"http://www.wikidata.org/entity/Q1985727"}`
3. A Linked Data Authority term reference, e.g. `{"entity-type"=>"item", "numeric-id"=>4, "id"=>"Q4"}`