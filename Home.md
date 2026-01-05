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
Create a new Ecore modeling project. The projet and the metamodel must have the same name (the first letter can be uppercase or lowercase regardless).<br>
Here is an example with a project "MyDSL" and a metamodel "myDSL".<br>
<img width="222" height="189" alt="wiki1" src="https://github.com/user-attachments/assets/da6f0080-20f0-4b41-a754-2a7691266f30" />

Annotate the metaclasses with "Xmod_main" for the root class, "Xmod_exec" for executable classes and "Xmod_elem" for identifiable classes.<br>
<img width="501" height="126" alt="wiki2" src="https://github.com/user-attachments/assets/cce20d45-4236-4086-9049-f113716c8c71" />

Right-click the .ecore file of the metamodel and click on "Xmodeling Transformation".<br>
<img width="478" height="678" alt="wiki3" src="https://github.com/user-attachments/assets/ca3d7e89-4de1-475c-8541-7f7a215236df" />

Refresh the project by right-clicking it then "Refresh".