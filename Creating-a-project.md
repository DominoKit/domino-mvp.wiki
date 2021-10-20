### Domino Application:

The easiest way to create a domino-mvp application is to use the [domino-cli](https://github.com/DominoKit/domino-cli) tool.

Visit the CLI tool [releases page](https://github.com/DominoKit/domino-cli/releases) and download the package for your operating system and environment and then execute the following command

`dominokit gen app -t mvp -n [the artifactId] -g [the groupId]`

now this will generate a maven domino-mvp application that you can load into your IDE

the application will have 2 main sub-modules and 1 optional api module:

**{appname}-frondend** : this is the client-side of the application

**{appname}-backend** : this is the server-side of the application is what generates the final artifact of the application.

**{appname}-api : this is where you can write your rest endpoints for example and host your domain business logic.

-------------------------------------------

### Domino Module:

#### For creating a domino-mvp module inside a domino-mvp application, you will also use the CLI

in the project root folder execute the following command to create a domino-mvp :

- **For a domino-mvp module with the 4 sub-moudles** :

    `dominokit gen module -n [the module artifactId] -sp [the moudle sub-package]`

    Using this option you will create a module that also has 4 sub-modules, this is a good option if you are familiar with multi module project and likes the separation of concerns, and would love to test your logic and UI separately.

    **{module-name}-forntend**: Holds the front-end logic

    **{module-name}-frontend-ui**: Holds UI logic

    **{module-name}-shared**: Holds shared classes, other modules can safely depend on this module.

    **{module-name}-backend**: Holds the backend logic.

    none of the options is required, and you can build a module out of any subset of these 4 modules or more.

- For a domino-mvp module with the as a single maven module :

    `dominokit gen module -s -n [the module artifactId] -sp [the module sub-package]`

    with this option you will have frontend,UI, shared all in one module, there will not be a backend module.
    this option is good for simple modules.

----------------------------

# How to run

- #### run `mvn clean install` to build

- #### Run for development :

  - ##### For super dev mode 
  
    - In one terminal run `mvn gwt:codeserver -pl *-frontend -am`
    
    - In another terminal `cd {appname}-backend`
    - execute `mvn exec:java`
    - the server port will be printed in the logs access the application on `http://localhost:[port]`

  - ##### For gwt compiled mode 
  
    - `cd {appname}-backend`
    - execute `mvn exec:java -Dmode=compiled`
    - the server port will be printed in the logs access the application on `http://localhost:[port]`

  - ##### For production mode 
  
    - `cd {appname}-backend`
    - execute `java -jar target/{appname}-backend-1.0-SNAPSHOT-fat.jar`
    - the server port will be printed in the logs access the application on `http://localhost:[port]`




