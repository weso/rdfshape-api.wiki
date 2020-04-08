# Example calls

## Validate with GET 
```
curl http://localhost:8080/api/schema/validate -G --data-urlencode 'data=<x> <p> 1 .' --data-urlencode 'schema=<S> { <p> . }' --data-urlencode 'shapeMap=<x>@<S>' --data-urlencode 'triggerMode=shapeMap' --data-urlencode 'engine=ShExC'
```

## Validate with POST and files

```
curl -X POST -F 'data=@data.ttl' -F 'schema=@data.shex' -F 'shapeMap=@data.shapeMap' -F 'triggerMode=ShapeMap' -F 'engine=ShEx' http://localhost:8080/api/schema/validate
```

## Wikidata examples

The following example attempts to validate a wikidata entity with an entity schema. The parameter `-F` (`--form`) was not used because the `<` symbol has a special symbol for curl, so we had to use `--form-string`.

The following example invokes the validation API to check if item `Q42` (Douglas Adams) validates as `E42` (Author).

```
curl -i -X POST -H "Content-type:multipart/form-data" 'http://localhost:8080/api/wikidata/validate' \
                                      --form-string 'item=<http://www.wikidata.org/entity/Q42>' \
                                      --form-string 'entitySchema=E42'
```

