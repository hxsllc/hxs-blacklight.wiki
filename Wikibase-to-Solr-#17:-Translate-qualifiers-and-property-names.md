## RUBY FUNCTIONS
```
    require 'json'
    require 'csv'
    require 'date'
    require 'time'
    require 'optparse'
    require 'debug'
```
## CONSTANTS
```
    ID_DS_ID                                 = "P1"
    ID_MANUSCRIPT_HOLDING                    = "P2"
    ID_DESCRIBED_MANUSCRIPT                  = "P3"
    ID_HOLDING_INSTITUTION_IN_AUTHORITY_FILE = "P4"
    ID_HOLDING_INSTITUTION_AS_RECORDED       = "P5"
    ID_HOLDING_STATUS                        = "P6"
    ID_INSTITUTIONAL_ID                      = "P7"
    ID_SHELFMARK                             = "P8"
    ID_LINK_TO_INSTITUTIONAL_RECORD          = "P9"
    ID_TITLE_AS_RECORDED                     = "P10"
    ID_STANDARD_TITLE                        = "P11"
    ID_UNIFORM_TITLE_AS_RECORDED             = "P12"
    ID_IN_ORIGINAL_SCRIPT                    = "P13"
    ID_ASSOCIATED_NAME_AS_RECORDED           = "P14"
    ID_ROLE_IN_AUTHORITY_FILE                = "P15"
    ID_INSTANCE_OF                           = "P16"
    ID_NAME_IN_AUTHORITY_FILE                = "P17"
    ID_GENRE_AS_RECORDED                     = "P18"
    ID_SUBJECT_AS_RECORDED                   = "P19"
    ID_TERM_IN_AUTHORITY_FILE                = "P20"
    ID_LANGUAGE_AS_RECORDED                  = "P21"
    ID_LANGUAGE_IN_AUTHORITY_FILE            = "P22"
    ID_PRODUCTION_DATE_AS_RECORDED           = "P23"
    ID_PRODUCTION_CENTURY_IN_AUTHORITY_FILE  = "P24"
    ID_CENTURY                               = "P25"
    ID_DATED                                 = "P26"
    ID_PRODUCTION_PLACE_AS_RECORDED          = "P27"
    ID_PLACE_IN_AUTHORITY_FILE               = "P28"
    ID_PHYSICAL_DESCRIPTION                  = "P29"
    ID_MATERIAL_AS_RECORDED                  = "P30"
    ID_MATERIAL_IN_AUTHORITY_FILE            = "P31"
    ID_NOTE                                  = "P32"
    ID_ACKNOWLEDGEMENTS                      = "P33"
    ID_DATE_ADDED                            = "P34"
    ID_DATE_LAST_UPDATED                     = "P35"
    ID_LATEST_DATE                           = "P36"
    ID_EARLIEST_DATE                         = "P37"
    ID_START_TIME                            = "P38"
    ID_END_TIME                              = "P39"
    ID_EXTERNAL_IDENTIFIER                   = "P40"
    ID_IIIF_MANIFEST                         = "P41"
    ID_WIKIDATA_QID                          = "P42"
    ID_VIAF_ID                               = "P43"
    ID_EXTERNAL_URI                          = "P44"
    ID_EQUIVALENT_PROPERTY                   = "P45"
    ID_FORMATTER_URL                         = "P46"
    ID_SUBCLASS_OF                           = "P47"
    ID_AUTHOR                                = "P1000"
    ID_OWNER                                 = "P1001"
    ID_SCRIBE                                = "P1002"
    ID_ARTIST                                = "P1003"
```
## HELPER METHODS
```
    ##
    # For either an Item, a claim property, or a qualifier property, return the value
    # specified by 'type'. This method works nested hashes with the structure:
    # 
    #   data['mainsnak']['datavalue']['value']
    #
    # or
    #
    #   data['datavalue']['value']
    #
    # If 'type' == 'value', return the result of the ['datavalue']['value'] chain;
    # otherwise, return 'value'.
    #
    # Any string will work for `type`. The only special ‘type' is `value`, which returns the 
    # whatever is returned by the ‘value’ key. The property value types in the DS Wikibase 
    # JSON are:
    #
    #   'entity-type'
    #   'numeric-id'
    #   'id'
    #   'time'
    #   'timezone'
    #   'before'
    #   'after'
    #   'precision'
    #   'calendarmodel'
    #
    # @param [Hash] data item or claim property or qualifier property
    # @param [String] type the value type to be returned
    # @return [Hash,String] the result of extracting the nested data specified by type
    def get_value_by_type(data, type)
      return unless data.instance_of?(Hash)

      # if `data` has a 'mainsnak', then we need to get the nested hash with a
      # 'datavalue', 'value' chain; otherwise, we assume 'data' is a hash
      # with a 'datavalue', 'chain'
      datavalue_hash = data['mainsnak'] || data

      # Be safe anyway: make sure 'datavalue_hash' isn't nil
      return unless datavalue_hash

      # {"snaktype"=>"value", "property"=>"P16", "datavalue"=>{"value"=>{"entity-type"=>"item", "numeric-id"=>3, "id"=>"Q3"}, "type"=>"wikibase-entityid"}, "datatype"=>"wikibase-item"}

      # if I'm right that everything at this point is a hash with a 'datavalue', 'value'
      # chain, then the following will **always** return a hash or a string; but, to be 
      # safe, make sure value is a hash if `#dig(...)` returns `nil`
      value = datavalue_hash.dig('datavalue', 'value') || {}

      return value if type == 'value'

      value[type]    
    end

    ##
    # Get the Wikibase 'instance of’ QID if there’s ‘P16’ ‘instance_of’ claim, if present.
    # Otherwise, return 'nil’. 
    #
    # Example:
    # 
    #  JSON structure:
    #
    #      "claims":
    #      {
    #          "P16":
    #          [
    #              {
    #                  "mainsnak":
    #                  {
    #                      "snaktype": "value",
    #                      "property": "P16",
    #                      "datavalue":
    #                      {
    #                          "value":
    #                          {
    #                              "entity-type": "item",
    #                              "numeric-id": 17,
    #                              "id": "Q17"
    #                          },
    #                          "type": "wikibase-entityid"
    #                      },
    #                      "datatype": "wikibase-item"
    #                  },
    #                  "type": "statement",
    #                  "id": "Q18$37029DB4-8D1C-4F47-BCBB-26F0C41F1046",
    #                  "rank": "normal"
    #              }
    #          ],
    #          // ... etc. ...
    #      },
    #
    #     instance_of = get_instance_of(claims_array) # => ‘Q17'

    def get_first_instance_of(claims)

      return unless claims.instance_of?(Hash)
      return unless claims[ID_INSTANCE_OF]
      return if claims[ID_INSTANCE_OF].empty?

      # each claim property is an array, get the first one 
      claim = claims[ID_INSTANCE_OF].first

      #claim.dig('mainsnak', 'datavalue', 'value', 'numeric-id')
      get_value_by_type(claim, 'numeric-id')
    end

    def get_first_wikidata_id(claims)
      return unless has_wikidata_id(claims)

      # each claim property is an array, get the first one 
      claim = claims[ID_WIKIDATA_QID].first

      #claim.dig('mainsnak', 'datavalue', 'value')
      get_value_by_type(claim, 'value')
    end    

    def has_wikidata_id(claims)
      return unless claims.instance_of?(Hash)
      return unless claims[ID_WIKIDATA_QID]
      return if claims[ID_WIKIDATA_QID].empty?

      return true
    end    

    def get_first_external_uri(claims)
      return unless has_external_uri(claims)

      # each claim property is an array, get the first one 
      claim = claims[ID_EXTERNAL_URI].first

      #claim.dig('mainsnak', 'datavalue', 'value')
      get_value_by_type(claim, 'value')
    end       

    def has_external_uri(claims)
      return unless claims.instance_of?(Hash)
      return unless claims[ID_EXTERNAL_URI]
      return if claims[ID_EXTERNAL_URI].empty?

      return true
    end     

    def transform_item_property_value(itemPropertyValue)
      get_hash_value itemPropertyValue
    end

    def transform_item_qualifier_value(itemQualifierValue) 

        # When the hash has an "id" field, we want that (it is the Q-id, e.g. Q1, Q942)
        qualifierPropertyValue = get_hash_value(itemQualifierValue) if itemQualifierValue&.dig("id")

        # When the hash has a "time" field, we want that value
        qualifierPropertyValue = get_hash_value(itemQualifierValue) if itemQualifierValue&.dig("time")

        return qualifierPropertyValue

    end


    def transform_name_as_recorded(propertyValue,qualifierValues)

        ## Store Wikibase item ID (e.g. Q942) in the Solr document for reference
        # solr_create item_ID, "qid_meta", item_ID

        # "P14" property has qualifiers {0=>{"P15"=>"Former owner"}, 1=>{"P17"=>"Dean of Lukirch"}, 2=>{"P17"=>"Buxheim Charterhouse"}, 3=>{"P17"=>"Hugo Philipp Waldbott-Bassenheim"}, 4=>{"P17"=>"Adolph Sutro"}}
        qualifierValues.each do |qualifierInstance|
            qualifierInstance.each do |qualifierID,qualifierValue| # qualifier => qualifierArray
                @role = qualifierValue if qualifierID==ID_ROLE_IN_AUTHORITY_FILE
            end
        end

        # solrLinkedDataValue = 
        # "{\"PV\":\"Pseudo Phalaris\",\"QL\":\"Pseudo-Phalaris\",\"QU\":\"https://www.wikidata.org/wiki/Q101173400\"}"
    end

    def label(id)
      $item_LABELS[id] || id
    end

    def get_hash_value(value)
      return value unless value.is_a? Hash
      return label value['id'] if value.key? 'id'
      return value['time'] if value.key? 'time'

      value
    end

    def get_hash_uri(value)
      if value.is_a?(Hash)
        if value["id"]
          item_VALUE_ID = value["id"]
          item_VALUE = $item_LABELS[item_VALUE_ID]
          item_URI = $item_URIS[item_VALUE_ID]
        elsif value["time"]
          item_VALUE = value["time"]
        end 
      end
      return item_URI
    end

    def ruby_format(value)
        #str = value.is_a?(Array) || value.is_a?(Hash) ? JSON.generate(value) : value
        str = value
        str.is_a?(String) ? str.unicode_normalize : str
    end

    def ruby_create(id, fieldname, value)
        formatted = ruby_format value
        $ruby_OBJECTS[id] ||= {}
        $ruby_OBJECTS[id][fieldname] ||= []
        $ruby_OBJECTS[id][fieldname] << formatted unless $ruby_OBJECTS[id][fieldname].include? formatted
    end
