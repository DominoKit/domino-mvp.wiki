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
