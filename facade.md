# Run the image
the easiest way to run the facade is docker-compose 
```
version: '3'
services:
  factcheckservice:
    image: dicegroup/frockg-service:0.0.1
    ports:
      - 8080:8080
    environment:
      - port=8080
      - COPAAL.Server=http://localhost:8082/api/v1
      - FACTCHECK.Server=http://localhost:8888/api
```

# The API
## /api/v1/default
with this endpoint, you can check if the service is running or not. When it is running, the response would be 
`OK!`
## /api/v1/copaaltest
with this endpoint, you can check if the coppal instance is running or not. When it is running, the response would be 
`OK!`
## /api/v1/factchecktest
with this endpoint, you can check if the factcheck instance is running or not. When it is running, the response would be 
`OK!`
## /api/v1/checkFact
it is the main endpoint for checking the fact for call it the subject, object and predicate should provide like this
```
/api/v1/checkFact?subject=http://dbpedia.org/resource/Albert_Einstein&object=http://dbpedia.org/resource/Germany&predicate=http://dbpedia.org/ontology/birthPlace
```

the response to this would be something like 
```
{
    "facadeScore": 1.0,
    "explanation": "we check this fact\nnull null null\nWe found the following evidence in our reference knowledge base:\nEvidence{score=1.0, evidence='^<http://dbpedia.org/ontology/birthPlace>', verbalization='Verbalization is disabled.'}\nEvidence{score=0.9782292324751564, evidence='^<http://dbpedia.org/ontology/birthPlace>/^<http://dbpedia.org/ontology/politicalLeader>/<http://dbpedia.org/ontology/politicalLeader>', verbalization='Verbalization is disabled.'}\nEvidence{score=0.8504005216319052, evidence='^<http://dbpedia.org/ontology/birthPlace>/<http://dbpedia.org/ontology/nearestCity>/^<http://dbpedia.org/ontology/nearestCity>', verbalization='Verbalization is disabled.'}\nWe did not find any evidence in our reference corpus\n",
    "piecesOfEvidence": [
        {
            "score": 1.0,
            "evidence": "^<http://dbpedia.org/ontology/birthPlace>",
            "verbalization": "Verbalization is disabled."
        },
        {
            "score": 0.9782292324751564,
            "evidence": "^<http://dbpedia.org/ontology/birthPlace>/^<http://dbpedia.org/ontology/politicalLeader>/<http://dbpedia.org/ontology/politicalLeader>",
            "verbalization": "Verbalization is disabled."
        },
        {
            "score": 0.8504005216319052,
            "evidence": "^<http://dbpedia.org/ontology/birthPlace>/<http://dbpedia.org/ontology/nearestCity>/^<http://dbpedia.org/ontology/nearestCity>",
            "verbalization": "Verbalization is disabled."
        }
    ],
    "fact": "[http://dbpedia.org/resource/William_G._Gregory, http://dbpedia.org/ontology/birthPlace, http://dbpedia.org/resource/Lockport_(city),_New_York]",
    "veracityValue": 1.0,
    "inputTriple": null,
    "taskid": null,
    "filedata": null,
    "defactoScore": 0.0,
    "complexProofs": null,
    "subject": null,
    "predicate": null,
    "object": null,
    "corpusFactCheckIsSucceed": false,
    "corpusFactCheckErrorMessage": "Error",
    "graphBaseFactCheckIsSucceed": true,
    "graphBaseFactCheckErrorMessage": null
}
```
## /api/v1/checkFactSimple
return the simple version response (text base)
```
we check this fact [http://dbpedia.org/resource/William_G._Gregory, http://dbpedia.org/ontology/birthPlace, http://dbpedia.org/resource/Lockport_(city),_New_York] we could not find any evidence
```
## /api/v1/checkKG
this endpoint is not developed yet