```
## INPUT / OUTPUT CONFIGURATION
```
    dir = File.dirname __FILE__
    importJSONfile = File.expand_path 'export-2024-02-06.json', dir
    importPropertyFile = File.expand_path 'solr-property-names.csv', dir
```
## LOAD DATA
```
    data = JSON.load_file importJSONfile
```
## POPULATE LOOKUP ARRAYS (Wikibase items with INSTANCE_OF = Q4-Q17)
```
    $property_NAMES={}
    $item_LABELS = {}
    $item_URIS = {}
```
## LOAD PROPERTY NAMES 
```
    CSV.foreach(importPropertyFile, col_sep: ",", liberal_parsing: true) do |line|
        @propertyName = line[0]
        $property_NAMES[@propertyName] = line[1]
    end
```
## POPULATE LOOKUP ARRAYS
```
    ## LOOP through every item from the Wikibase JSON export to populate item_LABELS and item_URIS
    data.each do |item|

      ## item.keys = ["type", "id", "labels", "descriptions", "aliases", "claims", "sitelinks", "lastrevid"]

      ## Retrieve the item ID (value)
      item_ID = item["id"]

      ## Retrieve the item claims (deep array)
      item_CLAIMS = item["claims"]

      ## Retrieve the ID_INSTANCE_OF (deep dig into claims via get_first_instance_of method)
      item_INSTANCE_OF = get_first_instance_of item_CLAIMS

      # Wikibase items with an ID_INSTANCE_OF = Q4-Q17 contain "lookup values" that we want to use when constructing the Solr item
      if item_INSTANCE_OF.nil? || item_INSTANCE_OF.between?(4,17) then

          # Construct reference arrays for filling in Q-entity values in the main loop
          
          # Labels are the text string values associated with every item, which we often use in the Solr item values
          $item_LABELS[item_ID] = item["labels"]["en"]["value"]

          # URI's are the Linked Data entity URLs, generally terms from Linked Data Authority's such as VIAF
          has_external_uri(item_CLAIMS) ? $item_URIS[item_ID] = get_first_external_uri(item_CLAIMS): nil

          # Wikidata ID properties are not being stored with the full URL, so we have to append the a base URL to the stored value
          has_wikidata_id(item_CLAIMS) ? $item_URIS[item_ID] = "https://www.wikidata.org/wiki/" + get_first_wikidata_id(item_CLAIMS): nil

      end
    end
