1. [Download and install `java 8`](https://medium.com/coderscorner/installing-oracle-java-8-in-ubuntu-16-10-845507b13343)
2. [Set up elasticsearch](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-elasticsearch-on-ubuntu-16-04)
3. upload [api-server](https://github.com/yeg-relief/api-server) and a compiled [screenerClient](https://github.com/yeg-relief/screenerClient). You will serve the compiled client application (`build folder`) as a static folder with `caddyserver`.
4. Set up a reverse proxy (I use [caddyserver](https://caddyserver.com/)).
    * notice the paths in the diagram
    * read a [[sample config|caddyfile]]
    * ![ycb-arch](https://github.com/yeg-relief/design/blob/master/pictures/YCB-Arch.png?raw=true)
    * good luck fellow traveller!

5. execute the [seed program](https://github.com/yeg-relief/utils/tree/master/seed) on your database. 
You should then have the database set for use. If everything worked, you should have `1 test question`, with `1 test program` and answering that test question `true` should give you `1 result`.
6. start the `api-server`. `hohup npm run start`
7. ensure `elasticsearch` is working.
8. read a [[sample config|caddyfile]]
9. make sure `caddyserver` is serving local files from the website build.
10. make sure `caddyserver` is listening to an external IP.
11. success ??