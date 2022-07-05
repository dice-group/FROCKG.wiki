For the "Factcheck" after running the "Elastic search", the "Defacto.ini" file should update and attach to docker volume.
```
```
for example, see the following docker-compose file 
```
version: '3'
services:
  factcheckservice:
    image: dicegroup/factcheck-service:1.0.5
    ports:
      - 8083:8080
    volumes:
      - /home/farshad/test/defacto.ini:/resources/defacto.ini
```