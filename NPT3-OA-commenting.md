Test Three, Open Annotation, No Permissions, Commenting

### 1. A comment on a text fragment

#### Summary

|  Feature |  Value |  
|---|---|
|  Client |  Domeo |
|  Motivation | Commenting  |
|  Target |  Text fragment |
|  Bodies | 1 Textual Body | 
|  Creator | Person  | 

#### CURL

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","motivatedBy":"oa:commenting","hasBody":[{"@id":"urn:body:19B09B81-E11A-4719-A09B-0C921B6BB7E2","@type":["cnt:ContentAsText","dctypes:Text"],"format":"text/plain","chars":"Accumulation of APP is linked to Alzheimer Disease."}],"annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-12-05T14:42:49-0500","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:domeoclient:uuid:276C9E21-2D78-4D25-AEE2-B14F9BC98D8D","@type":"oa:SpecificResource","hasSource":{"@id":"http://en.wikipedia.org/wiki/Amyloid_precursor_protein","@type":"dctypes:Text","format":"text/html"},"hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Amyloid precursor protein (APP)","prefix":"","suffix":" is an"}}]}}'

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

#### 2. Long comment on a fragment

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables “stand-off” or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation.","dc:format":"text/plain"}],"motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-28T20:56:11-5000","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:temp:4","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Annotation Ontology (AO)","prefix":"with the scientific document, in the form of an ","suffix":", thus closing this gap and enabling application of"},"hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/","@type":"dctypes:Text","format":"text/html","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4"}}}]}}'

Indented:

	{
		"apiKey": "164bb0e0-248f-11e4-8c21-0800200c9a66",
		"outCmd": "frame",
		"item": {
			"@context": "https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
			"@id": "urn:temp:3",
			"@type": "oa:Annotation",
			"hasBody": [
				{
					"@type": [
						"cnt:ContentAsText",
						"dctypes:Text"
					],
					"cnt:chars": "AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables “stand-off” or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation.",
					"dc:format": "text/plain"
				}
			],
			"motivatedBy": "oa:commenting",
			"annotatedBy": {
				"@id": "http://orcid.org/0000-0002-5156-2703",
				"@type": "foaf:Person",
				"foaf:name": "Paolo Ciccarese"
			},
			"annotatedAt": "2014-07-28T20:56:11-5000",
			"serializedBy": "urn:application:domeo",
			"serializedAt": "2014-07-28T20:57:11-5000",
			"hasTarget": [
				{
					"@id": "urn:temp:4",
					"@type": "oa:SpecificResource",
					"hasSelector": {
						"@type": "oa:TextQuoteSelector",
						"exact": "Annotation Ontology (AO)",
						"prefix": "with the scientific document, in the form of an ",
						"suffix": ", thus closing this gap and enabling application of"
					},
					"hasSource": {
						"@id": "http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/",
						"@type": "dctypes:Text",
						"format": "text/html",
						"http://purl.org/vocab/frbr/core#embodimentOf": {
							"http://prismstandard.org/namespaces/basic/2.0/doi": "10.1186/2041-1480-2-S2-S4",
							"http://purl.org/spar/fabio#hasPII": "2041-1480-2-S2-S4"
						}
					}
				}
			]
		}
	}

### 3. Two comments on a text fragment

#### Summary

|  Feature |  Value |  
|---|---|
|  Client |  Domeo |
|  Motivation | Commenting  |
|  Target |  Text fragment |
|  Bodies | 2 Textual Bodies | 
|  Creator | Person  | 

#### CURL

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","motivatedBy":"oa:commenting","hasBody":[{"@id":"urn:body:19B09B81-E11A-4719-A09B-0C921B6BB7E2","@type":["cnt:ContentAsText","dctypes:Text"],"format":"text/plain","chars":"Accumulation of APP is linked to Alzheimer Disease."},{"@id":"urn:body:19B09B81-E11A-4719-A09B-0C921B6BB7E2","@type":["cnt:ContentAsText","dctypes:Text"],"format":"text/plain","chars":"APP accumulation is bad for the brain."}],"annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-12-05T14:42:49-0500","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:domeoclient:uuid:276C9E21-2D78-4D25-AEE2-B14F9BC98D8D","@type":"oa:SpecificResource","hasSource":{"@id":"http://en.wikipedia.org/wiki/Amyloid_precursor_protein","@type":"dctypes:Text","format":"text/html"},"hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Amyloid precursor protein (APP)","prefix":"","suffix":" is an"}}]}}'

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
                "@id": "urn:body:19B09B81-E11A-4719-A09B-0C921B6BB7E2",
                "@type": [
                    "cnt:ContentAsText",
                    "dctypes:Text"
                ],
                "format": "text/plain",
                "chars": "APP accumulation is bad for the brain."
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