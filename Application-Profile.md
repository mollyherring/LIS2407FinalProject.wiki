| Element Label      |Element Name               |Mapped to DC|Obligation           |Occurrence    |Vocab/Encoding Scheme |
|--------------------|---------------------------|------------|---------------------|--------------|----------------------|
|Coverage            |dc:coverage                |Coverage    |Required             |Not Repeatable|Period                |
|Relation            |dc:relation                |Relation    |Required             |Repeatable    |                      | 
|Date                |dc:date                    |Date        |Required             |Not Repeatable|W3CDTF                |
|Language            |dc:language                |Language    |Required if available|Repeatable    |ISO639-2              | 
|Rights              |dc:rights                  |Rights      |Required             |Not Repeatable|                      |                       
|Subject             |dc:subject                 |Subject     |Required             |Repeatable    |LCSH                  |                
|Name                |mods:name                  |Creator     |Required             |Repeatable    |                      |
|Name Part           |mods:namepart              |Creator     |Required             |Repeatable    |                      |
|Role                |mods:role                  |N/A         |Required if available|Repeatable    |                      |
|Role Term           |mods:roleterm              |N/A         |Required if available|Repeatable    |MARCRELATOR           |
|Type of Reference   |mods:typeOfResource        |Format      |Required             |Not Repeatable|                      |                           
|Genre               |mods:genre                 |N/A         |Not Required         |Repeatable    |                      |                         
|Physical Description|mods:physicaldescription   |N/A         |Required             |Not Repeatable|                      | 
|Form                |mods:form                  |N/A         |Required             |Repeatable    |MARCGT                |
|Note                |mods:note                  |N/A         |Not Required         |Not Repeatable|                      |   
|Audience Level      |pbcore:pbcoreAudienceLevel |Audience    |Required if available|Not Repeatable|PBCORE audiencelevel  | 
|Audience Rating     |pbsore:pbcoreAudienceRating|N/A         |Not Required         |Not Repeatable|TV Parental Guidelines|   
|Identifier          |pbcore:pbcoreidentifier    |Identifier  |Required             |Not Repeatable|Local Identifier      |                                           
|Title               |pbcore:pbcoretitle         |Title       |Required             |Not Repeatable|                      |                                            
|Description         |pbcore:pbcoredescription   |Description |Required             |Not Repeatable|                      |                                           
|Pirate Name         |PirateName                 |N/A         |Required if available|Repeatable    |Local Vocabulary      |
|Appears In          |AppearsIn                  |Source      |Required if available|Repeatable    |                      |              
|Cultural Reference  |CulturalReference  |       |N/A         |Required             |Repeatable    |Local Vocabulary      |

| Element Label      |Element Name               |Input Guidelines                        |Examples                      |
|--------------------|---------------------------|----------------------------------------|------------------------------|
|Coverage            |dc:coverage                |Give the date range or specific period which the content of the material covers. Date range should be formated "start year-end year." Specific Period should be formatted: Period Name; start=year; end=year"                |<dc:coverage xsi:type="dcterms:Period">Golden Age of Piracy; start=1650; end=1730</dc:coverage>|
|Relation            |dc:relation                |
|Date                |dc:date                    |
|Language            |dc:language                |
|Rights              |dc:rights                  |                  
|Subject             |dc:subject                 |           
|Name                |mods:name                  |
|Name Part           |mods:namepart              | 
|Role                |mods:role                  |
|Role Term           |mods:roleterm              |
|Type of Reference   |mods:typeOfResource        |                         
|Genre               |mods:genre                 |                        
|Physical Description|mods:physicaldescription   | 
|Form                |mods:form                  |                     
|Note                |mods:note                  | 
|Audience Level      |pbcore:pbcoreAudienceLevel |
|Audience Rating     |pbsore:pbcoreAudienceRating|  
|Identifier          |pbcore:pbcoreidentifier    |                                        
|Title               |pbcore:pbcoretitle         |                                          
|Description         |pbcore:pbcoredescription   |                                          
|Pirate Name         |PirateName                 |
|Appears In          |AppearsIn                  |         
|Cultural Reference  |CulturalReference          |