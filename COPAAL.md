In the following, we show how the Copaal could be configured in each situation

1. search part host in the Copaal with the database cache, count with tentris, and use database cache:

* Set “dataset.file.path“ to point to the file (KG file) on big file sould this add “_JAVA_OPTIONS=-Xmx400g -Xms400g -XX:MaxPermSize=1024m”
* The “info.service.url.default” is not important
* “Copaal.tentris.endpoint” should be set to Tentris api
* “copaal.factpreprocessor.type=hybridpredicafactory” 
* “copaal.factpreprocessor.ShouldUseBGPVirtualTypeRestriction=true”
* “copaal.pathclausegenerator.type=BGPBasedPathClauseGenerator”
* “cache=false” but “dataset.sparql.counter=tentrisWithDB”
* “dataset.pathsearcher.type=loadSaveDecorator”
* “spring.datasource.url=jdbc:h2:file:/…/path1;DB_CLOSE_ON_EXIT=FALSE” replace with correct path 
* “copaal.query.typeOfQueryResult=json”
* In case you need a console for h2 database “spring.h2.console.settings.web-allow-others=true”
* Set “copaal.graphName” with a name you like, it would be used as a DB key for save and retrieve the count results 


2. Search part over an endpoint, count with tentris, and use database cache:
* Set the endpoint“info.service.url.default”
* If need authentication then set“info.service.url.needAuthentication” True
* Set “info.service.url.username” and “info.service.url.password”
* Remove “dataset.file.path”
* “Copaal.tentris.endpoint” should be set to Tentris api
* “copaal.factpreprocessor.type=hybridpredicafactory” 
* “copaal.factpreprocessor.ShouldUseBGPVirtualTypeRestriction=true”
* “copaal.pathclausegenerator.type=BGPBasedPathClauseGenerator”
* “cache=false” but “dataset.sparql.counter=tentrisWithDB”
* “dataset.pathsearcher.type=loadSaveDecorator”
* “spring.datasource.url=jdbc:h2:file:/…/path1;DB_CLOSE_ON_EXIT=FALSE” replace with correct path 
* “copaal.query.typeOfQueryResult=json”
* In case you need a console for h2 database “spring.h2.console.settings.web-allow-others=true”
* Set “copaal.graphName” with a name you like, it would be used as a DB key for save and retrieve the count results 
		
3. Search and count over an sparql endpoint (non Tentris)
* “Info.service.url.default”
* If need authentication then set“info.service.url.needAuthentication” True
* Set “info.service.url.username” and “info.service.url.password”
* “copaal.graphName” and “copaal.tentris.endpoint” are not importante 
* “copaal.factpreprocessor.type=hybridpredicatefactory”
* “copaal.factpreprocessor.ShouldUseBGPVirtualTypeRestriction=true
* “copaal.pathclausegenerator.type=BGPBasedPathClauseGenerator”
* “cache=false”
* “dataset.pathsearcher.type=default”
* “dataset.sparql.counter=paircountretriever”