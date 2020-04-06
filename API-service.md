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

```
curl --location --request POST 'http://localhost:8080/api/wikidata/validate' \
--form 'item=<http://www.wikidata.org/entity/Q51602692>' \
--form 'entitySchema=E11'
```

