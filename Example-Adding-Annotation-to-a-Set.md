# Add annotation to a set

Create a single annotation and add it to a given set.

`curl` example, assuming an annotation set exists with ID `A1AE5DCC-9971-4E34-953D-A441FD6AC476`, and a valid API key exists `164bb0e0-248f-11e4-8c21-0800200c9a66`:

```
curl -i -H "Authorization: annotopia-api-key 164bb0e0-248f-11e4-8c21-0800200c9a66" \ 
        -H "Content-Type: application/json" \
        -X POST http://localhost:8090/s/annotationset/A1AE5DCC-9971-4E34-953D-A441FD6AC476/annotations/ \ 
        -d@/path/to/annotation-body.json
```

Where annotation-body.json looks something like this:
```
{
   "@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
   "@id":"urn:temp:3",
   "@type":"oa:Annotation",
   "hasBody":[
      {
         "@type":[
            "cnt:ContentAsText",
            "dctypes:Text"
         ],
         "cnt:chars":"AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables “stand-off” or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation.",
         "dc:format":"text/plain"
      }
   ],
   "motivatedBy":"oa:commenting",
   "annotatedBy":{
      "@id":"http://orcid.org/0000-0002-5156-2703",
      "@type":"foaf:Person",
      "foaf:name":"Paolo Ciccarese"
   },
   "annotatedAt":"2014-07-28T20:56:11-5000",
   "serializedBy":"urn:application:domeo",
   "serializedAt":"2014-07-28T20:57:11-5000",
   "hasTarget":[
      {
         "@id":"urn:temp:4",
         "@type":"oa:SpecificResource",
         "hasSelector":{
            "@type":"oa:TextQuoteSelector",
            "exact":"Annotation Ontology (AO)",
            "prefix":"with the scientific document, in the form of an ",
            "suffix":", thus closing this gap and enabling application of"
         },
         "hasSource":{
            "@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/",
            "@type":"dctypes:Text",
            "format":"text/html",
            "http://purl.org/vocab/frbr/core#embodimentOf":{
               "http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4",
               "http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4"
            }
         }
      }
   ]
}
```