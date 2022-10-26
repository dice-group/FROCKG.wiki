For the "Factcheck" after running the "Elastic search", the "Defacto.ini" file should update and attach to docker volume.(for updating the ini file [see here ](https://github.com/dice-group/FactCheck/tree/master/factcheck-core) or read blow)
```
FactCheck uses pre-calculated Pointwise Mutual Information of pair of subject, predicate and object of a given input triple and use it as Statistical Evidence feature. For querying these values, FactCheck needs MySQL 5.5 for query support. Set up [MySQL](https://dev.mysql.com/doc/refman/5.5/en/) environment.
Create MySQL database named dbpedia_metrics and import the file dbpedia_metrics.sql(file can be accessed at https://hobbitdata.informatik.uni-leipzig.de/teaching/FactCheck/dbpedia_metrics.zip).
FactCheck can be adapted to use evidences either from the Web or a reference text corpus, for example Wikipedia.
to use reference corpus, index all the text documents on [Elasticserach](https://www.elastic.co/). If you choose to index Wikipedia, you can download pre-processed Wikipedia dumps (dated: 01 Oct-2017) from https://hobbitdata.informatik.uni-leipzig.de/teaching/FactCheck/Wikipedia_dump.zip. Assuming you have an elasticsearch instance running on localhost:9200, having an index index_name and document type doc_type, issue the command "curl -XPOST localhost:9200/index_name/doc_type/_bulk --data-binary @link/to/jsonfile" for bulk indexing. Note that the command is to index single json file.
Download the data folder (model files, resources etc) from https://hobbitdata.informatik.uni-leipzig.de/teaching/FactCheck/data.zip
Update the following entries in the factcheck-core/target/classes/defacto.ini
set the entry [eval] : data-directory to map to data folder .
set the entry [evidence] : WORDNET_DICTIONARY to map to data/wordnet/dict . (Unfortunately, the dictionary provided (WordNet 3.0) does not support Windows. Windows users can download [WordNet 2.1](https://wordnet.princeton.edu/wordnet/download/current-version/). Make sure to set the above entry to map to dict folder)
set the entry [mysql] : PASSWORD to the password for root user you chose during installation.
set the entries under [elasticserach]
```
for example for replacing the ini file, see the following docker-compose file 
```
version: '3'
services:
  factcheckservice:
    image: dicegroup/factcheck-service:1.0.5
    ports:
      - 8083:8080
    volumes:
      - /home/farshad/test/defacto.ini:/resources/defacto.ini
      - /home/farshad/repos/FactCheckData:/home/farshad/repos/FactCheckData
    network_mode: bridge
  dbmysql:
    image: mysql/mysql-server:5.5
    restart: always
    ports:
      - '3306:3306'
    environment:
       MYSQL_DATABASE: 'dbpedia_metrics'
       MYSQL_USER: 'myuser'
       MYSQL_PASSWORD: "my_pass"
       MYSQL_ROOT_PASSWORD: "my_rootpass"
       MYSQL_ROOT_HOST: "%"
    volumes:
      - "/home/farshad/test/data/mysql:/var/lib/mysql"
    network_mode: bridge

```

also for sql file , you should make a db in a docker 
```
Login to your Docker instance via docker exec -it DOCKER_CONTAINER_ID bin/bash.

Login to MySQL via mysql -u USERNAME -p.

While in MySQL CLI, create a database via create database DB_NAME;.

While in MySQL CLI, use the database you just created via use DB_NAME;.

While in MySQL CLI, import the sql file via source /path/to/file.sql
```