
# VERDICT Analysis for Architectural Models
The VERDICT tool is implemented as a plug-in to the [OSATE](https://osate.org/) (Open Source AADL Tool Environment). The current version of VERDICT is delivered with OSATE 2.7.0. This document provides an introduction to creating an AADL model for analysis with VERDICT. The VERDICT tool currently supports the following AADL language elements.

system/abstract/device/process/thread type
> feature: ports, provides/requires data access

bus type

system/abstract/device/process/thread implementation
> subcomponents

> connections
> > unidirectional

> > bidirectional

port
> in/out/in out

> data/event

property set
> property
> > with default value

> > Boolean/string/integer/enumerated type

property definition
> actual connection bindings for bus

## Creating an AADL Model for VERDICT

To create a model for a system to be analyzed by VERDICT one must first create an AADL model in OSATE that captures the system's architecture.  This model can be later enriched with VERDICT specific information. 

Part of this information is added as VERDICT-specific AADL properties as described below. The rest, specifically, behavioral information, is entered as a formal specification in the AGREE language for each computational component of the system. More details on how to model a system's architecture in AADL and add behavioral specifications can be found in a tutorial available as [Appendix A: AADL Modeling Tutorial](https://github.com/ge-high-assurance/VERDICT/wiki/Appendix-A:-AADL-Modeling-Tutorial).


## Declaring and setting VERDICT Properties
After your AADL model is created, you may add properties to it that will be used by the VERDICT tool during the analysis. There are five types of VERDICT Properties: 1) Component, 2) Connection and Port, 3) Cyber Attack, 4) Cyber Defense and 5) Design Assurance Level (DAL). The DAL properties are always used in combination with Cyber Defense properties. The VERDICT Properties are declared in the VERDICT_Properties.aadl file and then set for specific ports, connections and components in the "system implementation" section of the model. This section of the document provides more information on the various property types and how to use them.

### Cyber Attack Properties from TA 1
TA 1 and 2 teams collaborated to develop the following table of Cyber Attack Properties. The teams will use these properties in 2020 versions of the tool chain to communicate cyber requirements from TA 1 to TA 2. For example, the first Cyber Attack Property in the table is _Configuration Attack_. TA 1 will assign the _Configuration Attack_ property to the appropriate components and connections in the AADL model. If TA 1 assigns the _Configuration Attack_ property to the _Mission Management_ application in the AADL model, TA 2 would interpret that as "The _Mission Management_ application shall be resilient to _Configuration Attack_". 

![](./images/drone/TA1%20Cyber%20Attack%20Table.png)  

### Port and Connection Properties
Port and Connection properties are declared in the VERDICT_Properties.aadl file shown in the following figure. All AADL models that use VERDICT can use the same VERDICT_Properties.aadl file. System and Design Engineers use the properties in the implementation section of the AADL model to describe important attributes such as whether or not the connection is _encrypted_ or _authenticated_.

![](./images/drone/Ports%20and%20Connection%20Properties.png)

### Component Properties
Component properties are declared in the VERDICT_Properties.aadl file shown in the following figure. System and Design Engineers use the properties in the implementation section of the AADL model to describe important attributes such as whether or not the component is _inside the trust boundary_.

![](./images/drone/Component%20Properties%20Declaration.png)

### Cyber Defense and Design Assurance Level Properties

Cyber Defense and Design Assurance Level (DAL) properties are declared in the VERDICT_Properties.aadl file shown in the following figure. System and Design Engineers use the properties in the implementation section of the AADL model to describe important defense attributes and level of design assurance such as whether or not the connection or component has _secure boot_ or _encrypted storage_.

![](./images/drone/Cyber%20Defense%20Properties.png)

### Setting VERDICT Properties in the AADL model

The following figure shows VERDICT Component,Cyber Defense and DAL properties being set in the "Radio" _system_ _subcomponent_ in the _system implementation_ section of the model. The Port, Connection, Component, Cyber Defense and DAL Properties will become part of design practice and included as common attributes for reused components. We intend to develop a library of common component AADL models that include VERDICT properties. The System and Design Engineers will review and perhaps update VERDICT properties during design, then perform VERDICT analysis and, based on the feedback, recommend additional safety and\or security mitigation.    

![](./images/drone/Component%20Properties.png)

## Mission, Cyber & Safety Requirements and Relations defined in VERDICT Annex

Mission, Cyber & Safety Requirements, Cyber & Safety Relations, and Error Events are written in the AADL model using the VERDICT annex. Cyber, Safety and Mission Requirements may only be declared in a VERDICT annex within the top-level system type. Cyber Requirements can be aggregated and associated to a particular Mission Requirement. Cyber & Safety Relations may only be declared within a subcomponent system type, and they describe the vulnerability flow between the inputs and outputs of an individual component within the system. The following figure shows an AADL system model of a  _Camera_. The _Camera_ has one input port labeled camera_in and 2 output ports labeled camera_out and health_status. The VERDICT annex is used to define Cyber & Safety Relations for the camera out port, and Error Events for _loss of availability_ and _undetected erroneous data_ of the _Camera_.   

![](./images/drone/Annex%20Set%20Parameters.png) 

### Mission Requirements

The following figure shows the template for defining Mission Requirements in the VERDICT annex.

![](./images/drone/Annex%20Mission%20Requirements.png)

### Security Relations & Requirements

The following figure shows the template for defining Cyber Relations in the VERDICT annex. Cyber Relations are used to map component vulnerability of inputs to outputs. For example, the figure below shows that the Availability of out1 is impacted by the the Availability of in1 or in2.  

![](./images/drone/Annex%20Cyber%20Relation.png)

VERDICT requires the user to declare the Cyber Relations for each of the components in the AADL model. Cyber Relations represent the relationship of the input and output signals of a component. Cyber Relations are defined in the declaration section of the AADL model using the verdict annex. The figure below shows the the Cyber Relations for a Radio component. 
The comm_out integrity is impacted by the plan_in integrity, etc.

![Cyber Relations](./images/drone/Cyber%20Relations.PNG)

The following figure shows the template for defining Cyber Requirements in the VERDICT annex. Cyber Requirements must only be declared at the top most system level of the AADL project. It's a good practice to enter a message of the form "The <Confidentiality,Integrity,Availability> of the _subject variable_ shall be <None, Minor, Major, Hazardous or Catastrophic> in the "description" field. For example - The **Integrity** of the estimated position signal input to the Navigator shall be **Hazardous**.  

![](./images/drone/Annex%20Cyber%20Requirement.png)

### Error Events and Safety Requirements & Relations

The following figure shows the template for defining Error Events in the VERDICT annex. Error events are defined in the declaration section of the AADL model using the VERDICT annex.

![](./images/drone/Annex%20Error%20Event.png)

The following figure shows the template for defining Safety Relations in the VERDICT annex. Safety Relations are defined in the declaration section of the AADL model using the VERDICT annex.

![](./images/drone/Annex%20Safety%20Relation.png)

The following figure shows the template for defining Safety Requirements in the VERDICT annex. Safety Requirements must only be declared at the top most system level of the AADL project.

![](./images/drone/Annex%20Safety%20Requirement.png)

