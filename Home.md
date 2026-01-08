# Documentation for Xmodeling Studio
This documentation explains step-by-step how to use the Xmodeling Studio's transformation engine.

## 1. Install Eclipse IDE
Get preferably the latest version of Eclipse IDE.<br>
The "DSL Developers" package carries the necessary dependencies : [Eclipse IDE DSL package](https://www.eclipse.org/downloads/packages/release/2025-12/r/eclipse-ide-java-and-dsl-developers)<br>
All versions are available at this link : [Eclipse IDE downloads page](https://www.eclipse.org/downloads/)<br>
By default, EMF and Xtext are included in Eclipse IDE for Java and DSL Developers. If the version you're using doesn't, install EMF (Eclipse Modeling Framework) and Xtext (Xtext SDK and Xtend SDK)

## 2. Get Xmodeling Studio's plugin
Download the [.jar plugin](https://github.com/h-richard/Xmodeling_Studio/blob/main/XmodelingPlugIn_1.0.0.1.jar) from the Xmodeling Studio's GitHub repository.<br>
Then, place it in the dropins/plugins/ folder of your Eclipse installation. Create it if it doesn't exist.<br>
Restart Eclipse before proceeding.

## 3. Using the plugin
Create a new Ecore modeling project.<br>
**> The projet and the metamodel must have the same name** (the first letter can be uppercase or lowercase regardless).<br>
**> The folder holding the metamodel must be named "model".**<br>
Here is an example with a project "PDL".<br>
<img width="224" height="154" alt="project initial stage" src="https://github.com/user-attachments/assets/b4892606-7d74-4935-9a02-0eea76ebc0cc" />

Create your metamodel, then annotate the metaclasses.<br>
Use "Xmod_main" for the root class, "Xmod_exec" for executable classes (classes that call business operations) and "Xmod_elem" for identifiable classes (classes that need an ID in the model).<br>
In this example, we make the model of a Process containing Activities which represent business operations. Process is the root class, Activity is an executable class (as it needs to call business operations) and both need to be identifiable.<br>
<img width="465" height="295" alt="metamodel" src="https://github.com/user-attachments/assets/0e60deec-42cf-4ce8-a950-efd605211c4e" />

Right-click the _.ecore_ file of the metamodel (here, _PDL.ecore_) and click on "Xmodeling Transformation".<br>
<img width="360" height="123" alt="transformation" src="https://github.com/user-attachments/assets/18f687ba-3e1e-4c4a-b774-eb732a5733c7" />

Refresh the project by right-clicking it then "Refresh".<br>

Create the _.genmodel_ file if it doesn't exist.<br>
In it, right-click the metamodel and select "Generate Model Code".<br>
Make sure to generate your model code **after** doing the transformation.<br>

Your project should now look as follows :<br>
<img width="249" height="722" alt="project files" src="https://github.com/user-attachments/assets/6cbef2db-a221-44fc-820e-0148d453fbcd" /><br>
At this point, you should still have errors in the Utils file (sometimes also in the Validator file).<br>

<img width="811" height="457" alt="metamodel graphical view" src="https://github.com/user-attachments/assets/80d29132-5d73-4a70-9f47-694d3be20119" /><br>

## 4. Xtext
This section is only required if you plan on using Xtext for a textual syntax.<br>
If not, you can remove the "xtext" folder and comment lines 19, 20, 22, 33, 34 and 171 to 214 of the Utils file (here, _PDLUtils.java_).<br>

Create a new Xtext project from existing Ecore models.<br>
<img width="148" height="95" alt="xtext projects" src="https://github.com/user-attachments/assets/5af1938e-10f1-4d6a-9f11-b79b5c893592" /><br>
The main Xtext grammar (_PDL.xtext_) is located in the main Xtext project, here under src/org.xtext/.<br>
Open it and replace the Xmod rules with the ones provided in the xtext/XtextGrammar.xtext file.<br>
Once you're done, run the generation script _.mwe2_.<br>

Replace the Validator file under src/org.xtext.validation/ with the one provided in xtext/validation/.<br>
You may have to change the name of the package depending on how you named your Xtext project.<br>

You can now run the Xtext main project as an Eclipse Application.
Right-click the project then select Run As > Eclipse Application.
It will open a new empty workspace. Simply make a new project and edit your models inside.<br>
<img width="661" height="325" alt="model edition" src="https://github.com/user-attachments/assets/ff2e5a1e-2e58-4ae7-bfa0-86f3bfacfd66" /><br>

Now, to link the Xtext parser, open the _MANIFEST.MF_ in the META-INF folder of your project.<br>
Under "Dependencies" then "Required Plug-ins", click on Add and import the following dependencies :<br>
- org.eclipse.xtext
- com.google.inject
- org.apache.log4j

Right-click your main Xtext project (here, _org.xtext.PDL_) and export it as a JAR file.<br>
Right-click the main project (here, _PDL_) and open BuildPath > Configure Build Path...<br>
Click on "Classpath" then "Add External JARs" and select the JAR file you just exported earlier.<br>
<img width="815" height="190" alt="buildpath" src="https://github.com/user-attachments/assets/2b7f17ef-5269-403a-a62d-d63a0b045b85" /><br>

## 5. Completing the code
Complete the execution engine (only edit your own classes).<br>
Change "@generated" for "@generated NOT" to prevent your code from being erased whenever you modify the metamodel.<br>
<img width="343" height="258" alt="process run code" src="https://github.com/user-attachments/assets/1b64606c-e028-49c2-a420-122539b698f5" /><br>
<img width="434" height="325" alt="activity execute code" src="https://github.com/user-attachments/assets/ec391ff3-dac7-4b41-ad0a-3b35be44c653" /><br>
Write the business code. <br>
<img width="443" height="232" alt="business code" src="https://github.com/user-attachments/assets/4a142b6b-71bd-459a-b65b-6bf25a601041" /><br>

## 6. Running the application
Finally, create a class with a main function in the _src/_ folder.<br>
Enter the path of your model. Here, "runtime-EclipseApplication" is the default name of the workspace created when running the Xtext editor.<br>
Instantiate your business code classes (here ActivityServices) and store them using the _putExtMap()_ method of the Utils class.<br>
Load the model, then run your application.<br>
<img width="682" height="318" alt="main-code" src="https://github.com/user-attachments/assets/63a6efd3-c920-4955-9636-19604763ab9e" />

