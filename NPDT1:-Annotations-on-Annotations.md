This tests a comment (from a discussion) made on an annotation. Both of them belonging to an Annotation Set.

In this case the target is serialized by Domeo as:
```
"hasTarget": [
    {
        "@id": "urn:domeoclient:uuid:1DA0F295-08C4-4D31-9067-3A8C5DBE559F",
        "@type": "oa:Annotation"
    }
]
```

### 1. Comment on an annotation
```
curl -i -X POST http://localhost:8090/s/annotationset -H "Content-Type: application/json" \
 -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","set":{"@type":"http://purl.org/annotopia#AnnotationSet","@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json","@id":"urn:domeoclient:uuid:6C8D862F-BA82-4E81-A968-4F8550E19DE3","domeo_temp_localId":"2","serializedBy":"urn:application:domeo","createdBy":{"@id":"urn:person:uuid:8a70347a4096d318014096d369480000","@type":"foaf:Person","label":"Dr. John Doe","name":"Dr. John Doe","email":"admin@commonsemantics.org","firstname":"John","lastname":"Doe","picture":"http://www.hcklab.org/images/me/paolo%20ciccarese-boston.jpg"},"createdAt":"2015-01-15T06:32:13-0500","createdWith":{"@id":"urn:domeo:software:id:Domeo-2.0alpha-030","@type":"prov:Software","label":"Domeo Annotation Toolkit","name":"Domeo Annotation Toolkit","version":"2.0alpha"},"label":"Default Set","description":"The default set is created automatically by Domeo when no other set is existing.","lineageUri":"","version":"","previousVersion":"","deleted":"false","annotations":[{"@type":"oa:Annotation","serializedBy":"urn:application:domeo","motivatedBy":"oa:highlighting","@id":"urn:domeoclient:uuid:1DA0F295-08C4-4D31-9067-3A8C5DBE559F","domeo_temp_localId":"3","annotatedBy":{"@id":"urn:person:uuid:8a70347a4096d318014096d369480000","@type":"foaf:Person","label":"Dr. John Doe","name":"Dr. John Doe","email":"admin@commonsemantics.org","firstname":"John","lastname":"Doe","picture":"http://www.hcklab.org/images/me/paolo%20ciccarese-boston.jpg"},"annotatedAt":"2015-01-15T06:32:13-0500","createdWith":{"@id":"urn:domeo:software:id:Domeo-2.0alpha-030","@type":"prov:Software","label":"Domeo Annotation Toolkit","name":"Domeo Annotation Toolkit","version":"2.0alpha"},"hasChanged":"true","lastUpdateOn":"","label":"Highlight","lineageUri":"","versionNumber":"","previousVersion":"","domeo_temp_hasChanged":"true","domeo_temp_saveAsNewVersion":"true","hasTarget":[{"@id":"urn:domeoclient:uuid:B7CF6643-DB83-4BD0-BFDE-7D3A4DC20D73","@type":"oa:SpecificResource","hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/gene/6606","@type":"dctypes:Text","format":"text/html"},"hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Chordata","prefix":"Eukaryota; Metazoa; ","suffix":"; Craniata; \nVertebrata; Euteleostomi; Mammalia; Eutheria; Euarchontoglires; \nPrimates; Haplorrhini; Catarrhini; Hominidae; Homo"}}]},{"@type":"oa:Annotation","serializedBy":"urn:application:domeo","motivatedBy":"oa:commenting","@id":"urn:domeoclient:uuid:FE53178E-27FA-4AA5-9CE5-B9ED65A7656C","domeo_temp_localId":"5","annotatedBy":{"@id":"urn:person:uuid:8a70347a4096d318014096d369480000","@type":"foaf:Person","label":"Dr. John Doe","name":"Dr. John Doe","email":"admin@commonsemantics.org","firstname":"John","lastname":"Doe","picture":"http://www.hcklab.org/images/me/paolo%20ciccarese-boston.jpg"},"annotatedAt":"2015-01-15T06:32:21-0500","createdWith":{"@id":"urn:domeo:software:id:Domeo-2.0alpha-030","@type":"prov:Software","label":"Domeo Annotation Toolkit","name":"Domeo Annotation Toolkit","version":"2.0alpha"},"hasChanged":"true","lastUpdateOn":"","label":"Comment","lineageUri":"","versionNumber":"","previousVersion":"","domeo_temp_hasChanged":"true","domeo_temp_saveAsNewVersion":"true","hasBody":[{"@type":["cnt:ContentAsText","dctypes:Text"],"format":"text/plain","chars":"Hello dude"}],"hasTarget":[{"@id":"urn:domeoclient:uuid:1DA0F295-08C4-4D31-9067-3A8C5DBE559F","@type":"oa:Annotation"}]}]}}'
```

