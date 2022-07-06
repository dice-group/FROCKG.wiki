This application has three sub-applications [here](https://github.com/dice-group/COPAAL/tree/master/preprocess), which you can run with specific arguments passed to the application.
* first sub-application gets a list of predicates with their "Domain" and "Range" also, it has the hierarchy of the DBpedia classes itself ( if the need should replace in code and compile again). It calculates all valid combinations of these predicates with the given length and saves them in a file in a given location. 
these arguments need to run this sub-application
`pc [collected_predicates.json] [len] [pathToSaveResult] [PathToSaveSerialization] [true or false for save the result]`

* second sub-application accepts the result of the first sub-application (valid combinations of predicates) and generates all queries needed for counting part in copaal for a given predicate (also with domain and range of it)
`gq [predicate] [domain] [range] [predicate combination files (output of first sub-application)] [pathToSaveResults] [collected_predicates.json]`

* third sub-application runs the generated queries and saves the results. These results can be referenced in COPAAL, and then for the counting part, it uses them.
`f [FileName] [directory for save results] [endpoint with ?stream= or sparql?query= part] ['C' for cumulative result(both Lite and Complete version), 'CL' just lite version, 'CC' just Complete version , 'I' for individual] [folder for save temp files] [number of line to start] [optional : file to check if the same path in this file has result then run query for the path in provided file , just useable for file not for folder]`