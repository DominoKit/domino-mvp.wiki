### Domino Application:

> the snapshot repository should be added to the maven setting.xml file:

```
<repository>
	<id>sonatype-snapshots-repo</id>
	<url>https://oss.sonatype.org/content/repositories/snapshots</url>
	<snapshots>
		<enabled>true</enabled>
		<updatePolicy>always</updatePolicy>
		<checksumPolicy>fail</checksumPolicy>
	</snapshots>
</repository>
<repository>
	<id>vertispan-snapshots</id>
	<name>Vertispan Snapshots</name>
	<url>https://repo.vertispan.com/gwt-snapshot/</url>
	<snapshots>
		<enabled>true</enabled>
		<updatePolicy>always</updatePolicy>
		<checksumPolicy>fail</checksumPolicy>
	</snapshots>
</repository>
```

Use the following command to use domino-mvp archetype to create a new domino-mvp application

```shell
mvn archetype:generate \
-DarchetypeGroupId=org.dominokit.domino.archetypes \
-DarchetypeArtifactId=domino-gwt-app-archetype \
-DarchetypeVersion=1.0-rc.3-SNAPSHOT
```
the application will have 2 sub-modules :

 {appname}-frondend : this is the client side of the application

{appname}-backend : this is the server side of the application is what generate the final artifact of the application.

### Domino Module:

#### For creating a domino-mvp module inside a domino-mvp application, you have 2 options:

## * Option 1
#### Creating a multi-module domino-mvp module
Using this option you will create a module that also has 4 sub-modules, this is a good option if you are familiar with multi module project and likes the separation of concerns, and would love to test your logic and UI separately.

{module-name}-forntend : Holds the front-end logic

{module-name}-frontend-ui : Holds UI logic

{module-name}-shared : Holds shared classes,other modules can safely depends on this module.

{module-name}-backend : Holds the backend logic.

none of the options is required, and you can build a module out of any subset of these 4 modules or more.

Us the following command to create the module:

```shell
mvn archetype:generate \
    -DarchetypeGroupId=org.dominokit.domino.archetypes \
    -DarchetypeArtifactId=domino-gwt-module-archetype \
    -DarchetypeVersion=1.0-rc.3-SNAPSHOT \
    -DarchetypeParentGroupId={domino-mvp app group id} \
    -DarchetypeParentArtifactId={domino-mvp app artifact id} \
    -DarchetypeParentVersion=1.0-SNAPSHOT
```
You will be asked to enter the `module` name pick a single word name starts with a capital letter, and for `subpackage` a single package name all small letter.

## * Option 2
#### Creating a single-module domino-mvp module

with this option you will have frontend,ui,shared all in one module, there will not be a backend module.
this option is good for simple modules.

use the following command to create the module

```shell
mvn archetype:generate \
    -DarchetypeGroupId=org.dominokit.domino.archetypes \
    -DarchetypeArtifactId=domino-gwt-single-module-archetype \
    -DarchetypeVersion=1.0-rc.3-SNAPSHOT \
    -DarchetypeParentGroupId={domino-mvp app group id} \
    -DarchetypeParentArtifactId={domino-mvp app artifact id} \
    -DarchetypeParentVersion=1.0-SNAPSHOT
```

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




