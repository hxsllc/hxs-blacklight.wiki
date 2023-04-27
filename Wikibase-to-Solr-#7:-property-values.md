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