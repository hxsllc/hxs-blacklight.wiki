To understand the Wikibase to Solr script, it is useful to first understand the Wikibase JSON structure and how it is interpreted inside Ruby.

Here is a simple program which loads the export.json file into a Ruby variable using the JSON library, and then iterates over each item.

Continuing with example #5, we can parse the entire item set (JSON file) and safely investigate a property without breaking the loop.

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
    end

The output will look like this:

    Q1298 ["P16", "P38", "P5", "P6", "P7", "P8", "P9"]
    ["mainsnak", "type", "id", "rank"]
    Q1299 ["P1", "P16", "P2"]
    ["mainsnak", "type", "id", "rank"]
    Q1300 ["P10", "P12", "P14", "P16", "P18", "P19", "P21", "P23", "P29", "P3", "P30", "P32", "P34", "P35", "P41"]
    ["mainsnak", "type", "id", "rank"]

All property arrays contain the same top-level keys: `mainsnak`, `type`, `id`, and `rank`.