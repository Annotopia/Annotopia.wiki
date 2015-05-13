** NOTE the response format of this method is outdated and will soon change **

# Creating a simple annotation set

The below create a simple annotation set with a 
[text quote selection](http://www.w3.org/TR/2014/WD-annotation-model-20141211/#text-quote-selector)
of `DBPedia` with a `prefix` and an empty `suffix`.

```json
{
   "@context":"https://rawgit.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json",
   "@type":"at:AnnotationSet",
   "label":"A brand new annotation set",
   "annotations":[
      {
         "@type":"oa:Annotation",
         "hasBody":[
            {
               "@type":[
                  "cnt:ContentAsText",
                  "dctypes:Text"
               ],
               "format":"text/plain",
               "chars":"this is another example for page 5"
            }
         ],
         "hasTarget":[
            {
               "@id":"urn:uuid:e9d477a8-54cb-4479-aadf-054a5e778360",
               "@type":"oa:SpecificResource",
               "hasSource":{
                  "@id":"https://github.com/annotopia",
                  "@type":"dctypes:Text",
                  "format":"text/html"
               },
               "hasSelector":{
                  "@type":"oa:TextQuoteSelector",
                  "exact":"DBpedia",
                  "prefix":"Connector to ",
                  "suffix":""
               }
            }
         ]
      }
   ]
}
```

Submit as `Content-Type: application/json` to the equivalent http://localhost:8090/s/annotationset - e.g.

    curl -i -XPOST -H "Authorization: annotopia-api-key 164bb0e0-248f-11e4-8c21-0800200c9a66" -H "Content-Type: application/json" -d@annotation-set-simple.json http://localhost:8090/s/annotationset


The URI of the created Annotation Set is included in the response by looking for the JSON element with `@type: at:AnnotationSet`, e.g. 
http://localhost:8090/s/annotationset/187FDE5F-4CEB-41BB-8639-9EE6FC153CEC below.


```
HTTP/1.1 100 Continue

HTTP/1.1 201 Created
Server: Apache-Coyote/1.1
Content-Type: text/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 13 May 2015 13:33:44 GMT
```

```json
{
   "@id":"http://localhost:8090/s/annotationset/187FDE5F-4CEB-41BB-8639-9EE6FC153CEC",
   "@type":"at:AnnotationSet",
   "annotations":[
      {
         "@id":"http://localhost:8090/s/annotation/538A6F59-C550-486B-BE15-068C1B93EE28",
         "@type":"oa:Annotation",
         "lastUpdateOn":"2015-05-13T14:33:42+0100",
         "previousVersion":"0a64ed88b478b58ddbaf565f4afb91a2",
         "annotatedBy":null,
         "hasBody":{
            "@id":"http://localhost:8090/s/content/D9CAC48D-AEF1-44BB-AA34-5D0E046107D1",
            "@type":[
               "cnt:ContentAsText",
               "dctypes:Text"
            ],
            "format":"text/plain",
            "previousVersion":"blank",
            "chars":"this is another example for page 5"
         },
         "hasTarget":{
            "@id":"http://localhost:8090/s/resource/0DFFB260-7AF3-4625-A34C-E62AA311D29D",
            "@type":"oa:SpecificResource",
            "previousVersion":"urn:uuid:e9d477a8-54cb-4479-aadf-054a5e778360",
            "hasSelector":{
               "@id":"_:b0",
               "@type":"oa:TextQuoteSelector",
               "exact":"DBpedia",
               "prefix":"Connector to ",
               "suffix":""
            },
            "hasSource":{
               "@id":"https://github.com/annotopia",
               "@type":"dctypes:Text",
               "format":"text/html"
            }
         }
      }
   ],
   "createdBy":null,
   "lastUpdateOn":"2015-05-13T14:33:42+0100",
   "previousVersion":"blank",
   "version":"1",
   "label":"A brand new annotation set",
   "@context":{
      "at":"http://purl.org/annotopia#",
      "pav":"http://purl.org/pav/",
      "oa":"http://www.w3.org/ns/oa#",
      "lit":"http://www.example.org/lit-annotation-ns#",
      "cnt":"http://www.w3.org/2011/content#",
      "dc":"http://purl.org/dc/elements/1.1/",
      "dcterms":"http://purl.org/dc/terms/",
      "dctypes":"http://purl.org/dc/dcmitype/",
      "foaf":"http://xmlns.com/foaf/0.1/",
      "rdf":"http://www.w3.org/1999/02/22-rdf-syntax-ns#",
      "rdfs":"http://www.w3.org/2000/01/rdf-schema#",
      "skos":"http://www.w3.org/2004/02/skos/core#",
      "prov":"http://www.w3.org/ns/prov#",
      "trig":"http://www.w3.org/2004/03/trix/rdfg-1/",
      "xsd":"http://www.w3.org/2001/XMLSchema#",
      "hasBody":{
         "@id":"oa:hasBody",
         "@type":"@id"
      },
      "hasTarget":{
         "@id":"oa:hasTarget",
         "@type":"@id"
      },
      "hasSource":{
         "@id":"oa:hasSource",
         "@type":"@id"
      },
      "hasSelector":{
         "@id":"oa:hasSelector",
         "@type":"@id"
      },
      "hasState":{
         "@id":"oa:hasState",
         "@type":"@id"
      },
      "hasScope":{
         "@id":"oa:hasScope",
         "@type":"@id"
      },
      "annotatedBy":{
         "@id":"oa:annotatedBy",
         "@type":"@id"
      },
      "serializedBy":{
         "@id":"oa:serializedBy",
         "@type":"@id"
      },
      "motivatedBy":{
         "@id":"oa:motivatedBy",
         "@type":"@id"
      },
      "equivalentTo":{
         "@id":"oa:equivalentTo",
         "@type":"@id"
      },
      "styledBy":{
         "@id":"oa:styledBy",
         "@type":"@id"
      },
      "cachedSource":{
         "@id":"oa:cachedSource",
         "@type":"@id"
      },
      "conformsTo":{
         "@id":"dcterms:conformsTo",
         "@type":"@id"
      },
      "default":{
         "@id":"oa:default",
         "@type":"@id"
      },
      "item":{
         "@id":"oa:item",
         "@type":"@id"
      },
      "first":{
         "@id":"rdf:first",
         "@type":"@id"
      },
      "rest":{
         "@id":"rdf:rest",
         "@type":"@id",
         "@container":"@list"
      },
      "chars":"cnt:chars",
      "bytes":"cnt:bytes",
      "format":"dc:format",
      "annotatedAt":"oa:annotatedAt",
      "serializedAt":"oa:serializedAt",
      "when":"oa:when",
      "value":"rdf:value",
      "start":"oa:start",
      "end":"oa:end",
      "exact":"oa:exact",
      "prefix":"oa:prefix",
      "suffix":"oa:suffix",
      "label":"rdfs:label",
      "name":"foaf:name",
      "mbox":"foaf:mbox",
      "styleClass":"oa:styleClass",
      "createdAt":"pav:createdAt",
      "createdBy":{
         "@id":"pav:createdBy",
         "@type":"@id"
      },
      "createdWith":{
         "@id":"pav:createdWith",
         "@type":"@id"
      },
      "lastUpdateOn":"pav:lastUpdateOn",
      "version":"pav:version",
      "previousVersion":"pav:previousVersion",
      "description":"dcterms:description",
      "targets":"at:targets",
      "hasChanged":"at:hasChanged",
      "annotations":{
         "@id":"at:annotations",
         "@type":"@id",
         "@container":"@set"
      },
      "permissions":"at:permissions",
      "read":"at:read",
      "admin":"at:admin",
      "update":"at:update",
      "delete":"at:delete",
      "comment":"at:comment"
   }
}
```

# Identifiers

Any annotation identifiers used in the POST-ed message will be replaced with 
a local URI minted by Annotopia. For example, above we submitted a
`oa:SpecificResource` with the `@id: urn:uuid:e9d477a8-54cb-4479-aadf-054a5e778360`,
but in the created annotation set, Annotopia replaced this URI 
and referred to the original URI with `previousVersion`

```
{
      "@id" : "http://localhost:8090/s/resource/0DFFB260-7AF3-4625-A34C-E62AA311D29D",
      "@type" : "oa:SpecificResource",
      "previousVersion" : "urn:uuid:e9d477a8-54cb-4479-aadf-054a5e778360",
      "hasSelector" : { ... etc.
}
```

This means that an annotation uploaded to multiple annotation servers will 
have distinct URIs, but will refer to the same `previousVersion`.

URIs are always replaced for the annotation set, annotations and specific sources.
The safest `@id` to use when uploading is a randomly generated
[urn:uuid](http://www.ietf.org/rfc/rfc4122) as in the example above, although
`@id` is not required.


# Retrieving an annotation set

To retrieve an annotation set, you need to append the equivalent of `?apiKey=164bb0e0-248f-11e4-8c21-0800200c9a66` of the 
returned annotation set URI.

```
$ curl -i -H "Authorization: annotopia-api-key 164bb0e0-248f-11e4-8c21-0800200c9a66" http://localhost:8090/s/annotationset/187FDE5F-4CEB-41BB-8639-9EE6FC153CEC

HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Content-Type: text/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Wed, 13 May 2015 13:38:58 GMT
```

```json
{
   "@id":"http://localhost:8090/s/annotationset/187FDE5F-4CEB-41BB-8639-9EE6FC153CEC",
   "@type":"at:AnnotationSet",
   "annotations":[
      {
         "@id":"http://localhost:8090/s/annotation/538A6F59-C550-486B-BE15-068C1B93EE28",
         "@type":"oa:Annotation",
         "lastUpdateOn":"2015-05-13T14:33:42+0100",
         "previousVersion":"0a64ed88b478b58ddbaf565f4afb91a2",
         "annotatedBy":null,
         "hasBody":{
            "@id":"http://localhost:8090/s/content/D9CAC48D-AEF1-44BB-AA34-5D0E046107D1",
            "@type":[
               "cnt:ContentAsText",
               "dctypes:Text"
            ],
            "format":"text/plain",
            "previousVersion":"blank",
            "chars":"this is another example for page 5"
         },
         "hasTarget":{
            "@id":"http://localhost:8090/s/resource/0DFFB260-7AF3-4625-A34C-E62AA311D29D",
            "@type":"oa:SpecificResource",
            "previousVersion":"urn:uuid:e9d477a8-54cb-4479-aadf-054a5e778360",
            "hasSelector":{
               "@id":"_:b0",
               "@type":"oa:TextQuoteSelector",
               "exact":"DBpedia",
               "prefix":"Connector to ",
               "suffix":""
            },
            "hasSource":{
               "@id":"https://github.com/annotopia",
               "@type":"dctypes:Text",
               "format":"text/html"
            }
         }
      }
   ],
   "createdBy":null,
   "lastUpdateOn":"2015-05-13T14:33:42+0100",
   "previousVersion":"blank",
   "version":"1",
   "label":"A brand new annotation set",
   "@context":{
      "at":"http://purl.org/annotopia#",
      "pav":"http://purl.org/pav/",
      "oa":"http://www.w3.org/ns/oa#",
      "lit":"http://www.example.org/lit-annotation-ns#",
      "cnt":"http://www.w3.org/2011/content#",
      "dc":"http://purl.org/dc/elements/1.1/",
      "dcterms":"http://purl.org/dc/terms/",
      "dctypes":"http://purl.org/dc/dcmitype/",
      "foaf":"http://xmlns.com/foaf/0.1/",
      "rdf":"http://www.w3.org/1999/02/22-rdf-syntax-ns#",
      "rdfs":"http://www.w3.org/2000/01/rdf-schema#",
      "skos":"http://www.w3.org/2004/02/skos/core#",
      "prov":"http://www.w3.org/ns/prov#",
      "trig":"http://www.w3.org/2004/03/trix/rdfg-1/",
      "xsd":"http://www.w3.org/2001/XMLSchema#",
      "hasBody":{
         "@id":"oa:hasBody",
         "@type":"@id"
      },
      "hasTarget":{
         "@id":"oa:hasTarget",
         "@type":"@id"
      },
      "hasSource":{
         "@id":"oa:hasSource",
         "@type":"@id"
      },
      "hasSelector":{
         "@id":"oa:hasSelector",
         "@type":"@id"
      },
      "hasState":{
         "@id":"oa:hasState",
         "@type":"@id"
      },
      "hasScope":{
         "@id":"oa:hasScope",
         "@type":"@id"
      },
      "annotatedBy":{
         "@id":"oa:annotatedBy",
         "@type":"@id"
      },
      "serializedBy":{
         "@id":"oa:serializedBy",
         "@type":"@id"
      },
      "motivatedBy":{
         "@id":"oa:motivatedBy",
         "@type":"@id"
      },
      "equivalentTo":{
         "@id":"oa:equivalentTo",
         "@type":"@id"
      },
      "styledBy":{
         "@id":"oa:styledBy",
         "@type":"@id"
      },
      "cachedSource":{
         "@id":"oa:cachedSource",
         "@type":"@id"
      },
      "conformsTo":{
         "@id":"dcterms:conformsTo",
         "@type":"@id"
      },
      "default":{
         "@id":"oa:default",
         "@type":"@id"
      },
      "item":{
         "@id":"oa:item",
         "@type":"@id"
      },
      "first":{
         "@id":"rdf:first",
         "@type":"@id"
      },
      "rest":{
         "@id":"rdf:rest",
         "@type":"@id",
         "@container":"@list"
      },
      "chars":"cnt:chars",
      "bytes":"cnt:bytes",
      "format":"dc:format",
      "annotatedAt":"oa:annotatedAt",
      "serializedAt":"oa:serializedAt",
      "when":"oa:when",
      "value":"rdf:value",
      "start":"oa:start",
      "end":"oa:end",
      "exact":"oa:exact",
      "prefix":"oa:prefix",
      "suffix":"oa:suffix",
      "label":"rdfs:label",
      "name":"foaf:name",
      "mbox":"foaf:mbox",
      "styleClass":"oa:styleClass",
      "createdAt":"pav:createdAt",
      "createdBy":{
         "@id":"pav:createdBy",
         "@type":"@id"
      },
      "createdWith":{
         "@id":"pav:createdWith",
         "@type":"@id"
      },
      "lastUpdateOn":"pav:lastUpdateOn",
      "version":"pav:version",
      "previousVersion":"pav:previousVersion",
      "description":"dcterms:description",
      "targets":"at:targets",
      "hasChanged":"at:hasChanged",
      "annotations":{
         "@id":"at:annotations",
         "@type":"@id",
         "@container":"@set"
      },
      "permissions":"at:permissions",
      "read":"at:read",
      "admin":"at:admin",
      "update":"at:update",
      "delete":"at:delete",
      "comment":"at:comment"
   }
}
```
