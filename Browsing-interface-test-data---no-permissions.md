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
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","hasBody":[{"@id":"http://ontology.neuinfo.org/NIF/BiomaterialEntities/NIF-Molecule.owl#nlx_mol_20090709","@type":"oa:SemanticTag","rdfs:label":"Beta-Amyloid 42","at:source":{"@id":"http://data.bioontology.org/ontologies/NIFSTD","rdfs:label":"Neuroscience Information Framework (NIF) Standard Ontology"}},{"@id":"http://ontology.neuinfo.org/NIF/BiomaterialEntities/NIF-Molecule.owl#sao1143333050","@type":"oa:SemanticTag","rdfs:label":"Amyloid Precursor Protein","at:source":{"@id":"http://data.bioontology.org/ontologies/NIFSTD","rdfs:label":"Neuroscience Information Framework (NIF) Standard Ontology"}}],"motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-28T20:56:11-5000","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:domeoclient:uuid:B597A08B-095D-4754-8F8B-0DD8E9E1F519","@type":"oa:SpecificResource","hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pubmed/7758106","@type":"dctypes:Text","format":"text/html","http://purl.org/dc/terms/title":"beta-Amyloid precursor protein-deficient mice show reactive gliosis and decreased locomotor activity.","http://purl.org/vocab/frbr/core#embodimentOf":{"http://purl.org/spar/fabio#hasPubMedId":"7758106","http://purl.org/dc/terms/title":"beta-Amyloid precursor protein-deficient mice show reactive gliosis and decreased locomotor activity."}},"hasSelector":{"@type":"oa:TextQuoteSelector","exact":"beta-amyloid precursor protein (APP)","prefix":"In several pedigrees of early onset familial Alzheimer's disease (FAD), point mutations in the ","suffix":" gene are genetically linked to the disease. This finding implicates APP in the pathogenesis of Alzheimer's disease in these individuals. To understand the in vivo function of APP and its processing, we have generated an APP-null mutation in mice. Homozy"}}]}}'

Indented:
```
{
    "apiKey": "164bb0e0-248f-11e4-8c21-0800200c9a66",
    "outCmd": "frame",
    "item": {
        "@context": "https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
        "@id": "urn:temp:3",
        "hasBody": [
            {
                "@id": "http://ontology.neuinfo.org/NIF/BiomaterialEntities/NIF-Molecule.owl#nlx_mol_20090709",
                "@type": "oa:SemanticTag",
                "rdfs:label": "Beta-Amyloid 42",
                "at:source": {
                    "@id": "http://data.bioontology.org/ontologies/NIFSTD",
                    "rdfs:label": "Neuroscience Information Framework (NIF) Standard Ontology"
                }
            },
            {
                "@id": "http://ontology.neuinfo.org/NIF/BiomaterialEntities/NIF-Molecule.owl#sao1143333050",
                "@type": "oa:SemanticTag",
                "rdfs:label": "Amyloid Precursor Protein",
                "at:source": {
                    "@id": "http://data.bioontology.org/ontologies/NIFSTD",
                    "rdfs:label": "Neuroscience Information Framework (NIF) Standard Ontology"
                }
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
                "@id": "urn:domeoclient:uuid:B597A08B-095D-4754-8F8B-0DD8E9E1F519",
                "@type": "oa:SpecificResource",
                "hasSource": {
                    "@id": "http://www.ncbi.nlm.nih.gov/pubmed/7758106",
                    "@type": "dctypes:Text",
                    "format": "text/html",
                    "http://purl.org/dc/terms/title": "beta-Amyloid precursor protein-deficient mice show reactive gliosis and decreased locomotor activity.",
                    "http://purl.org/vocab/frbr/core#embodimentOf": {
                        "http://purl.org/spar/fabio#hasPubMedId": "7758106",
                        "http://purl.org/dc/terms/title": "beta-Amyloid precursor protein-deficient mice show reactive gliosis and decreased locomotor activity."
                    }
                },
                "hasSelector": {
                    "@type": "oa:TextQuoteSelector",
                    "exact": "beta-amyloid precursor protein (APP)",
                    "prefix": "In several pedigrees of early onset familial Alzheimer's disease (FAD), point mutations in the ",
                    "suffix": " gene are genetically linked to the disease. This finding implicates APP in the pathogenesis of Alzheimer's disease in these individuals. To understand the in vivo function of APP and its processing, we have generated an APP-null mutation in mice. Homozy"
                }
            }
        ]
    }
}
```


