All the following tests work if the testing is switched on and they used the testing API key and authorization token.


#### 0. GET annotations 

    curl -i -X GET http://localhost:8090/s/annotation \
         -H "Content-Type: application/json" \
         -H 'Authorization: Bearer caeb2990-248f-11e4-8c21-0800200c9a66' \
         -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66"}'

####  1. POST long comment on fragment (private)

    curl -i -X POST http://localhost:8090/s/annotation \
         -H "Content-Type: application/json" \
         -H 'Authorization: Bearer caeb2990-248f-11e4-8c21-0800200c9a66' \
         -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables “stand-off” or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation.","dc:format":"text/plain"}],"motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-28T20:56:11-5000","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:temp:4","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Annotation Ontology (AO)","prefix":"with the scientific document, in the form of an ","suffix":", thus closing this gap and enabling application of"},"hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/","@type":"dctypes:Text","format":"text/html","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4"}}}],"permissions":{"read":["user:http://orcid.org/0000-0002-5156-2703"],"admin":["user:http://orcid.org/0000-0002-5156-2703"],"update":["user:http://orcid.org/0000-0002-5156-2703"],"delete":["user:http://orcid.org/0000-0002-5156-2703"],"comment":["user:http://orcid.org/0000-0002-5156-2703"]}}}'

Indented

	{
		"apiKey": "164bb0e0-248f-11e4-8c21-0800200c9a66",
		"outCmd": "frame",
		"item": {
			"@context": "https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json",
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
			],
			"permissions": {
				"read": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"admin": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"update": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"delete": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"comment": [
					"user:http://orcid.org/0000-0002-5156-2703"
				]
			}
		}
	}

#### 2. Highlight on a fragment (private)

    curl -i -X POST http://localhost:8090/s/annotation \
            -H "Content-Type: application/json" \
            -H 'Authorization: Bearer caeb2990-248f-11e4-8c21-0800200c9a66' \
            -d '{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","motivatedBy":"oa:highlighting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-28T21:17:11-5000","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T21:19:51-5000","hasTarget":[{"@id":"urn:temp:4","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Annotation Ontology (AO)","prefix":"This paper presents ","suffix":", an open ontology in OWL-DL for annotating scientific "},"hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/","@type":"dctypes:Text","format":"text/html","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4"}}}],"permissions":{"read":["user:http://orcid.org/0000-0002-5156-2703"],"admin":["user:http://orcid.org/0000-0002-5156-2703"],"update":["user:http://orcid.org/0000-0002-5156-2703"],"delete":["user:http://orcid.org/0000-0002-5156-2703"],"comment":["user:http://orcid.org/0000-0002-5156-2703"]}}}'

Indented:

	{
		"apiKey": "164bb0e0-248f-11e4-8c21-0800200c9a66",
		"outCmd": "frame",
		"item": {
			"@context": "https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
			"@id": "urn:temp:3",
			"@type": "oa:Annotation",
			"motivatedBy": "oa:highlighting",
			"annotatedBy": {
				"@id": "http://orcid.org/0000-0002-5156-2703",
				"@type": "foaf:Person",
				"foaf:name": "Paolo Ciccarese"
			},
			"annotatedAt": "2014-07-28T21:17:11-5000",
			"serializedBy": "urn:application:domeo",
			"serializedAt": "2014-07-28T21:19:51-5000",
			"hasTarget": [
				{
					"@id": "urn:temp:4",
					"@type": "oa:SpecificResource",
					"hasSelector": {
						"@type": "oa:TextQuoteSelector",
						"exact": "Annotation Ontology (AO)",
						"prefix": "This paper presents ",
						"suffix": ", an open ontology in OWL-DL for annotating scientific "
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
			],
			"permissions": {
				"read": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"admin": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"update": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"delete": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"comment": [
					"user:http://orcid.org/0000-0002-5156-2703"
				]
			}
		}
	}

#### 3. Semantically tagging a fragment (private)

    curl -i -X POST http://localhost:8090/s/annotation \
         -H "Content-Type: application/json" \
         -H 'Authorization: Bearer caeb2990-248f-11e4-8c21-0800200c9a66' \
         -d '{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@id":"http://bioontology.org/ontologies/BiomedicalResourceOntology.owl#Ontology","@type":"oa:SemanticTag","rdfs:label":"Ontology"}],"motivatedBy":"oa:tagging","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-28T21:38:11-5000","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T21:39:11-5000","hasTarget":[{"@id":"urn:temp:4","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Annotation Ontology (AO)","prefix":"with the scientific document, in the form of an ","suffix":", thus closing this gap and enabling application of"},"hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/","@type":"dctypes:Text","format":"text/html","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4"}}}],"permissions":{"read":["user:http://orcid.org/0000-0002-5156-2703"],"admin":["user:http://orcid.org/0000-0002-5156-2703"],"update":["user:http://orcid.org/0000-0002-5156-2703"],"delete":["user:http://orcid.org/0000-0002-5156-2703"],"comment":["user:http://orcid.org/0000-0002-5156-2703"]}}}'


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
					"@id": "http://bioontology.org/ontologies/BiomedicalResourceOntology.owl#Ontology",
					"@type": "oa:SemanticTag",
					"rdfs:label": "Ontology"
				}
			],
			"motivatedBy": "oa:tagging",
			"annotatedBy": {
				"@id": "http://orcid.org/0000-0002-5156-2703",
				"@type": "foaf:Person",
				"foaf:name": "Paolo Ciccarese"
			},
			"annotatedAt": "2014-07-28T21:38:11-5000",
			"serializedBy": "urn:application:domeo",
			"serializedAt": "2014-07-28T21:39:11-5000",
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
			],
			"permissions": {
				"read": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"admin": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"update": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"delete": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"comment": [
					"user:http://orcid.org/0000-0002-5156-2703"
				]
			}
		}
	}

