All the following tests work if the testing is switched on and they used the testing API key and authorization token.


#### 0. GET annotations 

    curl -i -X GET http://localhost:8090/s/annotation \
         -H "Content-Type: application/json" \
         -H 'Authorization: Bearer caeb2990-248f-11e4-8c21-0800200c9a66' \
         -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66"}'

####  1. POST long comment on fragment


