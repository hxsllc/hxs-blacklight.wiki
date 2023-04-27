To understand the Wikibase to Solr script, it is useful to first understand the Wikibase JSON structure and how it is interpreted inside Ruby.

Here is a simple program which loads the export.json file into a Ruby variable using the JSON library, and then iterates over each item.

Building on example #3, we add `instance of` to identify what type of entity each item is. Inside the DS2.0 Wikibase, it is "property 16" or P16.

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
      @P16 = item.dig "claims", "P16"
      @instance_of = @P16&.first&.dig "mainsnak", "datavalue", "value", "id"     
      puts "#{@id} #{@instance_of} #{@keys}"
    end

The output will look like this:

    ...
    Q18 Q17 ["type", "id", "labels", "descriptions", "aliases", "claims", "sitelinks", "lastrevid"]
    Q19 Q17 ["type", "id", "labels", "descriptions", "aliases", "claims", "sitelinks", "lastrevid"]
    Q20 Q17 ["type", "id", "labels", "descriptions", "aliases", "claims", "sitelinks", "lastrevid"]
    ...
    Q1298 Q2 ["type", "id", "labels", "descriptions", "aliases", "claims", "sitelinks", "lastrevid"]
    Q1299 Q1 ["type", "id", "labels", "descriptions", "aliases", "claims", "sitelinks", "lastrevid"]
    Q1300 Q3 ["type", "id", "labels", "descriptions", "aliases", "claims", "sitelinks", "lastrevid"]