# API
Documentation of the API
## Global errors:
- DatabaseConnectionError: 500 

## RESTfull Endpoints: 
- #### @app.route('/', methods=['GET'])
  maybe display some kind of usage text for how to use the api

- #### @app.route('/api/projects', methods=['GET'])
  **description:** gets all projects manifests in a json file
  **gets:** only GET request \
  **returns:** all Projects in the Database \
  **statuscode:** 200 \
  **onError:** 500 \
  **TODO:** add pagination later! 

- #### @app.route('/api/projects/<uuid:project_id>', methods=['GET'])
  **description:** returns a manifest with project_id \
  **gets:** project_id \
  **returns:** projectmanifest \
  **Content-Type:** Application/JSON \
  **format:** [json](/url) \
  **statuscode**: 200 \
  **onError:** 404 


- #### @app.route('/api/projects/<uuid:project_id>', methods=['PUT'])
  **description:** updates a project by project_id \
  **gets:** project_id and a jsonmanifest \
  **returns:** - \
  **Content-Type:** Application/JSON \
  **format:** [json](/url) \
  **statuscode**: 200 \
  **onError:** 404 

- #### @app.route('/api/projects/add', methods=['PUT'])
  **description:** adds a project  \
  **gets:** jsonmanifest \
  **returns:** - \
  **Content-Type:** Application/JSON \
  **format:** [json](/url) \
  **statuscode**: 200 \
  **onError:** 404 
    
- #### @app.route('/api/projects/<uuid:project_id>', methods=['DELETE'])
  **description:** deletes a project specified by project_id \
  **gets:** a valid project id
  **returns:** . \
  **statuscode** 200 \
  **onError:** 401

- #### @app.route('/api/projects/search', methods=['POST'])
  **methods:** POST \
  **Content-Type:** Application/JSON \
  **Input:** JSON/DSL [DSL description](https://somelink) \
  **Output:** JSON/DSL \
  **description:** gets the search query from frontend returns the elastic search result from the project index 
  - ##### examples: 
```
query = {
  "query": {
    "bool": {
      "should": [
        {
          "wildcard": {
            "text": "c*l"
          }
        },
        {
          "wildcard": {
            "tags": {
              "value": "P*",
              "boost": "0.1"
            }
          }
        }
      ],
      "minimum_should_match": "1"
    }
  }
}
```
***
> 