```
## CONSTRUCT RUBY OBJECTS 
```
    ## Wikibase items with INSTANCE_OF = Q1-Q3\
    ## Extract all values from Wikibase JSON into a Ruby hash
    $ruby_OBJECTS = {}
    ## Used to combine e.g. Q482 + Q483 + Q484 into a single object (document)
    combined_ITEM_ID = ""
    ## name_ROLE is used to transform qualifier role values into new Solr field name
    name_role = ""

    i = 1

    ## Loop through every item from the Wikibase JSON export to generate Solr items
    data.each do |item|

      ## item.keys = ["type", "id", "labels", "descriptions", "aliases", "claims", "sitelinks", "lastrevid"]

      ## Retrieve the item ID (value)
      item_ID = item["id"]

      ## Retrieve the item claims (deep array)
      item_CLAIMS = item["claims"]

      ## Retrieve the ID_INSTANCE_OF (deep dig into claims via get_first_instance_of method)
      item_INSTANCE_OF = get_first_instance_of item_CLAIMS

      ## Unlikely, but if there are no claims, skip to the next item
      next if item_CLAIMS.empty?
      next if item_INSTANCE_OF.nil?

      # Wikibase items with an ID_INSTANCE_OF = Q1-Q3 contain the manuscript data that we want to use when constructing the Solr item
      next unless item_INSTANCE_OF.between?(1,3)

      # Wikibase item claims array contains an arbitrary list of property ID's (P1-P47)     
      item_CLAIMS.each_key do |propertyID|

        # Each property ID has an array with zero, one, or many values
        item_PROPERTY_ARRAY = item_CLAIMS.dig propertyID

        # Skip ahead if the array has zero elements/data in it
        next if item_PROPERTY_ARRAY.nil?

        # Loop through each instance of a property
        item_PROPERTY_ARRAY.each do |propertyInstance|

            # Retrieve the actual text string value (or Q-entity reference) that we use for the Solr item
            item_PROPERTY_VALUE = propertyInstance&.dig "mainsnak", "datavalue", "value"

            # When the retrieved value is a hash/array, that means we have to dig one level further to retrieve the value we want
            # Translation logic for PROPERTY values that are not a text string in datavalue-value are slightly different than qualifiers
            item_PROPERTY_VALUE = transform_item_property_value item_PROPERTY_VALUE if item_PROPERTY_VALUE.is_a?(Hash)

            if propertyID == "P16" && item_PROPERTY_VALUE == "Holding" then combined_ITEM_ID = item_ID end
            if propertyID == "P2" then combined_ITEM_ID = item_PROPERTY_VALUE end
            if propertyID == "P3" then combined_ITEM_ID = combined_ITEM_ID end
            ## Store Wikibase item ID (e.g. Q942) in the Solr document for reference
            ruby_create combined_ITEM_ID, "QID", item_ID

            # Each property ID may be further described by an array of qualifiers, which are properties
            item_PROPERTY_QUALIFIERS = propertyInstance.dig "qualifiers"

            # MAYBE NOT - Store the property value in the Solr object, whether it has qualifiers or not
            # ruby_create combined_ITEM_ID, $property_NAMES[propertyID], item_PROPERTY_VALUE 

            # Store the property value in the Solr object ONLY if it does not have a qualifier 
            ruby_create combined_ITEM_ID, $property_NAMES[propertyID], item_PROPERTY_VALUE if item_PROPERTY_QUALIFIERS.nil?  
            
            # Skip the qualifiers loop if there are no qualifiers
            next if item_PROPERTY_QUALIFIERS.nil?  

            # Initiate a hash to hold all qualifiers of a particular property, for transformation logic at the end
            qualifier_VALUES = {}
            qualifierCount = 0

            # Loop through each qualifier ID in the qualifier array
            item_PROPERTY_QUALIFIERS.each do |qualifier,qualifierArray| # qualifier => qualifierArray

                # Each qualifier may have multiple instances of data within it, e.g. multiple authors
                qualifierArray.each do |qualifierInstance|

                    # Retrieve the value that we use for the Solr item
                    item_PROPERTY_QUALIFIER_VALUE = qualifierInstance&.dig "datavalue", "value"

                    # puts item_PROPERTY_QUALIFIER_VALUE
                    # {"entity-type"=>"item", "numeric-id"=>374, "id"=>"Q374"}
                    # {"entity-type"=>"item", "numeric-id"=>18, "id"=>"Q18"}
                    # {"entity-type"=>"item", "numeric-id"=>375, "id"=>"Q375"}

                    # When the retrieved value is a hash/array, that means we have to dig one level further to retrieve the value we want
                    # Translation logic for QUALIFIER VALUES that are not a text string in datavalue-value are slightly different than qualifiers
                    item_PROPERTY_QUALIFIER_VALUE_URI = get_hash_uri(item_PROPERTY_QUALIFIER_VALUE) if item_PROPERTY_QUALIFIER_VALUE.is_a?(Hash) && item_PROPERTY_QUALIFIER_VALUE&.dig("id")
                    item_PROPERTY_QUALIFIER_VALUE = transform_item_qualifier_value item_PROPERTY_QUALIFIER_VALUE if item_PROPERTY_QUALIFIER_VALUE.is_a?(Hash)

                    # puts propertyID
                    # puts qualifier
                    # puts item_PROPERTY_QUALIFIER_VALUE
                    # puts item_PROPERTY_QUALIFIER_VALUE_URI
                    # P5
                    # P4
                    # University of Pennsylvania
                    # https://www.wikidata.org/wiki/Q49117

                    next if item_PROPERTY_QUALIFIER_VALUE.nil?

                    ## MOVE BUSINESS LOGIC TO A METHOD ??
                    ## QUALIFIERS requiring transformation (business logic) ==> item_PROPERTY_QUALIFIER_VALUE

                    ## TIME VALUE TRANSFORMATION
                        # P24 ID_PRODUCTION_CENTURY_IN_AUTHORITY_FILE - expected to only occur once per property (P23)
                        # P25 ID_CENTURY - expected to only occur once per property (P23)
                        # P36 ID_LATEST_DATE - expected to only occur once per property (P23)
                        # P37 ID_EARLIEST_DATE - expected to only occur once per property (P23)      

                    ## BEFORE
                        #"P23"=>
                        #["1496",
                        # {"P25"=>"+1401-01-01T00:00:00Z"},
                        # {"P24"=>
                        #   [{"fifteenth century (dates CE)"=>
                        #      "http://vocab.getty.edu/aat/300404465"}]},
                        # {"P37"=>"+1496-01-01T00:00:00Z"},
                        # {"P36"=>"+1496-12-31T00:00:00Z"}],   

                    ## AFTER
                        #"P23"=>
                        #["1496",
                        # {"P25"=>1401},
                        # {"P24"=>
                        #   [{"fifteenth century (dates CE)"=>
                        #      "http://vocab.getty.edu/aat/300404465"}]},
                        # {"P37"=>1496},
                        # {"P36"=>1496}],

                    ## SOLR JSON
                        #"date_facet": [
                        #  "fifteenth century (dates CE)"
                        #],
                        #"century_int": [
                        #  1401
                        #],
                        #"earliest_int": [
                        #  1450
                        #],
                        #"latest_int": [
                        #  1475
                        #],

                    item_PROPERTY_QUALIFIER_VALUE = Time.parse(item_PROPERTY_QUALIFIER_VALUE).year if propertyID == "P23" && %w[ P25 P36 P37 ].include?(qualifier)
                    
                    ## MULTIPLE LD VALUES INSIDE QUALIFIER EXPECTED
                    #if %w[ P10 P18 P19 P21 P27 P30 ].include? qualifier                  
                        # P17 ID_NAME_IN_AUTHORITY_FILE - can occur MORE THAN ONCE per property (P14)

                        #"P18"=>
                        #["Legal documents",
                        # {"P20"=>[{"legal documents"=>"http://vocab.getty.edu/aat/300027590"}]},
                        # "Deeds",
                        # {"P20"=>[{"deeds"=>"http://vocab.getty.edu/aat/300027249"}]},
                        # "Seals (artifacts)",
                        # {"P20"=>[{"seals (artifacts)"=>"http://vocab.getty.edu/aat/300028877"}]},
                        # "Manuscripts, Latin",
                        # {"P20"=>[{"Manuscripts, Latin"=>"http://id.worldcat.org/fast/1008395"}]},
                        # "Manuscripts, Medieval",
                        # {"P20"=>
                        #   [{"Manuscripts, Medieval"=>"http://id.worldcat.org/fast/1008422"}]}],

                        #"P19"=>
                        # => ["Windmills--England--History",
                        # =>    {"P20"=>[{"Windmills"=>"http://id.worldcat.org/fast/1175762"}]},
                        # =>    {"P20"=>[{"England"=>"http://id.worldcat.org/fast/1219920"}]},
                        # =>    {"P20"=>[{"History"=>"http://id.worldcat.org/fast/1411628"}]},
                        # "Real property--England--Suffolk",
                        # =>    {"P20"=>[{"Real property"=>"http://id.worldcat.org/fast/1091096"}]},
                        # =>    {"P20"=>[{"England--Suffolk"=>"http://id.worldcat.org/fast/1212535"}]},
                        # "Windmills",
                        # "Real property",
                        # "History",
                        # "England",
                        # "England--Suffolk"],

                        #"P27"=>
                        #["[Provence or Spain],",
                        # {"P28"=>[{"Provence"=>"http://vocab.getty.edu/tgn/7012209"}]},
                        # {"P28"=>[{"Spain"=>"http://vocab.getty.edu/tgn/1000095"}]}],

                    if %w[ P15 P17 ].include? qualifier  

                        #"P14"=>
                        #["Mariensüss, Bartholomäus, -1504",
                        # {"P15"=>[{"Author"=>"http://vocab.getty.edu/aat/300025492"}]},
                        # {"P17"=>
                        #   [{"Bartholomäus Mariensüss"=>
                        #      "https://www.wikidata.org/wiki/Q114242413"}]},
                        # "Alleyn, James",
                        # {"P15"=>[{"Former owner"=>"http://vocab.getty.edu/aat/300203630"}]},
                        # {"P17"=>
                        #   [{"Sir James Alleyn"=>"https://www.wikidata.org/wiki/Q56063918"}]},
                        # "Stanitz, John D",
                        # {"P17"=>
                        #   [{"John D. Stanitz"=>"https://www.wikidata.org/wiki/Q114242546"}]}],

                        #P14
                        #P15
                        #Author
                        #http://vocab.getty.edu/aat/300025492
                        #P14
                        #P17
                        #Bartholomäus Mariensüss
                        #https://www.wikidata.org/wiki/Q114242413
                        #P14
                        #P15
                        #Former owner
                        #http://vocab.getty.edu/aat/300203630
                        #P14
                        #P17
                        #Sir James Alleyn
                        #https://www.wikidata.org/wiki/Q56063918
                        #P14
                        #P15
                        #Former owner
                        #http://vocab.getty.edu/aat/300203630
                        #P14
                        #P17
                        #John D. Stanitz
                        #https://www.wikidata.org/wiki/Q114242546                        
                        
                        name_role = item_PROPERTY_QUALIFIER_VALUE if qualifier == "P15" 
                        if qualifier == "P17" then                 
                            name_property = "P1000" if name_role == "Author"
                            name_property = "P1001" if name_role == "Former owner"
                            name_property = "P1002" if name_role == "Scribe"
                            name_property = "P1003" if name_role == "Artist"
                            qualifier_KEYVAL = {}
                            qualifier_KEYVAL[item_PROPERTY_VALUE] = [item_PROPERTY_QUALIFIER_VALUE => item_PROPERTY_QUALIFIER_VALUE_URI]
                            ruby_create combined_ITEM_ID, $property_NAMES[name_property], qualifier_KEYVAL
                        end

                    else
                        qualifier_KEYVAL = {}
                        qualifier_KEYVAL[item_PROPERTY_VALUE] = item_PROPERTY_QUALIFIER_VALUE ## INSERT BUSINESS LOGIC METHOD HERE ??
                        qualifier_KEYVAL[item_PROPERTY_VALUE] = [item_PROPERTY_QUALIFIER_VALUE => item_PROPERTY_QUALIFIER_VALUE_URI] if item_PROPERTY_QUALIFIER_VALUE_URI
                        ruby_create combined_ITEM_ID, $property_NAMES[qualifier], qualifier_KEYVAL
                    end
                    #qualifier_VALUES[qualifierCount] = qualifier_KEYVAL 
                    #qualifierCount = qualifierCount + 1

                end
                # end qualifier instances evaluation

            end
            # end qualifier evaluation

            # If no qualifiers, then we can store the property value in the Solr object
            #solr_create item_ID, propertyID, item_PROPERTY_VALUE if item_PROPERTY_QUALIFIERS 
            #solr_create item_ID, propertyID, qualifier_VALUES if item_PROPERTY_QUALIFIERS

            # qualifier_VALUES data samples - property X has qualifiers $q_VALUES
            # "P5" property has qualifiers {0=>{"P4"=>"State of California"}}
            # "P10" property has qualifiers {0=>{"P11"=>"Sermons for the temporale"}}
            # "P14" property has qualifiers {0=>{"P15"=>"Former owner"}, 1=>{"P17"=>"Dean of Lukirch"}, 2=>{"P17"=>"Buxheim Charterhouse"}, 3=>{"P17"=>"Hugo Philipp Waldbott-Bassenheim"}, 4=>{"P17"=>"Adolph Sutro"}}
            # "P21" property has qualifiers {0=>{"P22"=>"Latin"}}
            # "P23" property has qualifiers {0=>{"P25"=>"+1401-01-01T00:00:00Z"}, 1=>{"P24"=>"fifteenth century (dates CE)"}, 2=>{"P37"=>"+1450-01-01T00:00:00Z"}, 3=>{"P36"=>"+1475-12-31T00:00:00Z"}}
            # "P27" property has qualifiers {0=>{"P28"=>"Italy"}, 1=>{"P28"=>"Lombardy"}}

            # Helper methods that apply transfomation logic per property
            # transform_name_as_recorded(item_PROPERTY_VALUE, qualifier_VALUES) if propertyID=="P14" 

        end
        # end property array evaluation
        
      end 
      # end item claims evaluation
      i += 1
      break if i > 3
    end

    pp $ruby_OBJECTS
