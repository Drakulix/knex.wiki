# API
Documentation of the API
## Global errors:
- DatabaseConnectionError: 500 

## RESTfull Endpoints: 
- #### @app.route('/', methods=['GET'])
  maybe display some kind of usage text for how to use the api

- #### @app.route('/api/projects', methods=['GET'])
  **description:** gets all projects manifests in a json file \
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
  **onError:** 400 (including list of validation errors), 404, 409 

- #### @app.route('/api/projects', methods=['POST'])
  **description:** adds a project  \
  **gets:** jsonmanifest or .json file(s) \
  **returns:** list of files or manifests (un-)successfully stored/indexed \
  **Content-Type:** Application/JSON \
  **format:** [json](/url) \
  **statuscode**: 200 \
  **onError:** 400 and return list of validation errors if those exist
    
- #### @app.route('/api/projects/<uuid:project_id>', methods=['DELETE'])
  **description:** deletes a project specified by project_id \
  **gets:** a valid project id \
  **returns:** . \
  **statuscode** 200 \
  **onError:** 401

- #### @app.route('/api/projects/<uuid:project_id>/comment', methods=['POST'])
  **description:** Adds new comment to project by project_id \
  **gets:** a valid project id, comment message \
  **returns:** . \
  **Content-Type:** text/plain \
  **format:** String \
  **statuscode** 200 \
  **onError:** 400, 404

- #### @app.route('/api/projects/<uuid:project_id>/comment', methods=['DELETE'])
  **description:** deletes all comments of one project by project_id \
  **gets:** a valid project id \
  **returns:** . \
  **statuscode** 200 \
  **onError:** 400, 404

- #### @app.route('/api/projects/<uuid:project_id>/comment/<uuid:comment_id>', methods=['PUT'])
  **description:** updates edited comment by project_id and comment_id \
  **gets:** a valid project id, a valid comment_id, comment message \
  **returns:** . \
  **Content-Type:** text/plain \
  **format:** String \
  **statuscode** 200 \
  **onError:** 400, 404

- #### @app.route('/api/projects/<uuid:project_id>/comment/<uuid:comment_id>', methods=['DELETE'])
  **description:** deletes a comment specified by project_id and comment_id \
  **gets:** a valid project id, a valid comment id \
  **returns:** . \
  **statuscode** 200 \
  **onError:** 400, 404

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
          "query_string": {
            "query": "great project",
            "fields": [
              "description","title","tags"
            ]
          }
        }
      ]
    }
  }
}
```
***
> 

- #### @app.route('/api/projects/search/tag/?q=query&order=field&sort=asc|desc&offset=int&count=int', methods=['GET'])
  **methods:** GET \
  **Input:** String \
  **Output:** JSON/Array \
  **description:** gets the offset and number of results in order to realize pagination and a tag string and returns a JSON array with projects containing the same or similar tags. If "order" and "sort" are set, the results will be in order instead of in order of relevance. The order variable can be any property of the projects, for example title.

- #### @app.route('/api/projects/search/simple/?q=query&order=field&sort=asc|desc&offset=int&count=int', methods=['GET'])
  **methods:** GET \
  **Input:** String \
  **Output:** JSON/Array \
  **description:** gets a search string returns a JSON array with projects containing relating results. If "order" and "sort" are set, the results will be in order instead of in order of relevance. The order variable can be any property of the projects, for example title. Uses elasticsearch "multi_match".

- #### @app.route('/api/projects/search/advanced/?q=query&order=field&sort=asc|desc&offset=int&count=int', methods=['GET'])
  **methods:** GET \
  **Input:** String \
  **Output:** JSON/Array \
  **description:** gets a search string returns a JSON array with projects containing relating results. If "order" and "sort" are set, the results will be in order instead of in order of relevance. The order variable can be any property of the projects, for example title. Uses elastic search "query_string".


- #### @app.route('/api/projects/search/suggest?q=query', methods=['GET'])
  **methods:** GET \
  **Input:** String \
  **Output:** JSON/Array \
  **description:** gets a search string returns a JSON array with suggestions for the search, results are limited to 10. Uses elasticsearch "phraseSuggestion".