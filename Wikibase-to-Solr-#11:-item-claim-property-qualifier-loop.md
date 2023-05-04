In this completed loop script, every single value that we want to process or extract from the Wikibase JSON export is expressed/available via the below variables.

- `item_ID`
- `item_CLAIMS` contains `propertyID`
- `item_PROPERTY_ARRAY` is an array of data for a particular `propertyID` which contains one or many `propertyInstance` elements
- `item_PROPERTY_VALUE` is the value of the `propertyInstance`, which may be a string or an array/hash depending on the property
- `item_PROPERTY_QUALIFIERS` is an array of sub-properties for a particular `propertyID`, containing one or many `qualifier`=>`qualifierArray` elements
- `item_PROPERTY_QUALIFIER_VALUE` is the value of the `qualifierInstance`, which may be a string or an array/hash depending on the property

The script utilizes these more meaningful names which relate to the Wikibase data structure.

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

    ## Loop through every item from the Wikibase JSON export
    data.each do |item|

      ## Retrieve the item ID
      ## item.keys = ["type", "id", "labels", "descriptions", "aliases", "claims", "sitelinks", "lastrevid"]
      item_ID = item["id"]
      item_CLAIMS = item["claims"]

      puts item_ID

      next if item_CLAIMS.empty?
      item_CLAIMS.each_key do |propertyID|

        puts propertyID

        item_PROPERTY_ARRAY = item_CLAIMS.dig propertyID

        next if item_PROPERTY_ARRAY.nil?
        item_PROPERTY_ARRAY.each do |propertyInstance|

            item_PROPERTY_VALUE = propertyInstance&.dig "mainsnak", "datavalue", "value"

            if item_PROPERTY_VALUE.is_a?(Hash)
                puts "This property value is a hash."
            end
            puts item_PROPERTY_VALUE

            item_PROPERTY_QUALIFIERS = propertyInstance.dig "qualifiers"
            next if item_PROPERTY_QUALIFIERS.nil?
            item_PROPERTY_QUALIFIERS.each do |qualifier,qualifierArray| # qualifier => qualifierArray

                qualifierArray.each do |qualifierInstance|

                    item_PROPERTY_QUALIFIER_VALUE = qualifierInstance&.dig "datavalue", "value"

                    # INSERT BUSINESS LOGIC
                    # USE PROPERTY NAMES INSTEAD OF P-VALUES
                    # STANDARD CASE AND THEN EXCEPTIONS

                end
            end

            # INSERT BUSINESS LOGIC WHEN NO QUALIFIERS
            # USE PROPERT NAMES INSTEAD OF P-VALUES
            # STANDARD CASE AND THEN EXCEPTIONS

        end
      end 
    end

The output of this script shows each item ID, each property ID, and its value. Note the cases where the values are not a string but an array.

    Q788
    P16
    This property value is a hash.
    {"entity-type"=>"item", "numeric-id"=>2, "id"=>"Q2"}
    P38
    This property value is a hash.
    {"time"=>"+2023-02-03T00:00:00Z", "timezone"=>0, "before"=>0, "after"=>0, "precision"=>11, "calendarmodel"=>"http://www.wikidata.org/entity/Q1985727"}
    P5
    Conception Abbey and Seminary
    P6
    This property value is a hash.
    {"entity-type"=>"item", "numeric-id"=>4, "id"=>"Q4"}
    P8
    CA 37
    Q789
    P1
    DS196
    P16
    This property value is a hash.
    {"entity-type"=>"item", "numeric-id"=>1, "id"=>"Q1"}
    P2
    This property value is a hash.
    {"entity-type"=>"item", "numeric-id"=>788, "id"=>"Q788"}
    Q790
    P10
    Bible, O.T.
    P14
    Brought from the library of Engelberg Abbey in Switzerland to Conception Abbey sometime before 1900.
    P16
    This property value is a hash.
    {"entity-type"=>"item", "numeric-id"=>3, "id"=>"Q3"}
    P21
    Latin
    P23
    s. XII, 1100-1199
    P26
    This property value is a hash.
    {"entity-type"=>"item", "numeric-id"=>15, "id"=>"Q15"}
    P27
    Germany
    P29
    Script, One fragment, recto & verso: Gothic book hand.
    P3
    This property value is a hash.
    {"entity-type"=>"item", "numeric-id"=>789, "id"=>"Q789"}
    P32
    One fragment, recto & verso: Latin.
    One fragment, recto & verso: Recto, I Kings 3:17; verso, 1 Kings 17:5-6.
    P33
    We thank Michael W. Heil for his work in making this description available.
    P34
    This property value is a hash.
    {"time"=>"+2023-02-03T00:00:00Z", "timezone"=>0, "before"=>0, "after"=>0, "precision"=>11, "calendarmodel"=>"http://www.wikidata.org/entity/Q1985727"}
    P35
    This property value is a hash.
    {"time"=>"+2023-02-03T00:00:00Z", "timezone"=>0, "before"=>0, "after"=>0, "precision"=>11, "calendarmodel"=>"http://www.wikidata.org/entity/Q1985727"}
    P41
    https://iiif.archivelab.org/iiif/images_CA37_15/manifest.json