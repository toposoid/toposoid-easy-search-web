# toposoid-easy-search-web
This is a WEB API that works as a microservice within the Toposoid project.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))
This microservice provides a simple search API. Specifically, it supports text search and image search.

[![Test And Build](https://github.com/toposoid/toposoid-easy-search-web/actions/workflows/action-main.yml/badge.svg)](https://github.com/toposoid/toposoid-easy-search-web/actions/workflows/action-main.yml)


## Requirements
* Docker version 29.4.x, or later
* docker-compose version 5.1.x
* The following microservices must be running
  * toposoid/toposoid-sentence-parser-japanese-web
  * toposoid/toposoid-sentence-parser-english-web
  * toposoid/toposoid-common-nlp-japanese-web
  * toposoid/toposoid-common-nlp-english-web
  * toposoid-common-image-recognition-web
  * toposoid/toposoid-contents-admin-web
  * toposoid/data-accessor-weaviate-web
  * semitechnologies/weaviate
  * neo4j


## Recommended Environment For Standalone
* Required: at least 16GB of RAM
* Required: at least 40G of HDD(Total required Docker Image size) 
* Please understand that since we are dealing with large models such as LLM, the Dockerfile size is large and the required machine SPEC is high.


## Setup For Standalone
```bssh
docker compose up
```
* It takes more than 20 minutes to pull the Docker image for the first time.

## Usage
```bash
# Please refer to the following for information on registering data to try searching.
# ref. https://github.com/toposoid/toposoid-knowledge-register-web
#for example
TOKEN=$(docker exec -i $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-easy-search-web/ {print $1}') bash -c "cd /app/toposoid-easy-search-web && ./get_test_token.sh") && IMAGE_JSON=$(curl -X POST http://localhost:9024/upload   -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=1"   -F "url=http://images.cocodataset.org/val2017/000000039769.jpg") && URL=$(echo "$IMAGE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
    "premiseList": [],
    "premiseLogicRelation": [],
    "claimList": [
        {
            "sentence": "猫が２匹います。",
            "lang": "ja_JP",
            "extentInfoJson": "{}",
            "isNegativeSentence": false,
            "knowledgeForImages":[{
                "id": "",
                "imageReference": {
                    "reference": {
                        "url": "'$URL'",
                        "surface": "猫が",
                        "surfaceIndex": 0,
                        "isWholeSentence": false,
                        "originalUrlOrReference": "http://images.cocodataset.org/val2017/000000039769.jpg",
			"metaInformations": []
			},
                    "x": 0,
                    "y": 0,
                    "width": -1,
                    "height": -1
                }
            }],
            "knowledgeForTables": [],
            "knowledgeForDocument": {
              "id": "",
              "filename": "",
              "url": "",
              "titleOfTopPage": ""
            },
            "documentPageReference": {
              "pageNo": -1,
              "references": [],
              "tableOfContents": [],
              "headlines": []                
            }
        }
    ],
    "claimLogicRelation": [
    ]
}' http://localhost:9002/registerForManual
```
```bash
#Text Search
TOKEN=$(docker exec -i $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-easy-search-web/ {print $1}') bash -c "cd /app/toposoid-easy-search-web && ./get_test_token.sh") && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -d '{
    "sentence":"猫",
    "lang":"ja_JP",
    "similarityThreshold":0.85
}
' http://localhost:9014/searchSentence
```
```bash
#Image Search
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-easy-search-web/ {print $1}') bash -c "cd /app/toposoid-easy-search-web && ./get_test_token.sh") && IMAGE_JSON=$(curl -X POST http://localhost:9024/upload   -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser","username":"guest","roleId":0,"csrfToken":"'$TOKEN'"}' -F "featureType=1"   -F "url=http://images.cocodataset.org/val2017/000000039769.jpg") && URL=$(echo "$IMAGE_JSON" | grep -o '"url": *"[^"]*"' | sed 's/"url": *"\([^"]*\)"/\1/') && FEATURE_ID=$(basename "$URL" .jpg) && curl -X POST -H "Content-Type: application/json" -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -d '{
  "imageReference": {
    "reference": {
      "url": "'$URL'",
      "surface": "",
      "surfaceIndex": -1,
      "isWholeSentence": false,
      "originalUrlOrReference": "http://images.cocodataset.org/val2017/000000039769.jpg",
      "metaInformations": []
    },
    "x": 0,
    "y": 0,
    "width": -1,
    "height": -1
  },
  "similarityThreshold": 0.9
}' http://localhost:9014/searchImage
```

## Output
- Text Search
```json
{
  "analyzedEdges": [
    {
      "source": {
        "id": "01a2c04f-7831-7fcc-baea-fdc881350e8c",
        "sentenceType": -1,
        "sentence": "",
        "similarity": 0.90696126,
        "url": "http://toposoid-contents-admin-web:9012/contents/images/01a2c04f-7831-7fcc-baea-fdc881350e8c.jpg"
      },
      "target": {
        "id": "",
        "sentenceType": -1,
        "sentence": "",
        "similarity": -1,
        "url": ""
      },
      "value": ""
    },
    {
      "source": {
        "id": "01a2c04f-7831-7f13-9acf-8e341bb2eeb6",
        "sentenceType": 1,
        "sentence": "猫が２匹います。",
        "similarity": 0.90696126,
        "url": ""
      },
      "target": {
        "id": "",
        "sentenceType": -1,
        "sentence": "",
        "similarity": -1,
        "url": ""
      },
      "value": ""
    }
  ]
}
```
- Image Search
```json
{
  "analyzedEdges": [
    {
      "source": {
        "id": "01a2c09c-3e33-7ca6-8738-457762a1f3a5",
        "sentenceType": -1,
        "sentence": "",
        "similarity": 0.9999999,
        "url": "http://toposoid-contents-admin-web:9012/contents/images/01a2c09c-3e33-7ca6-8738-457762a1f3a5.jpg"
      },
      "target": {
        "id": "",
        "sentenceType": -1,
        "sentence": "",
        "similarity": -1,
        "url": ""
      },
      "value": ""
    },
    {
      "source": {
        "id": "01a2c09c-3e33-7ff8-8f6d-7ecf7977def8",
        "sentenceType": 1,
        "sentence": "猫が２匹います。",
        "similarity": 0.9999999,
        "url": ""
      },
      "target": {
        "id": "",
        "sentenceType": -1,
        "sentence": "",
        "similarity": -1,
        "url": ""
      },
      "value": ""
    }
  ]
}
```

## Note
* This microservice uses 9014 as the default port.
* If you want to run in a remote environment or a virtual environment, change PRIVATE_IP_ADDRESS in docker-compose.yml according to your environment.

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.


## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!