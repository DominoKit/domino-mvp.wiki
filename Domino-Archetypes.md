### Domino Application:
Use the following command to use domino-mvp archetype to create a new domino-mvp application

```shell
mvn archetype:generate \
-DarchetypeGroupId=org.dominokit.domino.archetypes \
-DarchetypeArtifactId=domino-gwt-app-archetype \
-DarchetypeVersion=1.0-rc.3-SNAPSHOT
```

### Domino Module:

#### For creating a domino-mvp module inside a domino-mvp application, you have 2 options:

* Option 1
#### Creating a multi-module domino-mvp module
Using this option you will create a module that also has 4 sub-modules

{module-name}-forntend : Holds the front-end logic
{module-name}-frontend-ui : Holds UI logic
{module-name}-shared : Holds shared classes,other modules can safely depends on this module.
{module-name}-backend : Holds the backend logic.

none of the options is required, and you can build a module out of any subset of these 4 modules or more.

Use the following archetype
 Gruop Id : `com.progressoft.brix.domino.archetypes`  

 Artifact Id  : `domino-gwt-module-archetype`  

 Version      : `1.0-rc.1`

### Domino module with GMD:

 Gruop Id : `com.progressoft.brix.domino.archetypes`  

 Artifact Id  : `domino-material-module-archetype`  

 Version      : `1.0-rc.1`