```


{
  "apiKey": "164bb0e0-248f-11e4-8c21-0800200c9a66",
  "outCmd": "frame",
  "set": {
    "@type": "http:\/\/purl.org\/annotopia#AnnotationSet",
    "@context": "https:\/\/raw.githubusercontent.com\/Annotopia\/AtSmartStorage\/master\/web-app\/data\/AnnotopiaContext.json",
    "@id": "urn:domeoclient:uuid:6C8D862F-BA82-4E81-A968-4F8550E19DE3",
    "domeo_temp_localId": "2",
    "serializedBy": "urn:application:domeo",
    "createdBy": {
      "@id": "urn:person:uuid:8a70347a4096d318014096d369480000",
      "@type": "foaf:Person",
      "label": "Dr. John Doe",
      "name": "Dr. John Doe",
      "email": "admin@commonsemantics.org",
      "firstname": "John",
      "lastname": "Doe",
      "picture": "http:\/\/www.hcklab.org\/images\/me\/paolo%20ciccarese-boston.jpg"
    },
    "createdAt": "2015-01-15T06:32:13-0500",
    "createdWith": {
      "@id": "urn:domeo:software:id:Domeo-2.0alpha-030",
      "@type": "prov:Software",
      "label": "Domeo Annotation Toolkit",
      "name": "Domeo Annotation Toolkit",
      "version": "2.0alpha"
    },
    "label": "Default Set",
    "description": "The default set is created automatically by Domeo when no other set is existing.",
    "lineageUri": "",
    "version": "",
    "previousVersion": "",
    "deleted": "false",
    "annotations": [
      {
        "@type": "oa:Annotation",
        "serializedBy": "urn:application:domeo",
        "motivatedBy": "oa:highlighting",
        "@id": "urn:domeoclient:uuid:1DA0F295-08C4-4D31-9067-3A8C5DBE559F",
        "domeo_temp_localId": "3",
        "annotatedBy": {
          "@id": "urn:person:uuid:8a70347a4096d318014096d369480000",
          "@type": "foaf:Person",
          "label": "Dr. John Doe",
          "name": "Dr. John Doe",
          "email": "admin@commonsemantics.org",
          "firstname": "John",
          "lastname": "Doe",
          "picture": "http:\/\/www.hcklab.org\/images\/me\/paolo%20ciccarese-boston.jpg"
        },
        "annotatedAt": "2015-01-15T06:32:13-0500",
        "createdWith": {
          "@id": "urn:domeo:software:id:Domeo-2.0alpha-030",
          "@type": "prov:Software",
          "label": "Domeo Annotation Toolkit",
          "name": "Domeo Annotation Toolkit",
          "version": "2.0alpha"
        },
        "hasChanged": "true",
        "lastUpdateOn": "",
        "label": "Highlight",
        "lineageUri": "",
        "versionNumber": "",
        "previousVersion": "",
        "domeo_temp_hasChanged": "true",
        "domeo_temp_saveAsNewVersion": "true",
        "hasTarget": [
          {
            "@id": "urn:domeoclient:uuid:B7CF6643-DB83-4BD0-BFDE-7D3A4DC20D73",
            "@type": "oa:SpecificResource",
            "hasSource": {
              "@id": "http:\/\/www.ncbi.nlm.nih.gov\/gene\/6606",
              "@type": "dctypes:Text",
              "format": "text\/html"
            },
            "hasSelector": {
              "@type": "oa:TextQuoteSelector",
              "exact": "Chordata",
              "prefix": "Eukaryota; Metazoa; ",
              "suffix": "; Craniata; \nVertebrata; Euteleostomi; Mammalia; Eutheria; Euarchontoglires; \nPrimates; Haplorrhini; Catarrhini; Hominidae; Homo"
            }
          }
        ]
      },
      {
        "@type": "oa:Annotation",
        "serializedBy": "urn:application:domeo",
        "motivatedBy": "oa:commenting",
        "@id": "urn:domeoclient:uuid:FE53178E-27FA-4AA5-9CE5-B9ED65A7656C",
        "domeo_temp_localId": "5",
        "annotatedBy": {
          "@id": "urn:person:uuid:8a70347a4096d318014096d369480000",
          "@type": "foaf:Person",
          "label": "Dr. John Doe",
          "name": "Dr. John Doe",
          "email": "admin@commonsemantics.org",
          "firstname": "John",
          "lastname": "Doe",
          "picture": "http:\/\/www.hcklab.org\/images\/me\/paolo%20ciccarese-boston.jpg"
        },
        "annotatedAt": "2015-01-15T06:32:21-0500",
        "createdWith": {
          "@id": "urn:domeo:software:id:Domeo-2.0alpha-030",
          "@type": "prov:Software",
          "label": "Domeo Annotation Toolkit",
          "name": "Domeo Annotation Toolkit",
          "version": "2.0alpha"
        },
        "hasChanged": "true",
        "lastUpdateOn": "",
        "label": "Comment",
        "lineageUri": "",
        "versionNumber": "",
        "previousVersion": "",
        "domeo_temp_hasChanged": "true",
        "domeo_temp_saveAsNewVersion": "true",
        "hasBody": [
          {
            "@type": [
              "cnt:ContentAsText",
              "dctypes:Text"
            ],
            "format": "text\/plain",
            "chars": "Hello dude"
          }
        ],
        "hasTarget": [
          {
            "@id": "urn:domeoclient:uuid:1DA0F295-08C4-4D31-9067-3A8C5DBE559F",
            "@type": "oa:Annotation"
          }
        ]
      }
    ]
  }
}
```