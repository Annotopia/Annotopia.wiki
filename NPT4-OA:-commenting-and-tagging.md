Test Four, Open Annotation, No Permissions, Commenting and Tagging

### 1. A comment with tag on a text fragment

#### Summary

|  Feature |  Value |  
|---|---|
|  Client |  Domeo |
|  Motivation | Commenting |
|  Target |  Text fragment |
|  Bodies | 1 Textual Body, 1 Semantic Tag | 
|  Creator | Person  | 

#### CURL

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","motivatedBy":"oa:commenting","hasBody":[{"@id":"urn:body:19B09B81-E11A-4719-A09B-0C921B6BB7E2","@type":["cnt:ContentAsText","dctypes:Text"],"format":"text/plain","chars":"Accumulation of APP is linked to Alzheimer Disease."},{"@id":"http://purl.obolibrary.org/obo/PR_000004168","@type":"oa:SemanticTag","rdfs:label":"amyloid beta A4 protein"}],"annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-12-05T14:42:49-0500","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:domeoclient:uuid:276C9E21-2D78-4D25-AEE2-B14F9BC98D8D","@type":"oa:SpecificResource","hasSource":{"@id":"http://en.wikipedia.org/wiki/Amyloid_precursor_protein","@type":"dctypes:Text","format":"text/html"},"hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Amyloid precursor protein (APP)","prefix":"","suffix":" is an"}}]}}'

#### Payload
```
{
    "apiKey": "164bb0e0-248f-11e4-8c21-0800200c9a66",
    "outCmd": "frame",
    "item": {
        "@context": "https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
        "@id": "urn:temp:3",
        "@type": "oa:Annotation",
        "motivatedBy": "oa:commenting",
        "hasBody": [
            {
                "@id": "urn:body:19B09B81-E11A-4719-A09B-0C921B6BB7E2",
                "@type": [
                    "cnt:ContentAsText",
                    "dctypes:Text"
                ],
                "format": "text/plain",
                "chars": "Accumulation of APP is linked to Alzheimer Disease."
            },
            {
                "@id": "http://purl.obolibrary.org/obo/PR_000004168",
                "@type": "oa:SemanticTag",
                "rdfs:label": "amyloid beta A4 protein"
            }
        ],
        "annotatedBy": {
            "@id": "http://orcid.org/0000-0002-5156-2703",
            "@type": "foaf:Person",
            "foaf:name": "Paolo Ciccarese"
        },
        "annotatedAt": "2014-12-05T14:42:49-0500",
        "serializedBy": "urn:application:domeo",
        "serializedAt": "2014-07-28T20:57:11-5000",
        "hasTarget": [
            {
                "@id": "urn:domeoclient:uuid:276C9E21-2D78-4D25-AEE2-B14F9BC98D8D",
                "@type": "oa:SpecificResource",
                "hasSource": {
                    "@id": "http://en.wikipedia.org/wiki/Amyloid_precursor_protein",
                    "@type": "dctypes:Text",
                    "format": "text/html"
                },
                "hasSelector": {
                    "@type": "oa:TextQuoteSelector",
                    "exact": "Amyloid precursor protein (APP)",
                    "prefix": "",
                    "suffix": " is an"
                }
            }
        ]
    }
}
```