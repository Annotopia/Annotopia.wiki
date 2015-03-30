# Creating a simple annotation set

The below create a simple annotation set with a 
[text quote selection](http://www.w3.org/TR/2014/WD-annotation-model-20141211/#text-quote-selector)
of `DBPedia` with a `prefix` and an empty `suffix`.

The `apiKey` below is the fixed test apiKey for the `admin` user and should be
replaced with a custom [System apiKey](http://localhost:8080/dashboard/listSystems).

```json
{
    "apiKey": "164bb0e0-248f-11e4-8c21-0800200c9a66",
    "set": {
        "@context": "https://rawgit.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json",
        "@type": "at:AnnotationSet",
        "label": "Utopia set",
        "annotations": [ 
            { "@type": "oa:Annotation",
              "hasBody": [
                  {
                      "@type": [
                          "cnt:ContentAsText",
                          "dctypes:Text"
                      ],
                      "format": "text/plain",
                      "chars": "this is another example for page 5"
                  }
              ],
              "hasTarget": [
                  {
                      "@id": "urn:uuid:e9d477a8-54cb-4479-aadf-054a5e778360",
                      "@type": "oa:SpecificResource",
                      "hasSource": {
                          "@id": "https://github.com/annotopia",
                          "@type": "dctypes:Text",
                          "format": "text/html"
                      },
                      "hasSelector": {
                          "@type": "oa:TextQuoteSelector",
                          "exact": "DBpedia",
                          "prefix": "Connector to ",
                          "suffix": ""
                      }
                  }
              ]
          }
        ]
    }
}
```

Submit as `Content-Type: application/json` to the equivalent http://localhost:8080/s/annotationset - e.g.

    curl -i -XPOST -H "Content-Type: application/json" -d@annotation-set-simple.json http://localhost:8080/s/annotationset


The URI of the created Annotation Set is included in the response by looking for the JSON element with `@type: at:AnnotationSet`, e.g. 
http://localhost:8080/s/annotationset/21B38805-54AD-4E77-839A-ED28A40EBC5F below.


```
HTTP/1.1 100 Continue

HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Content-Type: text/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Mon, 30 Mar 2015 10:16:21 GMT
```

```json
{"status":"saved", "result": {"duration": "1556ms","graphs":"1","set":[{
  "@graph" : [ {
    "@id" : "_:b0",
    "@type" : "oa:TextQuoteSelector",
    "exact" : "DBpedia",
    "prefix" : "Connector to ",
    "suffix" : ""
  }, {
    "@id" : "http://localhost:8080/s/annotation/B506F965-C899-4714-9655-E1A20CEF6A98",
    "@type" : "oa:Annotation",
    "lastUpdateOn" : "2015-03-30T11:16:19+0100",
    "previousVersion" : "87f24da289030ec0cf317380df686149",
    "hasBody" : "http://localhost:8080/s/content/06794A2C-A1E6-4A3C-B279-A0AA70E3D203",
    "hasTarget" : "http://localhost:8080/s/resource/858DCE84-5AB0-48BD-87EF-4DAE6448B24D"
  }, {
    "@id" : "http://localhost:8080/s/annotationset/21B38805-54AD-4E77-839A-ED28A40EBC5F",
    "@type" : "at:AnnotationSet",
    "annotations" : "http://localhost:8080/s/annotation/B506F965-C899-4714-9655-E1A20CEF6A98",
    "lastUpdateOn" : "2015-03-30T11:16:19+0100",
    "previousVersion" : "blank",
    "version" : "1",
    "label" : "Utopia set"
  }, {
    "@id" : "http://localhost:8080/s/content/06794A2C-A1E6-4A3C-B279-A0AA70E3D203",
    "@type" : [ "cnt:ContentAsText", "dctypes:Text" ],
    "format" : "text/plain",
    "previousVersion" : "blank",
    "chars" : "this is another example for page 5"
  }, {
    "@id" : "http://localhost:8080/s/resource/858DCE84-5AB0-48BD-87EF-4DAE6448B24D",
    "@type" : "oa:SpecificResource",
    "previousVersion" : "urn:uuid:e9d477a8-54cb-4479-aadf-054a5e778360",
    "hasSelector" : "_:b0",
    "hasSource" : "https://github.com/annotopia"
  }, {
    "@id" : "https://github.com/annotopia",
    "@type" : "dctypes:Text",
    "format" : "text/html"
  } ],
  "@id" : "urn:x-arq:DefaultGraphNode",
  "@context" : {
    "format" : "http://purl.org/dc/elements/1.1/format",
    "previousVersion" : "http://purl.org/pav/previousVersion",
    "hasSelector" : {
      "@id" : "http://www.w3.org/ns/oa#hasSelector",
      "@type" : "@id"
    },
    "hasSource" : {
      "@id" : "http://www.w3.org/ns/oa#hasSource",
      "@type" : "@id"
    },
    "chars" : "http://www.w3.org/2011/content#chars",
    "suffix" : "http://www.w3.org/ns/oa#suffix",
    "prefix" : "http://www.w3.org/ns/oa#prefix",
    "exact" : "http://www.w3.org/ns/oa#exact",
    "lastUpdateOn" : "http://purl.org/pav/lastUpdateOn",
    "hasTarget" : {
      "@id" : "http://www.w3.org/ns/oa#hasTarget",
      "@type" : "@id"
    },
    "hasBody" : {
      "@id" : "http://www.w3.org/ns/oa#hasBody",
      "@type" : "@id"
    },
    "version" : "http://purl.org/pav/version",
    "annotations" : {
      "@id" : "http://purl.org/annotopia#annotations",
      "@type" : "@id"
    },
    "label" : "http://www.w3.org/2000/01/rdf-schema#label",
    "dc" : "http://purl.org/dc/elements/1.1/",
    "lit" : "http://www.example.org/lit-annotation-ns#",
    "trig" : "http://www.w3.org/2004/03/trix/rdfg-1/",
    "prov" : "http://www.w3.org/ns/prov#",
    "foaf" : "http://xmlns.com/foaf/0.1/",
    "cnt" : "http://www.w3.org/2011/content#",
    "at" : "http://purl.org/annotopia#",
    "dcterms" : "http://purl.org/dc/terms/",
    "rdfs" : "http://www.w3.org/2000/01/rdf-schema#",
    "pav" : "http://purl.org/pav/",
    "oa" : "http://www.w3.org/ns/oa#",
    "xsd" : "http://www.w3.org/2001/XMLSchema#",
    "rdf" : "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "dctypes" : "http://purl.org/dc/dcmitype/",
    "skos" : "http://www.w3.org/2004/02/skos/core#"
  }
}]}}
```

# Identifiers

Any annotation identifiers used in the POST-ed message will be replaced with 
a local URI minted by Annotopia. For example, above we submitted a
`oa:SpecificResource` with the `@id: urn:uuid:e9d477a8-54cb-4479-aadf-054a5e778360`,
but in the created annotation set, Annotopia replaced this URI 
and referred to the original URI with `previousVersion`

```
{
    "@id" : "http://localhost:8080/s/resource/858DCE84-5AB0-48BD-87EF-4DAE6448B24D",
    "@type" : "oa:SpecificResource",
    "previousVersion" : "urn:uuid:e9d477a8-54cb-4479-aadf-054a5e778360",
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
stain@biggie-utopic:~/src/annotopia/utopia-tests$ curl -i http://localhost:8080/s/annotationset/21B38805-54AD-4E77-839A-ED28A40EBC5F?apiKey=164bb0e0-248f-11e4-8c21-0800200c9a66
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Transfer-Encoding: chunked
Date: Mon, 30 Mar 2015 10:20:07 GMT

```

```json
{
  "@graph" : [ {
    "@id" : "_:b0",
    "@type" : "http://www.w3.org/ns/oa#TextQuoteSelector",
    "exact" : "DBpedia",
    "prefix" : "Connector to ",
    "suffix" : ""
  }, {
    "@id" : "http://localhost:8080/s/annotation/B506F965-C899-4714-9655-E1A20CEF6A98",
    "@type" : "http://www.w3.org/ns/oa#Annotation",
    "lastUpdateOn" : "2015-03-30T11:16:19+0100",
    "previousVersion" : "87f24da289030ec0cf317380df686149",
    "hasBody" : "http://localhost:8080/s/content/06794A2C-A1E6-4A3C-B279-A0AA70E3D203",
    "hasTarget" : "http://localhost:8080/s/resource/858DCE84-5AB0-48BD-87EF-4DAE6448B24D"
  }, {
    "@id" : "http://localhost:8080/s/annotationset/21B38805-54AD-4E77-839A-ED28A40EBC5F",
    "@type" : "http://purl.org/annotopia#AnnotationSet",
    "annotations" : "http://localhost:8080/s/annotation/B506F965-C899-4714-9655-E1A20CEF6A98",
    "lastUpdateOn" : "2015-03-30T11:16:19+0100",
    "previousVersion" : "blank",
    "version" : "1",
    "label" : "Utopia set"
  }, {
    "@id" : "http://localhost:8080/s/content/06794A2C-A1E6-4A3C-B279-A0AA70E3D203",
    "@type" : [ "http://purl.org/dc/dcmitype/Text", "http://www.w3.org/2011/content#ContentAsText" ],
    "format" : "text/plain",
    "previousVersion" : "blank",
    "chars" : "this is another example for page 5"
  }, {
    "@id" : "http://localhost:8080/s/resource/858DCE84-5AB0-48BD-87EF-4DAE6448B24D",
    "@type" : "http://www.w3.org/ns/oa#SpecificResource",
    "previousVersion" : "urn:uuid:e9d477a8-54cb-4479-aadf-054a5e778360",
    "hasSelector" : "_:b0",
    "hasSource" : "https://github.com/annotopia"
  }, {
    "@id" : "https://github.com/annotopia",
    "@type" : "http://purl.org/dc/dcmitype/Text",
    "format" : "text/html"
  } ],
  "@id" : "urn:x-arq:DefaultGraphNode",
  "@context" : {
    "format" : "http://purl.org/dc/elements/1.1/format",
    "previousVersion" : "http://purl.org/pav/previousVersion",
    "hasSelector" : {
      "@id" : "http://www.w3.org/ns/oa#hasSelector",
      "@type" : "@id"
    },
    "hasSource" : {
      "@id" : "http://www.w3.org/ns/oa#hasSource",
      "@type" : "@id"
    },
    "chars" : "http://www.w3.org/2011/content#chars",
    "suffix" : "http://www.w3.org/ns/oa#suffix",
    "prefix" : "http://www.w3.org/ns/oa#prefix",
    "exact" : "http://www.w3.org/ns/oa#exact",
    "lastUpdateOn" : "http://purl.org/pav/lastUpdateOn",
    "hasBody" : {
      "@id" : "http://www.w3.org/ns/oa#hasBody",
      "@type" : "@id"
    },
    "hasTarget" : {
      "@id" : "http://www.w3.org/ns/oa#hasTarget",
      "@type" : "@id"
    },
    "annotations" : {
      "@id" : "http://purl.org/annotopia#annotations",
      "@type" : "@id"
    },
    "version" : "http://purl.org/pav/version",
    "label" : "http://www.w3.org/2000/01/rdf-schema#label"
  }
}
```
