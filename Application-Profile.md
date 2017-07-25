| Element Label|Element Name        |Mapped to DC|Obligation           |Occurrence    |Vocab/Encoding Scheme |
|--------------|--------------------|------------|---------------------|--------------|----------------------|
|Dublin Core   |Coverage            |Coverage    |Required             |Not Repeatable|Period                |
|Dublin Core   |Relation            |Relation    |Required             |Repeatable    |                      | 
|Dublin Core   |Date                |Date        |Required             |Not Repeatable|W3CDTF                |
|Dublin Core   |Language            |Language    |Required if available|Repeatable    |ISO639-2              | 
|Dublin Core   |Rights              |Rights      |Required             |Not Repeatable|                      |                       
|Dublin Core   |Subject             |Subject     |Required             |Repeatable    |LCSH                  |                
|MODS          |Name                |Creator     |Required             |Repeatable    |MARCRELATOR           |                  
|MODS          |Type of Resource    |Format      |Required             |Not Repeatable|                      |                           
|MODS          |Genre               |N/A         |Not Required         |Repeatable    |                      |                         
|MODS          |Physical Description|N/A         |Required             |Not Repeatable|MARCGT                |                       
|MODS          |Note                |N/A         |Not Required         |Not Repeatable|                      |   
|PB Core       |Audience Level      |Audience    |Required if available|Not Repeatable|PBCORE audiencelevel  | 
|PB Core       |Audience Rating     |N/A         |Not Required         |Not Repeatable|TV Parental Guidelines|   
|PB Core       |Identifier          |Identifier  |Required             |Not Repeatable|                      |                                           
|PB Core       |Title               |Title       |Required             |Not Repeatable|                      |                                            
|PB Core       |Description         |Description |Required             |Not Repeatable|                      |                                           
|Pirates       |Pirate Name         |N/A         |Required if available|Repeatable    |                      |
|Pirates       |Appears In          |N/A         |Required if available|Repeatable    |                      |              
|Pirates       |Cultural Reference  |N/A         |Required             |Repeatable    |                      |

| Element Label|Element Name        |Input Guidelines|Examples|
|--------------|--------------------|----------------|--------|
|Dublin Core   |Coverage            |Give the date range or specific period which the content of the material covers. Date range should be formated "start year-end year." Specific Period should be formatted: Period Name; start=year; end=year"|*1700-1800 *Golden Age of Piracy; start=1650; end=1730 *Great Depression; start=1929; end=1939|
|Dublin Core   |Relation            |Use the appropriate "type" qualifier (i.e. "References", "isReferencedBy", etc.) to identify, if applicable, other objects in the collection or characters, historical figures, or historical events included in other resources which are related to the object being described.|*General History of the Pyrates *Black Sails Season 1 *Historical figures from the Golden Age of Piracy *Characters from and plot of Treasure Island|
|Dublin Core   |Date                |Give the year, or year range, which the object was created or published. If known, include month and date.|*1715 *1650-1730 *2017-7-24|
|Dublin Core   |Language            |Gve the language, or languages, the object was created in.|*eng *ger *fre|
|Dublin Core   |Rights              |                |        |                       
|Dublin Core   |Subject             |                |        |                
|MODS          |Name                |                |        |                  
|MODS          |Type of Resource    |                |        |                           
|MODS          |Genre               |                |        |                        
|MODS          |Physical Description|                |        |                      
|MODS          |Note                |                |        |   
|PB Core       |Audience Level      |                |        |
|PB Core       |Audience Rating     |                |        |   
|PB Core       |Identifier          |                |        |                                          
|PB Core       |Title               |                |        |                                         
|PB Core       |Description         |                |        |                                          
|Pirates       |Pirate Name         |                |        |
|Pirates       |Appears In          |                |        |           
|Pirates       |Cultural Reference  |                |        |