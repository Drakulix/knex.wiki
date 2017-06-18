# User API

## User JSON template 
    {
     "first name" : "",
     "last name"  : "",
     "email"      : "",
     "password"   : "",
     "bio"        : "",
     "role"       : ""
     
    }

There are two values ​​for role: 
* "admin"
* "user"
## @app.route('/api/users', methods=['POST'])

description: Creates a new user

requirements: needs 'admin'-role

gets: user JSON-file

returns: the created user as JSON

Content-Type: Application/JSON

statuscode: 200

onError: 500



## @app.route('/api/users/', methods=['PUT'])
description: Updates an User

requirements: needs 'admin'-role

gets: User JSON-file

returns: the updated user as JSON

Content-Type: Application/JSON

statuscode: 200

onError: 404



## @app.route('/api/users/email', methods=['GET'])
description: Return an user as JSON with given email-address

requirements: login required

gets: email-address

returns: User as JSON

Content-Type: Application/JSON

statuscode: 200

onError: 404


## @app.route('/api/users/login', methods=['POST'])

description: Login user

Content-Type: application/x-www-form-urlencoded

Fields:

    Key: email    
    Key: password

statuscode: 200

onError: 500


## @app.route('/api/users/logout')

statuscode: 200
