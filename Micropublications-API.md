## Draft API for storing and retrieving micropublications

_This is a draft of a suggested API. See also [issue #22](../issues/22)._

## Storing micropublications

A micropublication should be stored as an `oa:Annotation`, [added to an Annotation Set](API---Adding-Annotation-to-Set) with `POST /s/annotationset/${uuid}/annotations/`:

```bash
curl -i -H "Authorization: annotopia-api-key 164bb0e0-248f-11e4-8c21-0800200c9a66"   \
    -H "Content-Type: application/json"       \
    -X POST http://annotopia.cs.man.ac.uk:80/s/annotationset/187FDE5F-4CEB-41BB-8639-9EE6FC153CEC/annotations/ \
    -d@micropublications-1-annotation.jsonld
```

where `micropublications-1-annotation.jsonld` contains:

**TODO:** Align example below closer to existing [Domeo micropublication](https://gist.github.com/stain/96d4c86663ba275c447f)

```json
{
   "@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
   "@id":"urn:uuid:a3e0f90e-a520-4764-ac0e-1642649d8f60",
   "@type":"oa:Annotation",
   "hasBody":{
      "@context":{
         "mp":"http://purl.org/mp/",
         "ex":"http://www.example.com/micropublication/ex1/",
         "dct":"http://purl.org/dc/terms/",
         "rdf":"http://www.w3.org/1999/02/22-rdf-syntax-ns#",
         "rdfg":"http://www.w3.org/2004/03/trix/rdfg-1/",
         "xsd":"http://www.w3.org/2001/XMLSchema#",
         "rdfs":"http://www.w3.org/2000/01/rdf-schema#",
         "prov":"http://www.w3.org/ns/prov#",
         "obo":"http://purl.obolibrary.org/obo#",
         "foaf":"http://xmlns.com/foaf/spec/0.98#",
         "mp:asserts":{
            "@type":"@id"
         },
         "mp:argues":{
            "@type":"@id"
         },
         "mp:hasAttribution":{
            "@type":"@id"
         },
         "mp:attributionOfAgent":{
            "@type":"@id"
         },
         "mp:qualifiedBy":{
            "@type":"@id"
         },
         "mp:supportedBy":{
            "@type":"@id"
         },
         "mp:quotes":{
            "@type":"@id"
         },
         "mp:represents":{
            "@type":"@id"
         },
         "mp:atTime":{
            "@type":"xsd:dateTime"
         }
      },
      "@id":"ex:MP1",
      "@type":"mp:Micropublication",
      "mp:argues":"ex:C1",
      "mp:asserts":[
         "ex:A_C1",
         "ex:Ref5",
         {
            "@id":"ex:C1",
            "@type":"mp:Claim",
            "mp:hasAttribution":"ex:A_C1",
            "mp:qualifiedBy":[
               "obo:CHEBI_68481",
               "obo:INO_0000736"
            ],
            "mp:statement":"Rapamycin [is] an inhibitor of the mTOR pathway.",
            "mp:supportedBy":{
               "@id":"ex:Ref5",
               "@type":"mp:Reference",
               "mp:citation":"Harrison et al. Nature 2009, 460(7253):392-395.",
               "mp:hasAttribution":{
                  "@id":"ex:A_C1",
                  "@type":"mp:Attribution",
                  "mp:atTime":"2010-01-01T00:00:00Z",
                  "mp:attributionOfAgent":{
                     "@id":"ex:SpilmanP",
                     "@type":[
                        "foaf:Person",
                        "prov:Person",
                        "mp:Agent"
                     ],
                     "mbox_sha1sum":"6b4cacd4bc4de8d5d45903c29dec30eba1d696d3",
                     "name":"Patricia Spilman"
                  },
                  "rdfs:label":"A_C1: C1 authorship attribution"
               },
               "rdfs:label":"Ref5: Harrison et al. 2009"
            },
            "rdfs:label":"C1: Rapamycin inhibits mTOR"
         }
      ],
      "mp:attributionAsAuthor":{
         "@id":"ex:A_MP1",
         "@type":"mp:Attribution",
         "mp:atTime":"2013-08-01T00:00:00Z",
         "mp:attributionOfAgent":{
            "@id":"ex:ClarkT",
            "@type":[
               "foaf:Person",
               "prov:Person",
               "mp:Agent"
            ],
            "mbox_sha1sum":"d9c9efcbcb2877d085cff13ec8b748772fec0ed6",
            "name":"Tim Clark"
         },
         "rdfs:label":"A_MP1: MP1 authorship attribution"
      },
      "mp:quotes":[
         "obo:INO_0000736",
         "obo:CHEBI_9168"
      ],
      "mp:represents":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2848616/",
      "rdfs:label":"MP1: MP Example 1"
   },
   "motivatedBy":"oa:describing",
   "annotatedBy":{
      "@id":"http://orcid.org/0000-0001-9842-9718",
      "@type":"foaf:Person",
      "foaf:name":"Stian Soiland-Reyes"
   },
   "annotatedAt":"2015-05-20T01:17:00+0200",
   "serializedBy":"http://orcid.org/0000-0001-9842-9718",
   "serializedAt":"2015-05-20T01:17:00+0200",
   "hasTarget":{
      "@id":"urn:uuid:796dfe13-a539-47e2-8697-4b1596700769",
      "@type":"oa:SpecificResource",
      "hasSelector":{
         "@type":"oa:TextQuoteSelector",
         "exact":"rapamycin, an inhibitor of the mTOR pathway",
         "prefix":"long-term treatment with ",
         "suffix":" [5], or ablation of the mTOR target S6K1"
      },
      "hasSource":{
         "@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2848616/",
         "@type":"dctypes:Text",
         "format":"text/html",
         "http://purl.org/vocab/frbr/core#embodimentOf":{
            "http://prismstandard.org/namespaces/basic/2.0/doi":"10.1371/journal.pone.0009979"
         }
      }
   }
}
```
## Retrieving micropublications

Micropublications are wrapped in oa:Annotations, and so will be returned as part of the regular [annotation set API](API---Overview#annotation-sets):

```bash
curl -i -H "Authorization: annotopia-api-key 164bb0e0-248f-11e4-8c21-0800200c9a66"   \
    http://annotopia.cs.man.ac.uk:80/s/annotationset/187FDE5F-4CEB-41BB-8639-9EE6FC153CEC/
```

Additionally, micropublications for a given document are retrievable through a new API `GET /s/micropublication?tgtUrl=${doc-uri}`.

For example:

```bash
curl -i -H "Authorization: annotopia-api-key 164bb0e0-248f-11e4-8c21-0800200c9a66"   \
    http://annotopia.cs.man.ac.uk:80/s/micropublication?tgtUrl=http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2848616/
```

This returns a JSON concatenation of the matching `hasBody` objects (e.g. the micropublications), without the wrapping `oa:Annotation`.  

```json
[
   {
      "@id":"http://www.example.com/micropublication/ex1/MP1",
      "@type":"mp:Micropublication",
      "mp:argues":{
         "@id":"http://www.example.com/micropublication/ex1/C1",
         "@type":"mp:Claim",
         "mp:hasAttribution":{
            "@id":"http://www.example.com/micropublication/ex1/A_C1",
            "@type":"mp:Attribution",
            "mp:atTime":"2010-01-01T00:00:00.0",
            "mp:attributionOfAgent":{
               "@id":"http://www.example.com/micropublication/ex1/SpilmanP",
               "@type":[
                  "http://xmlns.com/foaf/spec/0.98#Person",
                  "prov:Person",
                  "mp:Agent"
               ],
               "name":"Patricia Spilman"
            },
            "label":"A_C1: C1 authorship attribution"
         },
         "mp:qualifiedBy":[
            "http://purl.obolibrary.org/obo#CHEBI_68481",
            "http://purl.obolibrary.org/obo#INO_0000736"
         ],
         "mp:statement":"Rapamycin [is] an inhibitor of the mTOR pathway.",
         "mp:supportedBy":{
            "@id":"http://www.example.com/micropublication/ex1/Ref5",
            "@type":"mp:Reference",
            "mp:citation":"Harrison et al. Nature 2009, 460(7253):392-395.",
            "mp:hasAttribution":"http://www.example.com/micropublication/ex1/A_C1",
            "label":"Ref5: Harrison et al. 2009"
         },
         "label":"C1: Rapamycin inhibits mTOR"
      },
      "mp:asserts":[
         "http://www.example.com/micropublication/ex1/A_C1",
         "http://www.example.com/micropublication/ex1/Ref5",
         "http://www.example.com/micropublication/ex1/C1"
      ],
      "mp:attributionAsAuthor":{
         "@id":"http://www.example.com/micropublication/ex1/A_MP1",
         "@type":"mp:Attribution",
         "mp:atTime":"2013-08-01T00:00:00.0",
         "mp:attributionOfAgent":{
            "@id":"http://www.example.com/micropublication/ex1/ClarkT",
            "@type":[
               "prov:Person",
               "mp:Agent",
               "http://xmlns.com/foaf/spec/0.98#Person"
            ],
            "name":"Tim Clark"
         },
         "label":"A_MP1: MP1 authorship attribution"
      },
      "mp:quotes":[
         "http://purl.obolibrary.org/obo#INO_0000736",
         "http://purl.obolibrary.org/obo#CHEBI_9168"
      ],
      "mp:represents":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2848616",
      "label":"MP1: MP Example 1",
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
         "xxx":"http://purl.org/annotopia#",
         "mp":"http://purl.org/mp/",
         "mp:asserts":{
            "@type":"@id"
         },
         "mp:argues":{
            "@type":"@id"
         },
         "mp:hasAttribution":{
            "@type":"@id"
         },
         "mp:attributionOfAgent":{
            "@type":"@id"
         },
         "mp:qualifiedBy":{
            "@type":"@id"
         },
         "mp:supportedBy":{
            "@type":"@id"
         },
         "mp:quotes":{
            "@type":"@id"
         },
         "mp:represents":{
            "@type":"@id"
         },
         "mp:atTime":{
            "@type":"xsd:dateTime"
         },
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
         "permissions":{
            "@id":"at:permissions",
            "@type":"@id"
         },
         "read":{
            "@id":"at:read",
            "@type":"@id"
         },
         "admin":{
            "@id":"at:admin",
            "@type":"@id"
         },
         "update":{
            "@id":"at:update",
            "@type":"@id"
         },
         "delete":{
            "@id":"at:delete",
            "@type":"@id"
         },
         "comment":{
            "@id":"at:comment",
            "@type":"@id"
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
         "lastUpdateOn":"pav:lastUpdateOn",
         "version":"pav:version",
         "previousVersion":"pav:previousVersion"
      }
   }
] 
```

If a reasonable JSON-LD Framing for Micropublications can't be agreed (TODO), then the server may instead store those `hasBody` object as JSON in a file/database/literal, and thus they are concatinated exactly as `POST`ed (without much of validation or merging), and thus each element of the outer `[]` has their own `@context` which is allowed by JSON-LD (it would however be be highly repetitive).

## Querying micropublications

Micropublications can also be queried through the SPARQL endpoint backing Annotopia (e.g. http://annotopia.cs.man.ac.uk:8890/sparql/) This is not normally exposed, but can be used to do structured queries across micropublication bodies, e.g.:

```sparql
PREFIX mp: <http://purl.org/mp/>

SELECT ?statement ?doc WHERE {
  ?mp a mp:Micropublication ;
      mp:represents ?doc ;
      mp:asserts [ mp:statement ?statement ] .
}
```

 