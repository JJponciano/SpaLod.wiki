# ResController

This controller provides functionality to manage and manipulate RDF data with support for GeoJSON and ontology enrichment.

## Endpoints

### READ
Read data stored in the triplestore or on other remote triplestores.

**URL:** `/api/sparql-select`

**Method:** `POST`

**Content-Type:** `application/json`

**Payload:**

```json
{
  "query": "<operation>",
  "triplestore": "http://query.wikidata.org/sparql"
  }
}
```

Example:
```bash
 curl -X POST http://localhost:8081/api/sparql-select -H 'Content-type:application/json' -d '{"query":"SELECT ?s ?p ?o WHERE{ ?s ?p ?o}" , "triplestore": ""}'
curl -X POST http://localhost:8081/api/sparql-select -H 'Content-type:application/json' -d '{"query": "SELECT ?item ?itemLabel WHERE { ?item wdt:P31 wd:Q146. SERVICE wikibase:label { bd:serviceParam wikibase:language \"[AUTO_LANGUAGE],en\". } }", "triplestore": "http://query.wikidata.org/sparql"}'
```

### Update

Updates the local file with the given triple operation (add, modify, or remove).

**URL:** `/api/update`

**Method:** `POST`

**Content-Type:** `application/json`

**Payload:**

```json
{
  "operation": "<operation>",
  "tripleData": {
    "subject": "<subject>",
    "predicate": "<predicate>",
    "object": "<object>"
  }
}
```
Example:

```sh
curl -X POST -H "Content-Type: application/json" -d '{"operation": "add", "tripleData": {"subject": "http://example.com/subject1", "predicate": "http://example.com/predicate1", "object": "http://example.com/object1"}}' http://localhost:8081/api/update 
```
## Uplift
Uplifts a GeoJSON file to RDF format and updates the ontology.

**URL:**  /api/uplift

**Method:**  POST

**Content-Type:**  multipart/form-data

**Form Data:**

**file:** The GeoJSON file to be uplifted.

### Example:

```sh
curl -X POST -F "file=@/path/to/your/geojson-file.geojson" http://localhost:8081/api/uplift
```

## Downlift
Downlifts an RDF resource to GeoJSON format.

**URL:** /api/downlift

**Method:** POST

**Content-Type:** application/json

```json
{
  "name": "<URI>"
}
```
### Example:

```sh
curl -X POST -H "Content-Type: application/json" -d '{"name": "http://example.com/your-uri"}' http://localhost:8081/api/downlift
```

## Enrich
Enriches the current ontology with another ontology if all classes and properties are known.

**URL:**  /api/enrich

**Method:**  POST

**Content-Type:** multipart/form-data



**file:** The ontology file to enrich the current ontology with.
Example:

```sh
curl -X POST -F "file=@/path/to/your/ontology-file.ttl" http://localhost:8081/api/enrich
```
## License

This project is licensed under the MIT License.

Please make sure to adjust the examples according to your specific use case, and add more information about the web app, prerequisites, and installation if needed.


