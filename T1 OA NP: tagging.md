Test One, Open Annotation, No Permissions, Tagging

### 1. A semantic tag on a text fragment

#### Summary

|  Feature |  Value |  
|---|---|
|  Client |  Utopia |
|  Motivation | tagging  |
|  Target |  Text fragment |
|  Bodies | 1 Semantic Tags | 
|  Creator | Person  | 

#### CURL

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@id":"http://ontology.neuinfo.org/NIF/Dysfunction/NIF-Dysfunction.owl#nlx_dys_2011002","@type":"oa:SemanticTag","rdfs:label":"Type IV Spinal Muscular Atrophy","at:source":{"@id":"http://data.bioontology.org/ontologies/NIFSTD","rdfs:label":"Neuroscience Information Framework (NIF) Standard Ontology"}}],"motivatedBy":"oa:tagging","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-12-05T14:13:36-0500","serializedBy":"urn:application:utopia","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:domeoclient:uuid:E6D8F955-97F9-4A3D-BF7B-229CDCF959C5","@type":"oa:SpecificResource","hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pubmed/10679938","@type":"dctypes:Text","format":"text/html","http://purl.org/dc/terms/title":"An update of the mutation spectrum of the survival motor neuron gene (SMN1) in autosomal recessive spinal muscular atrophy (SMA).","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1002/(SICI)1098-1004(200003)15:3<228::AID-HUMU3>3.0.CO;2-9","http://purl.org/spar/fabio#hasPubMedId":"10679938","http://purl.org/dc/terms/title":"An update of the mutation spectrum of the survival motor neuron gene (SMN1) in autosomal recessive spinal muscular atrophy (SMA)."}},"hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Spinal muscular atrophy (SMA)","prefix":"","suffix":" is characterized by degeneration of motor neurons in the spinal cord, causing progressive weakness of the limbs and trunk, followed by muscle atrophy. SMA is one of the most frequent autosomal recessive diseases, with a carrier frequency of 1 in 50 and "}}]}}'

