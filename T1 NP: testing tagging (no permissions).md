### 1. One semantic tags on a text fragment

#### Summary

|  Feature |  Value |  
|---|---|
|  Client |  Domeo |
|  Motivation | tagging  |
|  Bodies #| 1 Semantic Tags | 
|  Creator | Person  | 

#### CURL

### 2. Two semantic tags on a text fragment

#### Summary

|  Feature |  Value |  
|---|---|
|  Client |  Domeo |
|  Motivation | tagging  |
|  Bodies #| 2 Semantic Tags | 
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