```
## OUTPUT
```
{"Q482"=>
  {"QID"=>["Q482", "Q483", "Q484"],
   "instance_of"=>["Holding", "Manuscript", "DS 2.0 Record"],
   "start_time"=>["+2022-12-23T00:00:00Z"],
   "institution_authority"=>[{"University of Pennsylvania"=>[{"University of Pennsylvania"=>"https://www.wikidata.org/wiki/Q49117"}]}],
   "holding_status"=>["Current"],
   "institutional_id"=>["9950320043503681"],
   "shelfmark"=>["LJS 191"],
   "institutional_record"=>["https://franklin.library.upenn.edu/catalog/FRANKLIN_9950320043503681"],
   "id"=>["DS101"],
   "manuscript_holding"=>["Q482"],
   "title"=>["Commentary on the Ephemerides of Regiomontanus"],
   "author"=>[{"Mariensüss, Bartholomäus, -1504"=>[{"Bartholomäus Mariensüss"=>"https://www.wikidata.org/wiki/Q114242413"}]}],
   "owner"=>
    [{"Alleyn, James"=>[{"Sir James Alleyn"=>"https://www.wikidata.org/wiki/Q56063918"}]},
     {"Stanitz, John D"=>[{"John D. Stanitz"=>"https://www.wikidata.org/wiki/Q114242546"}]}],
   "term"=>
    [{"Codices (bound manuscripts)"=>[{"codices (bound manuscripts)"=>"http://vocab.getty.edu/aat/300224200"}]},
     {"Commentaries"=>[{"commentaries"=>"http://vocab.getty.edu/aat/300026098"}]},
     {"Tables (documents)"=>[{"tables (documents)"=>"http://vocab.getty.edu/aat/300027364"}]},
     {"Treatises"=>[{"treatises"=>"http://vocab.getty.edu/aat/300026681"}]},
     {"Manuscripts, Renaissance"=>[{"Manuscripts, Renaissance"=>"http://id.worldcat.org/fast/1008472"}]},
     {"Manuscripts, English (Middle)--15th century"=>[{"Manuscripts, English (Middle)"=>"http://id.worldcat.org/fast/1008329"}]},
     {"Manuscripts, English (Middle)--15th century"=>[{"Fifteenth century"=>"http://id.worldcat.org/fast/923962"}]},
     {"Astrology"=>[{"Astrology"=>"http://id.worldcat.org/fast/819398"}]},
     {"Astrology--Early works to 1800"=>[{"Astrology"=>"http://id.worldcat.org/fast/819398"}]},
     {"Astrology--Early works to 1800"=>[{"Early works"=>"http://id.worldcat.org/fast/1411636"}]},
     {"Astronomy--Early works to 1800"=>[{"Astronomy"=>"http://id.worldcat.org/fast/819673"}]},
     {"Astronomy--Early works to 1800"=>[{"Early works"=>"http://id.worldcat.org/fast/1411636"}]},
     {"Astronomy"=>[{"Astronomy"=>"http://id.worldcat.org/fast/819673"}]},
     {"Ephemerides"=>[{"Ephemerides"=>"http://id.worldcat.org/fast/913680"}]},
     {"Ephemerides--Early works to 1800"=>[{"Ephemerides"=>"http://id.worldcat.org/fast/913680"}]},
     {"Ephemerides--Early works to 1800"=>[{"Early works"=>"http://id.worldcat.org/fast/1411636"}]}],
   "language"=>[{"Middle English"=>[{"Middle English"=>"https://www.wikidata.org/wiki/Q36395"}]}],
   "century"=>[{"1496"=>1401}],
   "century_recorded"=>[{"1496"=>[{"fifteenth century (dates CE)"=>"http://vocab.getty.edu/aat/300404465"}]}],
   "earliest"=>[{"1496"=>1496}],
   "latest"=>[{"1496"=>1496}],
   "physical_description"=>["Extent: 18 leaves : paper ; 190 x 140 (170 x 112) mm bound to 197 x 150 mm."],
   "described_manuscript"=>["Q483"],
   "material"=>[{"paper"=>[{"Paper"=>"http://vocab.getty.edu/aat/300014109"}]}],
   "note"=>
    ["The first part of Bute MS 13 (f. 1r-46v), including a copy of Chaucer's Treatise on the astrolabe, was purchased after 1988 by Shozo Asahata (Nara, Japan), current location unknown (Kurtz and Voigts).",
     "Ms. codex.",
     "Title supplied by cataloger (Kurtz and Voigts)."],
   "date_added"=>["+2022-12-23T00:00:00Z"],
   "date_updated"=>["+2022-12-23T00:00:00Z"],
   "iiif_manifest"=>["https://colenda.library.upenn.edu/phalt/iiif/2/81431-p3g63j/manifest"],
   "dated"=>["Dated"]}}
```