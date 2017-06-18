There is a lot of things to learn about domino please follow the below step by step tutorial that explains and show the simplicity of domino and how to use it.

* [Task 1 : Create your first domino application](#Task1)
* [Task 2: Run the application](#Task2)
* [Task 3: Creating a new domino module](#Task3)
* [Task 4: Implementing UI layout](#Task4) 
* [Task 5: Introducing new extension points](#Task5)

#### **Task 1 : Create your first domino application** <a name="Task1"></a>
For this tutorial we are going to implement a very simple domino application that will allow looking up emails from a server, as shown below image,

![enter image description here](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/050_contact_ui.gif)

*We will be using [Intellij](https://www.jetbrains.com/idea/) IDE and make sure your JDK is 1.8 or higher*
			
Let's start by creating a new project.

- Open intellij and press on **Create New Project**.

 ![image1](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/012.png)

- We are going to create a new Maven project using the domino application archetype, a window will pop up make sure to follow the below values as shown below image,

  - Step 1: maven.
  - Step 2: make sure of the project JDK to be 1.8.
  - Step 3: check the create from archetype checkbox.
  - Step 4: click on add archetype.

 ![image2](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/013.png)

- After clicking on add archetype button, another window will pop up fill it with the below values,

  - GroupId: `com.progressoft.brix.domino.archetypes`
  - ArtifactId: `domino-gwt-app-archetype`
  - Version: `1.0-rc.1`

![image3](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/014.png)

*After filling up the popped window click on the **OK** button.*
- Choose the created archetype and click **Next**.

![image5](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/015.png)

- Fill the dialog as shown below image and click **Next**.			

![image6](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/016.png)

- Continue by clicking **Next**.		

- Fill the dialog as shown below image and click **Finish**.	

![image8](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/018.png)

- Now the project is starting up, click on **enable auto import** at the bottom right corner of the screen *if appeared* as shown below image, and wait until Maven tasks are completed.

![image9](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/019.png)

When Maven completes the tasks a new project will be created, we now have a domino application ready to run and can add new modules to it, but before adding any new module let's have a look at the project structure as shown below image,

![image10](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/004_domino_app_structure.png)

If you noticed that your project is a multi module maven project that contains two modules a back-end module and a front-end module both modules are described below,

##### Back-end module	
The final output from any domino application will be provided from the back-end module, which means when you build a domino application you will only be interested in the output found under the **`target`** folder of the back-end module, the back-end module contains all what we need to build our application and produce deploy-able artifacts, like static resources, configuration files, assemblies and dependencies, **but not the source code**  we are not supposed to create classes or packages in the back-end module, because we are building a modular application and our code should be within the domino modules,these modules are added to the back-end module as dependencies. 

##### Front-end module
Same concept as the back-end module we don't add any source code directly to this module, front-end module contains a single class that acts as a main class for the client side code, this class is a normal GWT entry point with predefined logic that runs the client side application, we add the GWT client side modules to the front-end module as dependencies and when building the application front-end module will be compiled into JavaScript the output will be automatically placed into the **`webroot`** folder of the back-end module.

> For GWT we use `Thomas Broyer` [maven plugin](https://github.com/tbroyer/gwt-maven-plugin)  which automatically detect GWT module within any maven dependency and adds the required tags in the `.gwt.xml` files.

> The idea of separating client side Front-end code and the server side Back-end code, was actually inspired from `Thomas Broyer` [GWT archetype](https://github.com/tbroyer/gwt-maven-archetypes).

#### **Task 2 : Run the application** <a name="Task2"></a>
Before running the application we need to build it, open a terminal in Intellij and execute `mvn clean install` goal, this goal will trigger the GWT compiler,  after building the application successfully you will notice a new folder created inside `webroot` found in the back-end module, this new folder is the result of GWT compilation, also you will notice new jars, as domino produces jars not wars, in the target folder of the back-end module, focus on the fat jar as it represents the final output.

*The file `how-to.txt` lists the full instructions of how to run a domino application but we will go through them quickly below.*

- From Intellij menu select Run -> Edit configuration.

![image11](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/020.png)

- A window will pop up click on the green add button and select `Application` from the list.

![image12](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/021.png)

- Another window will pop up fill it as below,

    - Fill a name for the configuration.
    - Fill the Main class with : `com.progressoft.brix.domino.api.server.DominoLauncher`
    - Fill the program arguments with : `run com.progressoft.brix.domino.api.server.StartupVerticle -conf target/classes/config.json`
    - Select the Working directory as `domino-demo-backend` module folder.
    - Select the Use class path of module as `domino-demo-backend`
    - Make sure the JRE is 1.8.
    - Click **Apply and OK **.

![image13](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/022.png)

We are all set and ready to run the application, click the green run button on the top left of the tools bar.
![image14](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/023.png)
When the application is ready you should see the below message on the run console
**`INFO: Succeeded in deploying verticle`**
this means that the application is now up and running,  open any browser and visit **`http://localhost:8080`**
The browser page will be a blank page which is normal since we had only created an empty application we didn't add any module yet, hit **`F12`**  and look at the console the below logs will appear :

> Sun May 21 01:23:58 GMT+300 2017 com.progressoft.brix.domino.gwt.client.Core
INFO: Initialize domino module...
Sun May 21 01:23:58 GMT+300 2017 domino.tutorial.AppClientModule
INFO: Application frontend have been initialized.

### **Task 3 : Creating a new domino module** <a name="Task3"></a>
*As mentioned before we don't add any code to the back-end or front-end modules, in order for us to add a simple layout to the home page we need to add a new domino module.*

Below steps will help you to add a new domino module with a simple layout,	

- Right click on the **`domino-demo`** that is the main project the root level of the application, and select **New -> Module**.

![image15](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/024.png)

![image16](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/025.png)

- We are adding a new archetype as explained above, click on add a archetype.
*Note: make sure you have picked maven module and the create from archetype checkbox is checked as described above task.*
- A window will pop up fill it with the following values: 

  - GroupId: com.progressoft.brix.domino.archetypes
  - ArtifactId: domino-material-module-archetype
  - Version: 1.0-rc.1

- Choose the created archetype and click **Next**.
- In the Artifact Id set the value to `layout` and click **Next**.

![image17](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/026.png)

- Click on the green add button ![enter image description here](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/007_add_button.png) and add the below values : 

    - Name : module, Value : Layout **notice the uppercase L**.
    - Name : subpackage, Value : layout  **notice the lowercase l**.
  
![image18](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/027.png)
![image19](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/028.png)

- Keep on clicking **Next** until you finish the wizard.
- Wait until the maven task is completed then the new module should be created.
- Take a look at the project structure after the creation of the new module as shown below image:

![image20](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/029.png)

The layout module is actually a multi module maven project, below describes the structure of the module :

-  **layout-backend** : this is where the server code goes, open the module you will notice that there is some classes already created for example the `package-info` class this class defines the server module used by **APT** -Annotation Processing Tool- to generate a server module configuration, you will also find the `handlers` package that contains a handler class, this class is for when sending a request from the client to the server you will receive the request in such handler.

layout-backend module is not needed for this sample, can be deleted easily as listed below,

    - Right click on the `layout-backend` module and select **Remove module**
    - Right click on the `layout-backend` module and select **Delete**. 
    - Open the `layout` module `pom.xml` file and remove the `layout-backend` module from the modules list.

		
		<modules>
		     <module>layout-frontend</module>
		     <module>layout-frontend-ui</module>
		     <module>layout-shared</module>
		     <module>layout-backend</module> <!-- remove this line -->
		</modules> 
		 
- **layout-frontend** : this is where all the client side flow goes in, in this module we use APT to generate a client module configuration, the interaction with other modules, contributions to extension points, sending requests, all client side logic starts from here. Never add any UI rendering code, we don't force you but in this module you should never have buttons, text fields, check boxes etc ... 
*We encourage that your flow should be independent from any UI presentation.*

Open the module you will notice few already created classes, in some cases this might be all what we need but in our current demonstration this is more than what we need, lets clean it up a bit, follow the points below,

    - Open the `layout-frontend` module and navigate through the source until you find the **requests** package as shown below image,
	
	![image21](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/030.png)
	
    - We have deleted the backend module we don't need to make any requests to the server, right click on the request package and delete it.
    - Deleting the request package will produce compilation error, navigate to the test source folder and locate the file `LayoutClientModuleTest`, from this test class delete the second test case as shown below image as we don't need it anymore,
	
	![image22](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/031.png)
	
    - Also remove the import com.progressoft.domino.sample.layout.client.requests.LayoutServerRequest;

    - Open the layout-frontend `pom.xml` file and remove the dependency on the layout-backend with the test scope.
```
<!-- remove this -->
 <dependency>
            <groupId>domino.tutorial</groupId>
            <artifactId>layout-backend</artifactId>
            <version>1.0-SNAPSHOT</version>
            <scope>test</scope>
        </dependency> 
``` 
Notice other compilation errors, this might be because of the exclusion of the target folder, generated sources are normally excluded from the source path we need to add them follow the below list,

    - Rebuild the project.    
    - Exclude the target folder.    
    - Include the generated-sources/annotations and test-generated-sources/annotations folders as sources directories.

   There is a lot of things to learn about domino please follow the below step by step tutorial that explains and show the simplicity of domino and how to use it.

* [Task 1 : Create your first domino application](#Task1)
* [Task 2: Run the application](#Task2)
* [Task 3: Creating a new domino module](#Task3)
* [Task 4: Implementing UI layout](#Task4) 
* [Task 5: Introducing new extension points](#Task5)

#### **Task 1 : Create your first domino application** <a name="Task1"></a>
For this tutorial we are going to implement a very simple domino application that will allow looking up emails from a server, as shown below image,

![enter image description here](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/050_contact_ui.gif)

*We will be using [Intellij](https://www.jetbrains.com/idea/) IDE and make sure your JDK is 1.8 or higher*
			
Let's start by creating a new project.

- Open intellij and press on **Create New Project**.

 ![image1](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/012.png)

- We are going to create a new Maven project using the domino application archetype, a window will pop up make sure to follow the below values as shown below image,

  - Step 1: maven.
  - Step 2: make sure of the project JDK to be 1.8.
  - Step 3: check the create from archetype checkbox.
  - Step 4: click on add archetype.

 ![image2](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/013.png)

- After clicking on add archetype button, another window will pop up fill it with the below values,

  - GroupId: `com.progressoft.brix.domino.archetypes`
  - ArtifactId: `domino-gwt-app-archetype`
  - Version: `1.0-rc.1`

![image3](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/014.png)

*After filling up the popped window click on the **OK** button.*
- Choose the created archetype and click **Next**.

![image5](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/015.png)

- Fill the dialog as shown below image and click **Next**.			

![image6](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/016.png)

- Continue by clicking **Next**.		

- Fill the dialog as shown below image and click **Finish**.	

![image8](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/018.png)

- Now the project is starting up, click on **enable auto import** at the bottom right corner of the screen *if appeared* as shown below image, and wait until Maven tasks are completed.

![image9](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/019.png)

When Maven completes the tasks a new project will be created, we now have a domino application ready to run and can add new modules to it, but before adding any new module let's have a look at the project structure as shown below image,

![image10](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/004_domino_app_structure.png)

If you noticed that your project is a multi module maven project that contains two modules a back-end module and a front-end module both modules are described below,

##### Back-end module	
The final output from any domino application will be provided from the back-end module, which means when you build a domino application you will only be interested in the output found under the **`target`** folder of the back-end module, the back-end module contains all what we need to build our application and produce deploy-able artifacts, like static resources, configuration files, assemblies and dependencies, **but not the source code**  we are not supposed to create classes or packages in the back-end module, because we are building a modular application and our code should be within the domino modules,these modules are added to the back-end module as dependencies. 

##### Front-end module
Same concept as the back-end module we don't add any source code directly to this module, front-end module contains a single class that acts as a main class for the client side code, this class is a normal GWT entry point with predefined logic that runs the client side application, we add the GWT client side modules to the front-end module as dependencies and when building the application front-end module will be compiled into JavaScript the output will be automatically placed into the **`webroot`** folder of the back-end module.

> For GWT we use `Thomas Broyer` [maven plugin](https://github.com/tbroyer/gwt-maven-plugin)  which automatically detect GWT module within any maven dependency and adds the required tags in the `.gwt.xml` files.

> The idea of separating client side Front-end code and the server side Back-end code, was actually inspired from `Thomas Broyer` [GWT archetype](https://github.com/tbroyer/gwt-maven-archetypes).

#### **Task 2 : Run the application** <a name="Task2"></a>
Before running the application we need to build it, open a terminal in Intellij and execute `mvn clean install` goal, this goal will trigger the GWT compiler,  after building the application successfully you will notice a new folder created inside `webroot` found in the back-end module, this new folder is the result of GWT compilation, also you will notice new jars, as domino produces jars not wars, in the target folder of the back-end module, focus on the fat jar as it represents the final output.

*The file `how-to.txt` lists the full instructions of how to run a domino application but we will go through them quickly below.*

- From Intellij menu select Run -> Edit configuration.

![image11](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/020.png)

- A window will pop up click on the green add button and select `Application` from the list.

![image12](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/021.png)

- Another window will pop up fill it as below,

    - Fill a name for the configuration.
    - Fill the Main class with : `com.progressoft.brix.domino.api.server.DominoLauncher`
    - Fill the program arguments with : `run com.progressoft.brix.domino.api.server.StartupVerticle -conf target/classes/config.json`
    - Select the Working directory as `domino-demo-backend` module folder.
    - Select the Use class path of module as `domino-demo-backend`
    - Make sure the JRE is 1.8.
    - Click **Apply and OK **.

![image13](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/022.png)

We are all set and ready to run the application, click the green run button on the top left of the tools bar.
![image14](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/023.png)
When the application is ready you should see the below message on the run console
**`INFO: Succeeded in deploying verticle`**
this means that the application is now up and running,  open any browser and visit **`http://localhost:8080`**
The browser page will be a blank page which is normal since we had only created an empty application we didn't add any module yet, hit **`F12`**  and look at the console the below logs will appear :

> Sun May 21 01:23:58 GMT+300 2017 com.progressoft.brix.domino.gwt.client.Core
INFO: Initialize domino module...
Sun May 21 01:23:58 GMT+300 2017 domino.tutorial.AppClientModule
INFO: Application frontend have been initialized.

### **Task 3 : Creating a new domino module** <a name="Task3"></a>
*As mentioned before we don't add any code to the back-end or front-end modules, in order for us to add a simple layout to the home page we need to add a new domino module.*

Below steps will help you to add a new domino module with a simple layout,	

- Right click on the **`domino-demo`** that is the main project the root level of the application, and select **New -> Module**.

![image15](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/024.png)

![image16](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/025.png)

- We are adding a new archetype as explained above, click on add a archetype.
*Note: make sure you have picked maven module and the create from archetype checkbox is checked as described above task.*
- A window will pop up fill it with the following values: 

  - GroupId: com.progressoft.brix.domino.archetypes
  - ArtifactId: domino-material-module-archetype
  - Version: 1.0-rc.1

- Choose the created archetype and click **Next**.
- In the Artifact Id set the value to `layout` and click **Next**.

![image17](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/026.png)

- Click on the green add button ![enter image description here](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/007_add_button.png) and add the below values : 

    - Name : module, Value : Layout **notice the uppercase L**.
    - Name : subpackage, Value : layout  **notice the lowercase l**.
  
![image18](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/027.png)
![image19](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/028.png)

- Keep on clicking **Next** until you finish the wizard.
- Wait until the maven task is completed then the new module should be created.
- Take a look at the project structure after the creation of the new module as shown below image:

![image20](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/029.png)

The layout module is actually a multi module maven project, below describes the structure of the module :

-  **layout-backend** : this is where the server code goes, open the module you will notice that there is some classes already created for example the `package-info` class this class defines the server module used by **APT** -Annotation Processing Tool- to generate a server module configuration, you will also find the `handlers` package that contains a handler class, this class is for when sending a request from the client to the server you will receive the request in such handler.

layout-backend module is not needed for this sample, can be deleted easily as listed below,

    - Right click on the `layout-backend` module and select **Remove module**
    - Right click on the `layout-backend` module and select **Delete**. 
    - Open the `layout` module `pom.xml` file and remove the `layout-backend` module from the modules list.

		
		<modules>
		     <module>layout-frontend</module>
		     <module>layout-frontend-ui</module>
		     <module>layout-shared</module>
		     <module>layout-backend</module> <!-- remove this line -->
		</modules> 
		 
- **layout-frontend** : this is where all the client side flow goes in, in this module we use APT to generate a client module configuration, the interaction with other modules, contributions to extension points, sending requests, all client side logic starts from here. Never add any UI rendering code, we don't force you but in this module you should never have buttons, text fields, check boxes etc ... 
*We encourage that your flow should be independent from any UI presentation.*

Open the module you will notice few already created classes, in some cases this might be all what we need but in our current demonstration this is more than what we need, lets clean it up a bit, follow the points below,

    - Open the `layout-frontend` module and navigate through the source until you find the **requests** package as shown below image,
	
	![image21](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/030.png)
	
    - We have deleted the backend module we don't need to make any requests to the server, right click on the request package and delete it.
    - Deleting the request package will produce compilation error, navigate to the test source folder and locate the file `LayoutClientModuleTest`, from this test class delete the second test case as shown below image as we don't need it anymore,
	
	![image22](https://raw.githubusercontent.com/GwtDomino/domino/master/documents/031.png)
	
    - Also remove the import com.progressoft.domino.sample.layout.client.requests.LayoutServerRequest;

    - Open the layout-frontend `pom.xml` file and remove the dependency on the layout-backend with the test scope.
```
<!-- remove this -->
 <dependency>
            <groupId>domino.tutorial</groupId>
            <artifactId>layout-backend</artifactId>
            <version>1.0-SNAPSHOT</version>
            <scope>test</scope>
        </dependency> 
``` 
Notice other compilation errors, this might be because of the exclusion of the target folder, generated sources are normally excluded from the source path we need to add them follow the below list,

    - Rebuild the project.    
    - Exclude the target folder.    
    - Include the generated-sources/annotations and test-generated-sources/annotations folders as sources directories.

   