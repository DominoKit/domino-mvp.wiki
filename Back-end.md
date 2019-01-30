### Back-end

Domino-mvp applications are packaged as executable fat jars, the default back-end implementation uses [Vertx](https://vertx.io/) to implement the server side and to package the artifact as an executable jar.

the final artifact that represent the executable domino application is the fat jar in the `{app name}-backend` module target folder.

the archetypes section we have the instructions to run a domino app for development and production.

> domino apps backend is not limited to vertx, and any backend implementation like spring-boot, or a normal war can be used.