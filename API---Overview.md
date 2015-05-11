# API

Annotopia provides a [JSON-LD](http://json-ld.org/) API for creating and modifying annotations and annotation sets.

## Authorization
Every request to the Annotopia API must be authorized. Authorization is done using the `Authorization` header, using either an Annotopia API key, or an OAuth access token.

### API key
```
Authorization: annotopia-api-key 164bb0e0-248f-11e4-8c21-0800200c9a66
```
### OAuth token
```
Authorization: Bearer 0f4e88c6-39df-4c20-8c26-0fa51e26d841
```
Details on how to get an OAuth token can be found here: https://github.com/commonsemantics/CsOauth/wiki#testing

## Annotations

#### Create Annotation
    POST /s/annotation
#### Update Annotation
    PUT /s/annotation/{id}
#### Retrieve Annotation
    GET /s/annotation/{id}
### Delete Annotation
    DELETE /s/annotation/{id}

## Annotation Sets

Annotation sets are collections of annotations.

#### Create Annotation Set
    POST /s/annotationset
https://github.com/Annotopia/Annotopia/wiki/API---Creating-Set
#### Update Annotation Set
    PUT /s/annotationset/{id}
https://github.com/Annotopia/Annotopia/wiki/API---Updating-Set
#### Retrieve Annotation Set
    GET /s/annotationset/{id}
#### Add Annotation To Set
    POST /s/annotationset/{id}/annotations
https://github.com/Annotopia/Annotopia/wiki/API---Adding-Annotation-to-Set