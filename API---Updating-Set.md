# Updating an annotation set

Update an entire annotation set and the annotations within.

If you have a URI for an existing annotation set,
e.g. http://localhost:8090/s/annotationset/6F6BF654-4ABE-40AD-9504-9D73C4CFD2A
from the [create annotation set example](Example-Creating-AnnotationSet), 
then you can amend that annotation set with a `PUT`.

This is a complete replacement of the entire annotation set.
* Existing annotations that are referred to (by ID) in the request body will be updated
* Annotations with unrecognized IDs will be created
* Annotations that were previously in the set and are not mentioned in the request body will be deleted

curl example, assuming an annotation set exists with ID `6F6BF654-4ABE-40AD-9504-9D73C4CFD2A` and a valid API key exists `164bb0e0-248f-11e4-8c21-0800200c9a66`:
To submit this, you must `PUT` it to the annotation set URI with the `Content-Type: application/json`:
```
    curl -i -X PUT http://localhost:8090/s/annotationset/6F6BF654-4ABE-40AD-9504-9D73C4CFD2A \
        -d @annotation-set-update.json \ 
        -H "Content-Type: application/json" \ 
        -H "Authorization: annotopia-api-key 164bb0e0-248f-11e4-8c21-0800200c9a66"
```
annotation-set-update.json:
```json
{
   "@context":"https://rawgit.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json",
   "@id":"http://localhost:8090/s/annotationset/6F6BF654-4ABE-40AD-9504-9D73C4CFD2A0",
   "@type":"at:AnnotationSet",
   "label":"Utopia set",
   "createdBy":{
      "@id":"urn:person:uuid:8a70347a4096d318014096d369481234",
      "@type":"foaf:Person",
      "label":"Dr. John Doe",
      "name":"Dr. John Doe"
   },
   "annotations":[
      {
         "@id":"urn:uuid:8e8d3ebf-c696-45be-8d1f-9df860c359ea",
         "@type":"oa:Annotation",
         "hasBody":[
            {
               "@type":[
                  "cnt:ContentAsText",
                  "dctypes:Text"
               ],
               "format":"text/plain",
               "chars":"this is yet another example for page 7"
            }
         ],
         "hasTarget":[
            {
               "@id":"urn:uuid:0352648d-c80d-465d-a01a-c5dff31d4601",
               "@type":"oa:SpecificResource",
               "hasSource":{
                  "@id":"https://example.com/page5",
                  "@type":"dctypes:Text",
                  "format":"text/html"
               },
               "hasSelector":{
                  "@type":"oa:TextQuoteSelector",
                  "exact":"page 7",
                  "prefix":"This example is from ",
                  "suffix":" at example.com"
               }
            }
         ]
      }
   ]
}
```
```
HTTP/1.1 100 Continue

HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Content-Type: text/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Mon, 11 May 2015 13:09:49 GMT
```

