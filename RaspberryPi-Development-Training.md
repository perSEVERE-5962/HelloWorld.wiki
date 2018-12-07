The purpose of this document is to demonstrate how to use VS Code to build, test, and deploy java applications to the Raspberry Pi.
## HelloWorld

Clone the following git repository to your PC:

https://github.com/perSEVERE-5962/HelloWorld.git

To clone: 
* Open Git Kraken
* File > Clone repo
* Make sure you are on the Clone with URL option
* Click browse on “Where to clone to”
  * Navigate to your git workspace
    * (IF Team laptop) Local disk (C:) > Users > mvrobotics >git 
    * Press Select folder
* Paste the above URL into the URL box

Add the folder to VSCode
* File->Add Folder to Workspace
* Select the HelloWorld folder created by the git clone

Right-click the HelloWorld folder and select “New Folder”

Call the new folder src/main/java/hello
    
* "src/main/java" is the standard folder path for java projects   
* "hello" is the name of the package

Right-click on the “hello” folder that you just created and select “New File”

Name the file HelloWorld.java

You should now have the empty file opened in the VSCode editor

Create the HelloWorld class

    package hello;

    public class HelloWorld {
        public static void main(String[] args) {
            System.out.println("Hello World!");
       }
    }

Save the file

_Note: if VSCode reports an error on the **package hello;** line then simply close VSCode and restart it._

## Compile the file

Now that we have the HelloWorld.java file written, we need to be able to compile it.

FRC is using Gradle to compile and deploy code starting with the 2019 season, so we will do the same.

Right-click on the “HelloWorld” folder and select “New File”

Name the file **build.gradle**

Add the java plugin
    apply plugin: 'java'

Add the repositories to use
    repositories {
        jcenter()
    }

Save the changes

Now build your project

Right-click on the HelloWorld folder and select **Open in Terminal**

Execute: `./gradlew clean build`

This will create a “build” folder that will contain the class files and the jar file.

Now we would like to be able to run our code, so we need to add the following lines to our build.gradle file

    apply plugin:'application'
    mainClassName = "hello.HelloWorld"

Save the changes

Execute: `./gradlew run`

You should see something like the following:

    > Task :run
    Hello World!

    BUILD SUCCESSFUL in 1s
    2 actionable tasks: 1 executed, 1 up-to-date


***
_For the rest of the instructions see the document called **RaspberryPi Development Training** on our google drive in the Software folder_
