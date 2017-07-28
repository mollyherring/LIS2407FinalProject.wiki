| Element Label      |Element Name               |Mapped to DC|Obligation           |Occurrence    |Vocab/Encoding Scheme |
|--------------------|---------------------------|------------|---------------------|--------------|----------------------|
|Coverage            |dc:coverage                |Coverage    |Required             |Not Repeatable|Period                |
|Relation            |dc:relation                |Relation    |Required             |Repeatable    |                      | 
|Date                |dc:date                    |Date        |Required             |Not Repeatable|W3CDTF                |
|Language            |dc:language                |Language    |Required if available|Repeatable    |ISO639-2              | 
|Rights              |dc:rights                  |Rights      |Required             |Not Repeatable|                      |                       
|Subject             |dc:subject                 |Subject     |Required             |Repeatable    |LCSH                  |                
|Name                |mods:name                  |Creator     |Required             |Repeatable    |                      |
|Name Part           |mods:namepart              |Creator     |Required             |Repeatable    |MARCRELATOR           |
|Type of Reference   |mods:typeOfResource        |Format      |Required             |Not Repeatable|                      |                           
|Genre               |mods:genre                 |N/A         |Not Required         |Repeatable    |                      |                         
|Physical Description|mods:physicaldescription   |N/A         |Required             |Not Repeatable|MARCGT                |                       
|Note                |mods:note                  |N/A         |Not Required         |Not Repeatable|                      |   
|Audience Level      |pbcore:pbcoreAudienceLevel |Audience    |Required if available|Not Repeatable|PBCORE audiencelevel  | 
|Audience Rating     |pbsore:pbcoreAudienceRating|N/A         |Not Required         |Not Repeatable|TV Parental Guidelines|   
|Identifier          |pbcore:pbcoreidentifier    |Identifier  |Required             |Not Repeatable|Local Identifier      |                                           
|Title               |pbcore:pbcoretitle         |Title       |Required             |Not Repeatable|                      |                                            
|Description         |pbcore:pbcoredescription   |Description |Required             |Not Repeatable|                      |                                           
|Pirate Name         |PirateName                 |N/A         |Required if available|Repeatable    |Local Vocabulary      |
|Appears In          |AppearsIn                  |Source      |Required if available|Repeatable    |                      |              
|Cultural Reference  |CulturalReference  |       |N/A         |Required             |Repeatable    |Local Vocabulary      |

| Element Label|Element Name        |Input Guidelines|Examples|
|--------------|--------------------|----------------|--------|
|Coverage   |dc:coverage             |Give the date range or specific period which the content of the material covers. Date range should be formated "start year-end year." Specific Period should be formatted: Period Name; start=year; end=year"|*1700-1800 *Golden Age of Piracy; start=1650; end=1730 *Great Depression; start=1929; end=1939|
|Dublin Core   |Relation            |Use the appropriate "type" qualifier (i.e. "References", "isReferencedBy", etc.) to identify, if applicable, other objects in the collection or characters, historical figures, or historical events included in other resources which are related to the object being described.|*General History of the Pyrates *Black Sails Season 1 *Historical figures from the Golden Age of Piracy *Characters from and plot of Treasure Island|
|Dublin Core   |Date                |Give the year, or year range, which the object was created or published. If known, include month and date.|*1715 *1650-1730 *2017-7-24|
|Dublin Core   |Language            |Gve the language, or languages, the object was created in.|*eng *ger *fre|
|Dublin Core   |Rights |Always give the copyright information exactly as in the example.|This item has been made available for use in research, teaching, and private study. Researchers are responsible for using these materials in accordance with Title 17 of the United States Code and any other applicable statutes.|                       
|Dublin Core   |Subject             |Terms must be taken from Library of Congress Subject Headings|*Caribbean Area--Maps--Early works to 1800 *Pirates|                
|MODS          |Name                |List the creator of the item in the collection. They should be listed as first name then last name.|*Joel Baer *Jack Rackham|                  
|MODS          |Type of Resource    |Describes the characteristics and general type of content of the item.|*Text *Moving Image|                           
|MODS          |Genre               |Designates a category characterizing a particular style, form, or content, such as artistic, musical, literary composition, etc.|*Hymnals *Folktales|                        
|MODS          |Physical Description|Describe the physical object that is part of the collection. Include dimentions and material when applicable.|*Leather bound journal *10" x 12"|                      
|MODS          |Note                |Include any additional information about the object not covered in other fields. Follow attributes for guidance.|*Written by Burt Kimmelman *Based on a play which originally appeared in France as "Les Miserables"|   
|PB Core       |Audience Level      |Include the type of audience the object appeals to.|Adult, General Education|
|PB Core       |Audience Rating     |This consists of standard ratings that have been crafted by the broadcast television and film industries and that are used as flags for audience or age-appropriate materials.|*R *TV-MA|   
|PB Core       |Identifier          |Designate the local identifier for the object. Identifiers are based on the order in which objects come into the colleciton.|*p1 *p25 *p362|                                          
|PB Core       |Title               |Create a title describing the object in the collection. If the object is a book or printed work, use the title that it has been given.|*Treasure Island *Pirate Coins *Black Sails: The Complete First Season|                                         
|PB Core       |Description         |Use free-form text or a narrative to report general notes, abstracts, or summaries about the intellectual content of an asset.|*Shows modern portrayal of historical islands and the people who inhabited them *Discusses the life of piracy from the 1700s until the mid 1800s|                                          
|Pirates       |Pirate Name         |Include the names of the pirates that are connected to the object using pirate moniker (if applicable), first name, then last name.|*Anne Bonny *Long John Silver *Blackbeard Edward Teach|
|Pirates       |Appears In              |Describe the main work the object is a part of.|*Photo taken from Britannica Encyclopedia *Map taken from World Atlas|           
|Pirates       |Cultural Reference  |Include if the object is in reference to historical pirates or pirates in pop culture.|*Historical *Pop Culture|