```json
{
  "@id" : "http://localhost:8090/s/annotationset/6F6BF654-4ABE-40AD-9504-9D73C4CFD2A0",
  "@type" : "at:AnnotationSet",
  "annotations" : [ {
    "@id" : "http://localhost:8090/s/annotation/6E8BB74C-23DC-48B3-900B-4F41519224F3",
    "@type" : "oa:Annotation",
    "previousVersion" : "urn:uuid:8e8d3ebf-c696-45be-8d1f-9df860c359ea",
    "annotatedBy" : null,
    "hasBody" : {
      "@id" : "http://localhost:8090/s/content/D7DD9D21-1A2E-4EF4-A3CE-A9DD1AA00837",
      "@type" : [ "dctypes:Text", "cnt:ContentAsText" ],
      "format" : "text/plain",
      "previousVersion" : "blank",
      "chars" : "this is yet another example for page 7"
    },
    "hasTarget" : {
      "@id" : "http://localhost:8090/s/resource/112B9C24-47BD-4E89-B866-33C7E5F89720",
      "@type" : "oa:SpecificResource",
      "previousVersion" : "urn:uuid:0352648d-c80d-465d-a01a-c5dff31d4601",
      "hasSelector" : {
        "@id" : "_:b0",
        "@type" : "oa:TextQuoteSelector",
        "exact" : "page 7",
        "prefix" : "This example is from ",
        "suffix" : " at example.com"
      },
      "hasSource" : {
        "@id" : "https://example.com/page5",
        "@type" : "dctypes:Text",
        "format" : "text/html"
      }
    }
  } ],
  "createdBy" : {
    "@id" : "urn:person:uuid:8a70347a4096d318014096d369481234",
    "@type" : "foaf:Person",
    "label" : "Dr. John Doe",
    "name" : "Dr. John Doe"
  },
  "lastUpdateOn" : "2015-05-11T14:19:59BST",
  "label" : "Utopia set",
  "@context" : {
    "at" : "http://purl.org/annotopia#",
    "pav" : "http://purl.org/pav/",
    "oa" : "http://www.w3.org/ns/oa#",
    "lit" : "http://www.example.org/lit-annotation-ns#",
    "cnt" : "http://www.w3.org/2011/content#",
    "dc" : "http://purl.org/dc/elements/1.1/",
    "dcterms" : "http://purl.org/dc/terms/",
    "dctypes" : "http://purl.org/dc/dcmitype/",
    "foaf" : "http://xmlns.com/foaf/0.1/",
    "rdf" : "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "rdfs" : "http://www.w3.org/2000/01/rdf-schema#",
    "skos" : "http://www.w3.org/2004/02/skos/core#",
    "prov" : "http://www.w3.org/ns/prov#",
    "trig" : "http://www.w3.org/2004/03/trix/rdfg-1/",
    "xsd" : "http://www.w3.org/2001/XMLSchema#",
    "hasBody" : {
      "@id" : "oa:hasBody",
      "@type" : "@id"
    },
    "hasTarget" : {
      "@id" : "oa:hasTarget",
      "@type" : "@id"
    },
    "hasSource" : {
      "@id" : "oa:hasSource",
      "@type" : "@id"
    },
    "hasSelector" : {
      "@id" : "oa:hasSelector",
      "@type" : "@id"
    },
    "hasState" : {
      "@id" : "oa:hasState",
      "@type" : "@id"
    },
    "hasScope" : {
      "@id" : "oa:hasScope",
      "@type" : "@id"
    },
    "annotatedBy" : {
      "@id" : "oa:annotatedBy",
      "@type" : "@id"
    },
    "serializedBy" : {
      "@id" : "oa:serializedBy",
      "@type" : "@id"
    },
    "motivatedBy" : {
      "@id" : "oa:motivatedBy",
      "@type" : "@id"
    },
    "equivalentTo" : {
      "@id" : "oa:equivalentTo",
      "@type" : "@id"
    },
    "styledBy" : {
      "@id" : "oa:styledBy",
      "@type" : "@id"
    },
    "cachedSource" : {
      "@id" : "oa:cachedSource",
      "@type" : "@id"
    },
    "conformsTo" : {
      "@id" : "dcterms:conformsTo",
      "@type" : "@id"
    },
    "default" : {
      "@id" : "oa:default",
      "@type" : "@id"
    },
    "item" : {
      "@id" : "oa:item",
      "@type" : "@id"
    },
    "first" : {
      "@id" : "rdf:first",
      "@type" : "@id"
    },
    "rest" : {
      "@id" : "rdf:rest",
      "@type" : "@id",
      "@container" : "@list"
    },
    "chars" : "cnt:chars",
    "bytes" : "cnt:bytes",
    "format" : "dc:format",
    "annotatedAt" : "oa:annotatedAt",
    "serializedAt" : "oa:serializedAt",
    "when" : "oa:when",
    "value" : "rdf:value",
    "start" : "oa:start",
    "end" : "oa:end",
    "exact" : "oa:exact",
    "prefix" : "oa:prefix",
    "suffix" : "oa:suffix",
    "label" : "rdfs:label",
    "name" : "foaf:name",
    "mbox" : "foaf:mbox",
    "styleClass" : "oa:styleClass",
    "createdAt" : "pav:createdAt",
    "createdBy" : {
      "@id" : "pav:createdBy",
      "@type" : "@id"
    },
    "createdWith" : {
      "@id" : "pav:createdWith",
      "@type" : "@id"
    },
    "lastUpdateOn" : "pav:lastUpdateOn",
    "version" : "pav:version",
    "previousVersion" : "pav:previousVersion",
    "description" : "dcterms:description",
    "targets" : "at:targets",
    "hasChanged" : "at:hasChanged",
    "annotations" : {
      "@id" : "at:annotations",
      "@type" : "@id",
      "@container" : "@set"
    },
    "permissions" : "at:permissions",
    "read" : "at:read",
    "admin" : "at:admin",
    "update" : "at:update",
    "delete" : "at:delete",
    "comment" : "at:comment"
  }
}
```
