# Updating an annotation set

If you have a URI for an existing annotation set,
e.g. http://localhost:8080/s/annotationset/21B38805-54AD-4E77-839A-ED28A40EBC5F
from the [create annotation set example](Example-Creating-AnnotationSet), 
then you can amend that annotation set with a `PUT`.

**NOTE:** There is a [bug #16](https://github.com/Annotopia/Annotopia/issues/16) in that
the body you must use for `PUT` does not match the one from `GET`. 

The JSON document to submit must contain `apiKey` and `set`, which contains the modified
annotation set, where the `Annotation` to modify/add MUST have the property `hasChanged: true`. (The remaining annotations are ignored)

Example:


```json
{
    "apiKey": "164bb0e0-248f-11e4-8c21-0800200c9a66",
    "set": {
        "@context": "https://rawgit.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json",
        "@id": "http://localhost:8080/s/annotationset/8C722E32-6E63-4517-907E-3A2899FAA321",
        "@type": "at:AnnotationSet",
        "label": "Utopia set",
        "annotations": [ 
            { "@id": "urn:uuid:8e8d3ebf-c696-45be-8d1f-9df860c359ea",
              "@type": "oa:Annotation",
              "hasChanged": "true",
              "hasBody": [
                  {
                      "@type": [
                          "cnt:ContentAsText",
                          "dctypes:Text"
                      ],
                      "format": "text/plain",
                      "chars": "this is yet another example for page 7"
                  }
              ],
              "hasTarget": [
                  {
                      "@id": "urn:uuid:0352648d-c80d-465d-a01a-c5dff31d4601",
                      "@type": "oa:SpecificResource",
                      "hasSource": {
                          "@id": "https://example.com/page5",
                          "@type": "dctypes:Text",
                          "format": "text/html"
                      },
                      "hasSelector": {
                          "@type": "oa:TextQuoteSelector",
                          "exact": "page 7",
                          "prefix": "This example is from ",
                          "suffix": " at example.com"
                      }
                  }
              ]
          }
        ]
    }
}
```

To submit this, you must `PUT` it to the annotation set URI with the `Content-Type: application/json`:

    curl -i -X PUT http://localhost:8080/s/annotationset/8C722E32-6E63-4517-907E-3A2899FAA321 \
        -d @annotation-set-update.json -H "Content-Type: application/json"

```
HTTP/1.1 100 Continue


HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Content-Type: text/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Mon, 30 Mar 2015 10:52:56 GMT
```

```json
{"status":"saved", "result": {"duration": "7053ms","graphs":"1","set":[{
  "@graph" : [ {
    "@id" : "_:b0",
    "@type" : "http://www.w3.org/ns/oa#TextQuoteSelector",
    "exact" : "page 7",
    "prefix" : "This example is from ",
    "suffix" : " at example.com"
  }, {
    "@id" : "http://localhost:8080/s/annotation/05E385BE-1BC7-4BCD-9F70-A743384975EB",
    "@type" : "http://www.w3.org/ns/oa#Annotation",
    "lastUpdateOn" : "2015-03-30T11:52:56+0100",
    "previousVersion" : "urn:uuid:8e8d3ebf-c696-45be-8d1f-9df860c359ea",
    "hasBody" : "http://localhost:8080/s/content/9984262A-D773-4D0F-9683-AE40D350147B",
    "hasTarget" : "http://localhost:8080/s/resource/3468D6AA-0708-440D-9CBB-EB4E7550F7F8"
  }, {
    "@id" : "http://localhost:8080/s/annotationset/8C722E32-6E63-4517-907E-3A2899FAA321",
    "@type" : "http://purl.org/annotopia#AnnotationSet",
    "annotations" : "http://localhost:8080/s/annotation/05E385BE-1BC7-4BCD-9F70-A743384975EB",
    "lastUpdateOn" : "2015-03-30T11:52:56+0100",
    "version" : "1",
    "label" : "Utopia set"
  }, {
    "@id" : "http://localhost:8080/s/content/9984262A-D773-4D0F-9683-AE40D350147B",
    "@type" : [ "http://purl.org/dc/dcmitype/Text", "http://www.w3.org/2011/content#ContentAsText" ],
    "format" : "text/plain",
    "previousVersion" : "blank",
    "chars" : "this is yet another example for page 7"
  }, {
    "@id" : "http://localhost:8080/s/resource/3468D6AA-0708-440D-9CBB-EB4E7550F7F8",
    "@type" : "http://www.w3.org/ns/oa#SpecificResource",
    "previousVersion" : "urn:uuid:0352648d-c80d-465d-a01a-c5dff31d4601",
    "hasSelector" : "_:b0",
    "hasSource" : "https://example.com/page5"
  }, {
    "@id" : "https://example.com/page5",
    "@type" : "http://purl.org/dc/dcmitype/Text",
    "format" : "text/html"
  } ],
  "@id" : "urn:x-arq:DefaultGraphNode",
  "@context" : {
    "annotations" : {
      "@id" : "http://purl.org/annotopia#annotations",
      "@type" : "@id"
    },
    "label" : "http://www.w3.org/2000/01/rdf-schema#label",
    "version" : "http://purl.org/pav/version",
    "lastUpdateOn" : "http://purl.org/pav/lastUpdateOn",
    "format" : "http://purl.org/dc/elements/1.1/format",
    "previousVersion" : "http://purl.org/pav/previousVersion",
    "chars" : "http://www.w3.org/2011/content#chars",
    "hasSource" : {
      "@id" : "http://www.w3.org/ns/oa#hasSource",
      "@type" : "@id"
    },
    "hasSelector" : {
      "@id" : "http://www.w3.org/ns/oa#hasSelector",
      "@type" : "@id"
    },
    "exact" : "http://www.w3.org/ns/oa#exact",
    "suffix" : "http://www.w3.org/ns/oa#suffix",
    "prefix" : "http://www.w3.org/ns/oa#prefix",
    "hasTarget" : {
      "@id" : "http://www.w3.org/ns/oa#hasTarget",
      "@type" : "@id"
    },
    "hasBody" : {
      "@id" : "http://www.w3.org/ns/oa#hasBody",
      "@type" : "@id"
    }
  }
}]}}
```