#### Payload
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
                "@id": "http://ontology.neuinfo.org/NIF/Dysfunction/NIF-Dysfunction.owl#nlx_dys_2011002",
                "@type": "oa:SemanticTag",
                "rdfs:label": "Type IV Spinal Muscular Atrophy",
                "at:source": {
                    "@id": "http://data.bioontology.org/ontologies/NIFSTD",
                    "rdfs:label": "Neuroscience Information Framework (NIF) Standard Ontology"
                }
            }
        ],
        "motivatedBy": "oa:tagging",
        "annotatedBy": {
            "@id": "http://orcid.org/0000-0002-5156-2703",
            "@type": "foaf:Person",
            "foaf:name": "Paolo Ciccarese"
        },
        "annotatedAt": "2014-12-05T14:13:36-0500",
        "serializedBy": "urn:application:utopia",
        "serializedAt": "2014-07-28T20:57:11-5000",
        "hasTarget": [
            {
                "@id": "urn:domeoclient:uuid:E6D8F955-97F9-4A3D-BF7B-229CDCF959C5",
                "@type": "oa:SpecificResource",
                "hasSource": {
                    "@id": "http://www.ncbi.nlm.nih.gov/pubmed/10679938",
                    "@type": "dctypes:Text",
                    "format": "text/html",
                    "http://purl.org/dc/terms/title": "An update of the mutation spectrum of the survival motor neuron gene (SMN1) in autosomal recessive spinal muscular atrophy (SMA).",
                    "http://purl.org/vocab/frbr/core#embodimentOf": {
                        "http://prismstandard.org/namespaces/basic/2.0/doi": "10.1002/(SICI)1098-1004(200003)15:3<228::AID-HUMU3>3.0.CO;2-9",
                        "http://purl.org/spar/fabio#hasPubMedId": "10679938",
                        "http://purl.org/dc/terms/title": "An update of the mutation spectrum of the survival motor neuron gene (SMN1) in autosomal recessive spinal muscular atrophy (SMA)."
                    }
                },
                "hasSelector": {
                    "@type": "oa:TextQuoteSelector",
                    "exact": "Spinal muscular atrophy (SMA)",
                    "prefix": "",
                    "suffix": " is characterized by degeneration of motor neurons in the spinal cord, causing progressive weakness of the limbs and trunk, followed by muscle atrophy. SMA is one of the most frequent autosomal recessive diseases, with a carrier frequency of 1 in 50 and "
                }
            }
        ]
    }
}
```

### 2. Two semantic tags on a text fragment

#### Summary

|  Feature |  Value |  
|---|---|
|  Client |  Domeo |
|  Motivation | tagging  |
|  Target |  Text fragment |
|  Bodies | 2 Semantic Tags | 
|  Creator | Person  | 

#### CURL

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@id":"http://purl.obolibrary.org/obo/GO_0032797","@type":"oa:SemanticTag","rdfs:label":"SMN complex"},{"@id":"http://purl.obolibrary.org/obo/PR_000015349","@type":"oa:SemanticTag","rdfs:label":"small nuclear ribonucleoprotein-associated protein N"}],"motivatedBy":"oa:tagging","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-07-28T20:56:11-5000","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:domeoclient:uuid:1E83B800-CB2B-4A64-A463-25716CC89927","@type":"oa:SpecificResource","hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pubmed/17561409","@type":"dctypes:Text","format":"text/html","http://purl.org/dc/terms/title":"Abnormal motor phenotype in the SMNDelta7 mouse model of spinal muscular atrophy.","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1016/j.nbd.2007.04.009","http://purl.org/spar/fabio#hasPubMedId":"17561409","http://purl.org/spar/fabio#hasPubMedCentralId":"PMC2700002","http://purl.org/dc/terms/title":"Abnormal motor phenotype in the SMNDelta7 mouse model of spinal muscular atrophy."}},"hasSelector":{"@type":"oa:TextQuoteSelector","exact":"SMN","prefix":"Spinal muscular atrophy (SMA) is a recessive motor neuron disease that affects motor neurons in the anterior horn of the spinal cord. SMA results from the reduction of SMN (survival motor neuron) protein. Even though ","suffix":" is ubiquitously expressed, motor neurons are more sensitive to the reduction in SMN than other cell types. We have previously generated mouse models of SMA with varying degrees of clinical severity. So as to more clearly understand the pathogenesis of m"}}]}}'

#### Payload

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

### 3. A semantic tags on an image

#### Summary

|  Feature |  Value |  
|---|---|
|  Client |  Domeo |
|  Motivation | tagging  |
|  Target |  Image |
|  Bodies | 2 Semantic Tags | 
|  Creator | Person  | 

#### CURL

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","hasBody":[{"@id":"http://purl.obolibrary.org/obo/PR_000004168","@type":"oa:SemanticTag","rdfs:label":"amyloid beta A4 protein"}],"motivatedBy":"oa:tagging","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-12-05T14:25:16-0500","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:domeoclient:uuid:84FF79ED-D9A5-44EF-84F3-2B06DBD3D3CD","@type":"oa:SpecificResource","hasSource":{"@id":"http://upload.wikimedia.org/wikipedia/commons/e/e5/PBB_Protein_APP_image.jpg","@type":"dctypes:StillImage","format":"image/jpeg"},"hasScope":"http://en.wikipedia.org/wiki/Amyloid_precursor_protein"}]}}'

#### Payload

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
                "@id": "http://purl.obolibrary.org/obo/PR_000004168",
                "@type": "oa:SemanticTag",
                "rdfs:label": "amyloid beta A4 protein"
            }
        ],
        "motivatedBy": "oa:tagging",
        "annotatedBy": {
            "@id": "http://orcid.org/0000-0002-5156-2703",
            "@type": "foaf:Person",
            "foaf:name": "Paolo Ciccarese"
        },
        "annotatedAt": "2014-12-05T14:25:16-0500",
        "serializedBy": "urn:application:domeo",
        "serializedAt": "2014-07-28T20:57:11-5000",
        "hasTarget": [
            {
                "@id": "urn:domeoclient:uuid:84FF79ED-D9A5-44EF-84F3-2B06DBD3D3CD",
                "@type": "oa:SpecificResource",
                "hasSource": {
                    "@id": "http://upload.wikimedia.org/wikipedia/commons/e/e5/PBB_Protein_APP_image.jpg",
                    "@type": "dctypes:StillImage",
                    "format": "image/jpeg"
                },
                "hasScope": "http://en.wikipedia.org/wiki/Amyloid_precursor_protein"
            }
        ]
    }
}
```