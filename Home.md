# Documentation for Xmodeling Studio

Xmodeling Studio is tool which proposes a generic infrastructure that automatically executes the operations associated with the elements of an executable model during its interpretation by the corresponding xDSL execution engine and that integrates these relationships between the model and the code. It takes the shape of an EMF plugin offering the following features :

- A metamodel transformation for adding the metaclasses associating operation calls with the xDSL;
- The corresponding Java code for their automatic invocation during the execution;
- A fragment of Xtext grammar for editing the operation calls and a validator for verifying their correctness;
- The generation of an utility Java class for loading and connecting the model to external Java objects used by the operation calls.

This documentation explains step-by-step how to use the Xmodeling Studio's transformation engine.

## 1. Installation

Get preferably the latest version of Eclipse IDE.<br>
The "DSL Developers" package carries the necessary dependencies : [[Eclipse IDE DSL package](https://www.eclipse.org/downloads/packages/release/2025-12/r/eclipse-ide-java-and-dsl-developers)]<br>
All versions are available at this link : [[Eclipse IDE downloads page](https://www.eclipse.org/downloads/)]<br>
By default, EMF and Xtext are included in Eclipse IDE for Java and DSL Developers. If the version you're using doesn't, install EMF (Eclipse Modeling Framework) and Xtext (Xtext SDK and Xtend SDK)

Download the [[.jar plugin](https://github.com/h-richard/Xmodeling_Studio/blob/main/XmodelingPlugIn_1.0.0.1.jar)] from the Xmodeling Studio's GitHub repository.<br>
Then, place it in the dropins/plugins/ folder of your Eclipse installation. Create it if it doesn't exist.<br>
Restart Eclipse before proceeding.

## 2. Running example

In this example, we are going to define an xDSL representing a process and composed of an ordered list of activities. To each activity, we want to associate an operation (any Java method) and manage the data flow between the operations.

After writing the code executing our activities, we realize we don’t know at this point what to actually execute in the *execute()* method of *Activity*.

<img width="356" height="267" alt="process class code of run() method" src="https://github.com/user-attachments/assets/49df7442-1597-4885-8deb-3198ea7a4bea" />

Xmodeling Studio allows us to dynamically make the link between the execute() method and the actual operations we want to execute. We are going to explain step-by-step how to set this up.

Creating an software with Xmodeling Studio can be divided in two roles : the language engineer and the software engineer.<br>
The first one creates the metamodel, the DSL and the execution engine. The latter makes models and maintains the business code.

## 3. Language engineer
### 3.1. Metamodel

Create a new Ecore modeling project.<br>
**> The projet and the metamodel must have the same name** (the first letter can be uppercase or lowercase regardless).<br>
**> The folder holding the metamodel must be named "model".**<br>
Here is an example with a project "PDL".<br>
<img width="224" height="154" alt="project initial stage" src="https://github.com/user-attachments/assets/b4892606-7d74-4935-9a02-0eea76ebc0cc" />

Create your metamodel, then annotate the metaclasses.<br>
Use "Xmod_main" for the root class, "Xmod_exec" for executable classes (classes that call business operations) and "Xmod_elem" for identifiable classes (classes that need an ID in the model).<br>
In this example, we make the model of a Process containing Activities which represent business operations. *Process* is the root class, *Activity* is an executable class (as it needs to call business operations) and both need to be identifiable.<br>
<img width="465" height="295" alt="base metamodel" src="https://github.com/user-attachments/assets/0e60deec-42cf-4ce8-a950-efd605211c4e" />

<img width="175" height="222" alt="base metamodel graphical representation" src="https://github.com/user-attachments/assets/8ffefc78-58b8-44bb-a886-438225461ec9" />

Right-click the *.ecore* file of the metamodel (here, *PDL.ecore*) and click on "Xmodeling Transformation".<br>
<img width="360" height="123" alt="transformation option selected" src="https://github.com/user-attachments/assets/18f687ba-3e1e-4c4a-b774-eb732a5733c7" />

Refresh the project by right-clicking it then "Refresh".

Create the *.genmodel* file if it doesn't exist.<br>
In it, right-click the metamodel and select "Generate Model Code".<br>
Make sure to generate your model code **after** doing the transformation.

Your project should now look as follows :<br>
<img width="249" height="722" alt="project files after transformation" src="https://github.com/user-attachments/assets/6cbef2db-a221-44fc-820e-0148d453fbcd" />
<img width="409" height="411" alt="metamodel graphical representation after transformation" src="https://github.com/user-attachments/assets/4c52be44-5a16-44f4-9705-9a28ea618b8f" /><br>
At this point, you should still have errors in the Utils file (sometimes also in the Validator file).

The *Xmod_Operation* class represents a call to a business operation.<br>
*Xmod_Action* represents a sequence of operations.<br>
*Xmod_Element* adds an ID attribute for identification purposes.<br>
*Xmod_Exception* is the Xmod representation of an exception. It contains a category (*Xmod_ExceptionKind*) and a reaction to have in the event of such exception (*Xmod_ExceptionReaction*).

The utility (Utils) file comes with a number of methods. Notable ones include :

- *putExtMap()* : inserts an external object in the engine, making it available for usage in models.
- *loadProcessFromXmi()* : loads a XMI model and outputs an instance of *Process*
- *loadProcessFromPDLModel()* : loads a PDL model and outputs an instance of *Process*

The names “Process” and “PDL” may vary depending on how you designed your DSL.

### 3.2. Xtext

This section is only required if you plan on using Xtext for a textual syntax.<br>
If not, you can remove the "xtext" folder and comment lines 19, 20, 22, 33, 34 and 171 to 214 of the Utils file (here, *PDLUtils.java*).

Create a new Xtext project from existing Ecore models.<br>
<img width="148" height="95" alt="list of xtext projects" src="https://github.com/user-attachments/assets/5af1938e-10f1-4d6a-9f11-b79b5c893592" /><br>
The main Xtext grammar (*PDL.xtext*) is located in the main Xtext project, here under *src/org.xtext/*.<br>
Open it and replace the Xmod rules with the ones provided in the *xtext/XtextGrammar.xtext* file.<br>
Once you're done, run the generation script *.mwe2*.

Replace the Validator file under *src/org.xtext.validation/* with the one provided in *xtext/validation/*.<br>
You may have to change the name of the package depending on how you named your Xtext project.

Now, to link the Xtext parser, open the *MANIFEST.MF* in the META-INF folder of your project.<br>
Under "Dependencies" then "Required Plug-ins", click on Add and import the following dependencies :

- org.eclipse.xtext
- com.google.inject
- org.apache.log4j

Right-click your main Xtext project (here, *org.xtext.PDL*) and export it as a JAR file.<br>
Right-click the main project (here, *PDL*) and open BuildPath > Configure Build Path...<br>
Click on "Classpath" then "Add External JARs" and select the JAR file you just exported earlier.<br>
<img width="815" height="190" alt="project buildpath" src="https://github.com/user-attachments/assets/2b7f17ef-5269-403a-a62d-d63a0b045b85" />

### 3.3. Execution engine

Complete the execution engine code (don't edit Xmod classes).<br>
Change "@generated" for "@generated NOT" to prevent your code from being erased whenever you modify the metamodel.<br>
In our example, we simply find the *Xmod_Action* with the ID "execute", the name we will be giving to the sequence of operation calls in each *Activity*, and we execute it.<br>
Be careful not to confuse the *execute()* method of *Activity* with the *execute()* method of *Xmod_Action*.<br>
<img width="440" height="336" alt="activity class code of execute() method" src="https://github.com/user-attachments/assets/18944a5b-7e82-4754-8414-e08ace13645f" />

## 4. Software engineer
### 4.1. Business code

Write or link up the business code.<br>
The methods you wish to call **must be public**.<br>
<img width="435" height="470" alt="business code" src="https://github.com/user-attachments/assets/34a663f8-9a6a-4502-b70b-68a838818031" />

### 4.2. Model edition

To edit models, you can run the Xtext main project as an Eclipse Application.<br>
Right-click the project then select Run As > Eclipse Application.<br>
It will open a new empty workspace. Simply make a new project and edit your models inside.

The Xmodeling Studio's syntax goes as follow :<br>
Operation calls are defined in Action blocks. An Action then can be described as a sequence of calls to business operations.<br>
You create a new Action block with the *Action* keyword, followed by its name (which is also its xmod_id). Several actions can be defined for a model element.<br>
Each operation call starts with the *call* keyword, followed by the name of the desired business operation, then its parameters in parenthesis.<br>
Other keywords include :

- (mandatory) *on* : precises the object on which the business operation is to be called on (the owning class of said method).
- *returns* : precises which object is to be updated with the return value of the operation.
- *onError... then...* : selects a kind of exception to catch then the reaction the execution engine must take whenever said exception is lifted. An operation call can be made before the reaction.

Usable exception kinds are :

- *unknownNamespace*: the specified nameSpace is invalid.
- *objectNotFound*: the Java object cannot be retrieved from the reference.
- *methodNotFound*: no Java method with the specified name can be found for the target object.
- *parametersNotMatching*: no Java method with the specified name matches the given list of parameter types for the target object.
- *returnTypeNotMatching*: the return type of the Java method is not assignable to the type of the object to be updated.
- *methodException*: the Java method has been invoked but has thrown an exception (hereafter referred to as a business exception).
- *other*: represents any exception that is not explicitly handled (used only during model editing and not during execution)

Usable reactions are :

- *continue*: execution of the current sequence of *Xmod_Operation* elements continues.
- *skip*: execution of the current sequence of operations is aborted.
- *exit*: execution of the entire program is terminated.

It is worth noting these are the initial reactions provided by Xmodeling Studio, but you can your own business reactions to this list.<br>
To do so, simply edit the 
*Xmod_ExceptionReaction* enumeration in the metamodel and re-generate.<br>
<img width="857" height="520" alt="model edition" src="https://github.com/user-attachments/assets/49d3b4b6-4587-4c22-b742-8740247b42d1" />

### 4.3. Running the application

Finally, create a class with a main function in the *src/* folder.<br>
Enter the path of your model. Here, "runtime-EclipseApplication" is the default name of the workspace created when running the Xtext editor.<br>
Instantiate your business code classes (here *Calculus*) and store them using the *putExtMap()* method of the Utils class.<br>
Load the model, then run your application.<br>
<img width="685" height="335" alt="main code" src="https://github.com/user-attachments/assets/13785628-c56d-4d98-a4c4-a79d41af8a92" />
