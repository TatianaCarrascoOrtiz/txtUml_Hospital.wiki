Welcome to the txtUml_Hospital wiki!

I have created this project where you can see how works txtUML, based in Hospital example. 
In short words this project is exemplifying how works a Hospital. Let me explain you:

    1.	 A patient arrive to the hospital
    2.	The hospital could be open or close (is close for example when the whole hospital has an virus)
    3.	Then the nurse take the basic information of the patient.
    4.	The nurse decide if the patient need immediately attention like surgery, or need hospitalization or is a simple appointment.
           a.	In the consultation depends of the patient, could need a hospitalization.
           b.	In hospitalization a patient could need a surgery.
           c.	In surgery a patient could need an extra surgery.
           d.	And depend of each case, could discharge.
**The classes.-**
    1.	The code in txtUML of the diagram class you can see in:
           a.	/txtUml_Hospital/src/hospital/Hospital.xtxtuml

    2.	The code of state Machine that is explained the point 4, you can see:
           a.	/txtUml_Hospital/src/hospital/ Hospital_SM.xtxtuml

    3.	And the model:
           a.	/txtUml_Hospital/src/hospital/ model-info.xtxtuml

    4.	To see how is working and the graphic code(java) of the diagram class, you can see in:
           a.	/txtUml_Hospital/src/diagram/Diagram_Class.java

    5.	The java code of the state machine is in:
           a.	/txtUml_Hospital/src/diagram/Diagram_State.java

**The executable files.-**
    1.	Two short examples without graphics are: Main.java, and Main2.java
    2.	I have created a graphic example. It is the process when you arrive to the hospital, and it is open or close. You have to run the GUI_Hospital.java
    3.	To execute those files, you have to edit Run Configuration, in txtUML Application:
         a.	Create one:
             i.	The project is hospital2
            ii.	The is main.Main
         b.	Create the second:
             i.	The project is hospital2
            ii.	The is main.GUI_Hospital

    4.	Just to see the diagrams, in “Generate diagrams from txtUML”:
          a.	txtUML Project: hospital2
          b.	txtUML Model: hospital
          c.	txtUML diagram1: diagram.Diagram_Class
          d.	txtUML diagram2: diagram.Diagram_State
