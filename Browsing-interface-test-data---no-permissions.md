#### Long comment on a fragment

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"df468dae-2f38-4a2b-86be-7924dda2898f", "outCmd":"frame", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"This is Paolo Ciccarese homepage. I am a senior scientist and software engineer, working in the bio-medical informatics field since the year 2000. My extensive background in software engineering, knowledge management and biomedical informatics, together with my great interest in cutting edge technologies provides the necessary scaffold for me to transform the ideas and needs of fellow scientists into production-quality software enabling technological innovations in research environments. ","dc:format":"text/plain"}],"motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-28T20:56:11-5000","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:temp:4","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"senior scientist and software engineer","prefix":"I am a","suffix":", working in the bio-medical informatics field since the year 2000"},"hasSource":{"@id":"http://paolociccarese.info","@type":"dctypes:Text","format":"text/html","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S2","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S2"}}}]}}'

Indented:

	{
		"apiKey": "df468dae-2f38-4a2b-86be-7924dda2898f",
		"outCmd": "frame",
		"item": {
			"@context": "https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
			"@id": "urn:temp:3",
			"@type": "oa:Annotation",
			"hasBody": [
				{
					"@type": [
						"cnt:ContentAsText",
						"dctypes:Text"
					],
					"cnt:chars": "This is Paolo Ciccarese homepage. I am a senior scientist and software engineer, working in the bio-medical informatics field since the year 2000. My extensive background in software engineering, knowledge management and biomedical informatics, together with my great interest in cutting edge technologies provides the necessary scaffold for me to transform the ideas and needs of fellow scientists into production-quality software enabling technological innovations in research environments. ",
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
						"exact": "senior scientist and software engineer",
						"prefix": "I am a",
						"suffix": ", working in the bio-medical informatics field since the year 2000"
					},
					"hasSource": {
						"@id": "http://paolociccarese.info",
						"@type": "dctypes:Text",
						"format": "text/html",
						"http://purl.org/vocab/frbr/core#embodimentOf": {
							"http://prismstandard.org/namespaces/basic/2.0/doi": "10.1186/2041-1480-2-S2-S2",
							"http://purl.org/spar/fabio#hasPII": "2041-1480-2-S2-S2"
						}
					}
				}
			]
		}
	}
