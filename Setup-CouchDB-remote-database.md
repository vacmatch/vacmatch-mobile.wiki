## Setup CouchDB remote database
The first thing you'll need to work in this project is a CouchDB database.

### Using a Docker image (the easy way)
Install Docker and download this image:
https://hub.docker.com/_/couchdb/

Run

`docker run -v {local path where database data will be persisted}:/usr/local/var/lib/couchdb  -p 5983:5984 -d couchdb`

Configure "admin" user with "admin" password

`curl -X PUT http://localhost:5983/_config/admins/admin -d '"admin"'`

Enable CORS in the database

`HOST=http://admin:admin@localhost:5983``

`curl -X PUT $HOST/_config/httpd/enable_cors -d '"true"'`

`curl -X PUT $HOST/_config/cors/origins -d '"*"'`

`curl -X PUT $HOST/_config/cors/credentials -d '"true"'`

`curl -X PUT $HOST/_config/cors/methods -d '"GET, PUT, POST, HEAD, DELETE"'`

`curl -X PUT $HOST/_config/cors/headers -d '"accept, authorization, content-type, origin, referer, x-csrf-token"'`

And that's all, now you have a CouchDB database up and running inside a Docker image in 5983 port.

You can modify connection configuration from the app (host, port, user, password...) in `/src/app/api/config.json`
