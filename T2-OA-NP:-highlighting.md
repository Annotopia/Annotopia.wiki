Test One, Open Annotation, No Permissions, Highlighting

### 1. A highlight on a text fragment

#### Summary

|  Feature |  Value |  
|---|---|
|  Client |  Domeo |
|  Motivation | Highlighting  |
|  Target |  Text fragment |
|  Bodies | none | 
|  Creator | Person  | 

#### CURL

    curl -i -X POST http://localhost:8090/s/annotation -H "Content-Type: application/json" \
	 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:3","@type":"oa:Annotation","motivatedBy":"oa:highlighting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-12-05T14:35:46-0500","serializedBy":"urn:application:domeo","serializedAt":"2014-07-28T20:57:11-5000","hasTarget":[{"@id":"urn:domeoclient:uuid:84B0B51D-112B-406A-88E0-FC90C43B5E01","@type":"oa:SpecificResource","hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/pubmed/10679938","@type":"dctypes:Text","format":"text/html","http://purl.org/dc/terms/title":"An update of the mutation spectrum of the survival motor neuron gene (SMN1) in autosomal recessive spinal muscular atrophy (SMA).","http://purl.org/vocab/frbr/core#embodimentOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1002/(SICI)1098-1004(200003)15:3<228::AID-HUMU3>3.0.CO;2-9","http://purl.org/spar/fabio#hasPubMedId":"10679938","http://purl.org/dc/terms/title":"An update of the mutation spectrum of the survival motor neuron gene (SMN1) in autosomal recessive spinal muscular atrophy (SMA)."}},"hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Spinal muscular atrophy (SMA) is characterized by degeneration of motor neurons in the spinal cord, causing progressive weakness of the limbs and trunk, followed by muscle atrophy","prefix":"","suffix":". SMA is one of the most frequent autosomal recessive diseases, with a carrier frequency of 1 in 50 and the most common genetic cause of childhood mortality. The phenotype is extremely variable, and patients have been classified in type I-III SMA based o"}}]}}'

#### Payload
```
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
        "annotatedAt": "2014-12-05T14:35:46-0500",
        "serializedBy": "urn:application:domeo",
        "serializedAt": "2014-07-28T20:57:11-5000",
        "hasTarget": [
                    {
                        "@id": "urn:domeoclient:uuid:84B0B51D-112B-406A-88E0-FC90C43B5E01",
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
                            "exact": "Spinal muscular atrophy (SMA) is characterized by degeneration of motor neurons in the spinal cord, causing progressive weakness of the limbs and trunk, followed by muscle atrophy",
                            "prefix": "",
                            "suffix": ". SMA is one of the most frequent autosomal recessive diseases, with a carrier frequency of 1 in 50 and the most common genetic cause of childhood mortality. The phenotype is extremely variable, and patients have been classified in type I-III SMA based o"
                        }
                    }
                ]
    }
}
```