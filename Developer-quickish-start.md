1. [Download and install `java 8](https://medium.com/coderscorner/installing-oracle-java-8-in-ubuntu-16-10-845507b13343)
2. [Set up elasticsearch](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-elasticsearch-o)
3. upload [api-server](https://github.com/yeg-relief/api-server) and a compiled [screenerClient](https://github.com/yeg-relief/screenerClient). Put the client in a folder. Call it "build" or something. Start the `api-server` with `nohup` or someother process management, eg `nodemon`.
4. Set up a reverse proxy as described below (I use [caddyserver](https://caddyserver.com/)).
5. execute the [seed program](https://github.com/yeg-relief/utils/tree/master/seed) on your database. 
You should then have the database set for use. If everything worked, you should have `1 test question`, with `1 test program` and answering that test question `true` should give you `1 result`.