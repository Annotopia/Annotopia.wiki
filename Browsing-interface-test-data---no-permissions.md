All the following examples are assuming the 'testing mode' is turned on and therefore the existence of the testing API key: '164bb0e0-248f-11e4-8c21-0800200c9a66'.

#### 1. Long comment on a fragment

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

#### 2. Highlight on a fragment

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","motivatedBy":"oa:highlighting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-28T21:17:11-5000","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T21:19:51-5000","hasTarget":[{"@id":"urn:temp:4","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Annotation Ontology (AO)","prefix":"This paper presents ","suffix":", an open ontology in OWL-DL for annotating scientific "},"hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/","@type":"dctypes:Text","format":"text/html","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4"}}}]}}'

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
							"http://purl.org/spar/fabio#hasPII": "2041-1480-2-S2-S4",
							"http://purl.org/spar/fabio#hasPubMedCentralId": "PMC3102893",
							"http://purl.org/spar/fabio#hasPubMedId": "21624159"
						}
					}
				}
			]
		}
	}

#### 3. Semantically tagging a fragment

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@id":"http://bioontology.org/ontologies/BiomedicalResourceOntology.owl#Ontology","@type":"oa:SemanticTag","rdfs:label":"Ontology"}],"motivatedBy":"oa:tagging","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-28T21:38:11-5000","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T21:39:11-5000","hasTarget":[{"@id":"urn:temp:4","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Annotation Ontology (AO)","prefix":"with the scientific document, in the form of an ","suffix":", thus closing this gap and enabling application of"},"hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/","@type":"dctypes:Text","format":"text/html","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4"}}}]}}'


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
			]
		}
	}

#### 4. Comment on a PDF fragment	
	
    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables “stand-off” or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation.","dc:format":"text/plain"}],"motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-29T10:44:11-5000","serializedBy":"urn:application:utopia","serializedAt":"2014-07-29T10:45:11-5000","hasTarget":[{"@id":"urn:temp:4","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Annotation Ontology (AO)","prefix":"with the scientific document, in the form of an ","suffix":", thus closing this gap and enabling application of"},"hasSource":{"@id":"urn:utopia:2041-1480-2-S2-S4","@type":"dctypes:Text","format":"application/pdf","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPubMedCentralId":"PMC3102893","http://purl.org/spar/fabio#hasPubMedId":"21624159"}}}]}}'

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
			]
		}
	}


#### 5. Comment on a PDF fragment by 'other' application (NI)	
	
    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables “stand-off” or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation.","dc:format":"text/plain"}],"motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-29T17:04:11-5000","serializedBy":"urn:application:other","serializedAt":"2014-07-29T17:05:11-5000","hasTarget":[{"@id":"urn:utopia:2041-1480-2-S2-S4","@type":"dctypes:Text","format":"application/pdf","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPubMedCentralId":"PMC3102893","http://purl.org/spar/fabio#hasPubMedId":"21624159"}}]}}'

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
			]
		}
	}

#### 6. Two semantic tags on a text fragment

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \  
      -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@id":"http://purl.obolibrary.org/obo/GO_0032797","@type":"oa:SemanticTag","rdfs:label":"SMN complex"},{"@id":"http://purl.obolibrary.org/obo/PR_000015349","@type":"oa:SemanticTag","rdfs:label":"small nuclear ribonucleoprotein-associated protein N"}],"motivatedBy":"oa:tagging","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-28T20:56:11-5000","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:domeoclient:uuid:1E83B800-CB2B-4A64-A463-25716CC89927","@type":"oa:SpecificResource","hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pubmed/17561409","@type":"dctypes:Text","format":"text/html","http://purl.org/dc/terms/title":"Abnormal motor phenotype in the SMNDelta7 mouse model of spinal muscular atrophy.","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1016/j.nbd.2007.04.009","http://purl.org/spar/fabio#hasPubMedId":"17561409","http://purl.org/spar/fabio#hasPubMedCentralId":"PMC2700002","http://purl.org/dc/terms/title":"Abnormal motor phenotype in the SMNDelta7 mouse model of spinal muscular atrophy."}},"hasSelector":{"@type":"oa:TextQuoteSelector","exact":"SMN","prefix":"Spinal muscular atrophy (SMA) is a recessive motor neuron disease that affects motor neurons in the anterior horn of the spinal cord. SMA results from the reduction of SMN (survival motor neuron) protein. Even though ","suffix":" is ubiquitously expressed, motor neurons are more sensitive to the reduction in SMN than other cell types. We have previously generated mouse models of SMA with varying degrees of clinical severity. So as to more clearly understand the pathogenesis of m"}}]}}'

Indented:
```
{
    "apiKey": "164bb0e0-248f-11e4-8c21-0800200c9a66",
    "outCmd": "frame",
    "item": {
        "@context": "https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
        "@id": "urn:temp:3",
        "@type": "oa:Annotation",
        "hasBody": [
            {
                "@id": "http://purl.obolibrary.org/obo/GO_0032797",
                "@type": "oa:SemanticTag",
                "rdfs:label": "SMN complex"
            },
            {
                "@id": "http://purl.obolibrary.org/obo/PR_000015349",
                "@type": "oa:SemanticTag",
                "rdfs:label": "small nuclear ribonucleoprotein-associated protein N"
            }
        ],
        "motivatedBy": "oa:tagging",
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
                "@id": "urn:domeoclient:uuid:1E83B800-CB2B-4A64-A463-25716CC89927",
                "@type": "oa:SpecificResource",
                "hasSource": {
                    "@id": "http://www.ncbi.nlm.nih.gov/pubmed/17561409",
                    "@type": "dctypes:Text",
                    "format": "text/html",
                    "http://purl.org/dc/terms/title": "Abnormal motor phenotype in the SMNDelta7 mouse model of spinal muscular atrophy.",
                    "http://purl.org/vocab/frbr/core#embodimentOf": {
                        "http://prismstandard.org/namespaces/basic/2.0/doi": "10.1016/j.nbd.2007.04.009",
                        "http://purl.org/spar/fabio#hasPubMedId": "17561409",
                        "http://purl.org/spar/fabio#hasPubMedCentralId": "PMC2700002",
                        "http://purl.org/dc/terms/title": "Abnormal motor phenotype in the SMNDelta7 mouse model of spinal muscular atrophy."
                    }
                },
                "hasSelector": {
                    "@type": "oa:TextQuoteSelector",
                    "exact": "SMN",
                    "prefix": "Spinal muscular atrophy (SMA) is a recessive motor neuron disease that affects motor neurons in the anterior horn of the spinal cord. SMA results from the reduction of SMN (survival motor neuron) protein. Even though ",
                    "suffix": " is ubiquitously expressed, motor neurons are more sensitive to the reduction in SMN than other cell types. We have previously generated mouse models of SMA with varying degrees of clinical severity. So as to more clearly understand the pathogenesis of m"
                }
            }
        ]
    }
}
```