#### 4. Comment on a PDF fragment (private)

    curl -i -X POST http://localhost:8090/s/annotation \
         -H "Content-Type: application/json" \
         -H 'Authorization: Bearer caeb2990-248f-11e4-8c21-0800200c9a66' \
         -d '{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables “stand-off” or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation.","dc:format":"text/plain"}],"motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-29T10:44:11-5000","serializedBy":"urn:application:utopia","serializedAt":"2014-07-29T10:45:11-5000","hasTarget":[{"@id":"urn:temp:4","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Annotation Ontology (AO)","prefix":"with the scientific document, in the form of an ","suffix":", thus closing this gap and enabling application of"},"hasSource":{"@id":"urn:utopia:2041-1480-2-S2-S4","@type":"dctypes:Text","format":"application/pdf","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPubMedCentralId":"PMC3102893","http://purl.org/spar/fabio#hasPubMedId":"21624159"}}}],"permissions":{"read":["user:http://orcid.org/0000-0002-5156-2703"],"admin":["user:http://orcid.org/0000-0002-5156-2703"],"update":["user:http://orcid.org/0000-0002-5156-2703"],"delete":["user:http://orcid.org/0000-0002-5156-2703"],"comment":["user:http://orcid.org/0000-0002-5156-2703"]}}}'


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
			"annotatedAt": "2014-07-29T10:44:11-5000",
			"serializedBy": "urn:application:utopia",
			"serializedAt": "2014-07-29T10:45:11-5000",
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
						"@id": "urn:utopia:2041-1480-2-S2-S4",
						"@type": "dctypes:Text",
						"format": "application/pdf",
						"http://purl.org/vocab/frbr/core#embodimentOf": {
							"http://prismstandard.org/namespaces/basic/2.0/doi": "10.1186/2041-1480-2-S2-S4",
							"http://purl.org/spar/fabio#hasPII": "2041-1480-2-S2-S4",
							"http://purl.org/spar/fabio#hasPubMedCentralId": "PMC3102893",
							"http://purl.org/spar/fabio#hasPubMedId": "21624159"
						}
					}
				}
			],
			"permissions": {
				"read": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"admin": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"update": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"delete": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"comment": [
					"user:http://orcid.org/0000-0002-5156-2703"
				]
			}
		}
	}

#### 5. Comment on a PDF fragment by 'other' application (private)

    curl -i -X POST http://localhost:8090/s/annotation \
         -H "Content-Type: application/json" \
         -H 'Authorization: Bearer caeb2990-248f-11e4-8c21-0800200c9a66' \
         -d '{"apiKey":"df468dae-2f38-4a2b-86be-7924dda2898f","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables “stand-off” or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation.","dc:format":"text/plain"}],"motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-29T17:04:11-5000","serializedBy":"urn:application:other","serializedAt":"2014-07-29T17:05:11-5000","hasTarget":[{"@id":"urn:utopia:2041-1480-2-S2-S4","@type":"dctypes:Text","format":"application/pdf","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPubMedCentralId":"PMC3102893","http://purl.org/spar/fabio#hasPubMedId":"21624159"}}],"permissions":{"read":["user:http://orcid.org/0000-0002-5156-2703"],"admin":["user:http://orcid.org/0000-0002-5156-2703"],"update":["user:http://orcid.org/0000-0002-5156-2703"],"delete":["user:http://orcid.org/0000-0002-5156-2703"],"comment":["user:http://orcid.org/0000-0002-5156-2703"]}}}'


Indented:

	{
		"apiKey": "df468dae-2f38-4a2b-86be-7924dda2898f",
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
			"annotatedAt": "2014-07-29T17:04:11-5000",
			"serializedBy": "urn:application:other",
			"serializedAt": "2014-07-29T17:05:11-5000",
			"hasTarget": [
				{
					"@id": "urn:utopia:2041-1480-2-S2-S4",
					"@type": "dctypes:Text",
					"format": "application/pdf",
					"http://purl.org/vocab/frbr/core#embodimentOf": {
						"http://prismstandard.org/namespaces/basic/2.0/doi": "10.1186/2041-1480-2-S2-S4",
						"http://purl.org/spar/fabio#hasPII": "2041-1480-2-S2-S4",
						"http://purl.org/spar/fabio#hasPubMedCentralId": "PMC3102893",
						"http://purl.org/spar/fabio#hasPubMedId": "21624159"
					}
				}
			],
			"permissions": {
				"read": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"admin": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"update": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"delete": [
					"user:http://orcid.org/0000-0002-5156-2703"
				],
				"comment": [
					"user:http://orcid.org/0000-0002-5156-2703"
				]
			}
		}
	}

####  6. POST long comment on fragment (group)

    curl -i -X POST http://localhost:8090/s/annotation \
         -H "Content-Type: application/json" \
         -H 'Authorization: Bearer caeb2990-248f-11e4-8c21-0800200c9a66' \
         -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables “stand-off” or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation.","dc:format":"text/plain"}],"motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-28T20:56:11-5000","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:temp:4","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Annotation Ontology (AO)","prefix":"with the scientific document, in the form of an ","suffix":", thus closing this gap and enabling application of"},"hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/","@type":"dctypes:Text","format":"text/html","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4"}}}],"permissions":{"read":["group:http://localhost:8090/agent/testinggroup"],"admin":["user:http://orcid.org/0000-0002-5156-2703"],"update":["user:http://orcid.org/0000-0002-5156-2703"],"delete":["user:http://orcid.org/0000-0002-5156-2703"],"comment":["user:http://orcid.org/0000-0002-5156-2703"]}}}'