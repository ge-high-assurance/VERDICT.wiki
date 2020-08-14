## 1.1 Overview
The Overall DARPA CASE Toolchain shown below is designed to enable System Engineers to analyze security along with other desired properties (e.g., safety, performance, cost, weight) at design time. 

![Figure 1: DARPA CASE Program](./images/drone/CASE-Program-Diagram.png)
 
The program has seven Technical Areas (TA). TA 6 are the System Providers. They provide the systems to analyze including requirements, models, and code. TA 5 are the System Integrators. They facilitate integration of all the tools into a tool-chain. TA 4 is focused on Explainable Formal Methods. They are developing technology and tools that enables system engineers to benefit from formal methods technology without being formal methods experts.  TA 3 supports Legacy Components such as binary and source code. TA 3 is working on tools that will extract models and properties from legacy code, so that it may be understood more clearly and reused. TA 2 is Design for Resiliency. The TA 2 performers are developing design tools to model, analyze and verify improvements in cyber-resiliency properties. The TA 1 performers are generating cyber-resiliency properties from the content provided to them by the TA 6 system providers.

## 1.2 Model Based Architecture Analysis & Synthesis (MBAAS)
The GE team is working on TA 2, Design for Resiliency. The GE VERDICT tool has two major functions. The first is the Model Based Architecture Synthesis (MBAS). The MBAS tool, takes in architecture models, mission, safety and cyber-resiliency requirements, then generates fault and attack-defense trees with resiliency metrics. The MBAS tool uses the fault and attack-defense tree information along with cybersecurity requirements and constraints as inputs to a synthesis function that in Phase 2 of the program will generate an architecture that meets predefined resiliency design constraints. The MBAS tool is built as an extension to a Fault Tree modeling and synthesis tool named [SOTERIA](https://github.com/ge-high-assurance/SOTERIA) that was developed previously for NASA. The MBAS tool enables the system engineer to model components, then synthesize architectures that meet both safety (based on fault tree analysis) and security (based on attack-defense tree analysis) design goals.   
 
## 1.3 Cyber Resiliency Verifier (CRV)
The second major function in the GE TA 2 Design for Resiliency project is the Cyber-Resiliency Verifier (CRV). The CRV takes in formal cyber-resiliency properties/requirements, architecture, and behavioral models - performs a formal analysis using an improved version of the Kind2 model checker developed at the University of Iowa, then returns design proof evidence, localized design errors, suggested run time monitors, and test cases. 

## 1.4 New Capabilities since V19.0 released for the PI Meeting in August 2019
The VERDICT 19.1 release includes the following new capabilities:
1. Support for additional Component, Connector, Cyber Attack and Cyber Defense Properties
2. Support for additional CAPEC threats and NIST-800-53 mitigations
3. Support for hierarchical AADL models
 
## 1.5 New Capability targeted for February PI Meeting
The VERDICT 20.0 release planned for the PI Meeting in February 2020 intends to include the following new capabilities:
1. Support for additional AADL language elements
2. Update on integration of translator with the UTRC TA 4 team

## 1.6 AADL Language Elements Supported
At the time of the 2019 Tool Assessment #3 VERDICT 19.1 Release, the VERDICT tool supported a subset of the AADL language which is shown in the following list.

* system
* in data port
* out data port 
* subcomponents
 
# 2 VERDICT Analysis for Architectural Models
The VERDICT tool is implemented as a plug-in to the [OSATE](https://osate.org/) (Open Source AADL Tool Environment). The Tool Assessment #3 version of VERDICT is delivered with OSATE 2.6.0. This document provides an introduction to creating an AADL model for analysis with VERDICT.

## 2.1 Creating an AADL Model for VERDICT

To create a model for a system to be analyzed by VERDICT one must first create an AADL model in OSATE that captures the system's architecture.  This model can be later enriched with VERDICT specific information. 

Part of this information is added as VERDICT-specific AADL properties as described below. The rest, specifically, behavioral information, is entered as a formal specification in the AGREE language for each computational component of the system. More details on how to model a system's architecture in AADL and add behavioral specifications can be found in a tutorial available as [Appendix A](#Appendix-a-aadlagree-modeling-tutorial).


## 2.2 Declaring and setting VERDICT Properties
After your AADL model is created, you may add properties to it that will be used by the VERDICT tool during the analysis. There are five types of VERDICT Properties: 1) Component, 2) Connection and Port, 3) Cyber Attack, 4) Cyber Defense and 5) Design Assurance Level (DAL). The DAL properties are always used in combination with Cyber Defense properties. The VERDICT Properties are declared in the VERDICT_Properties.aadl file and then set for specific ports, connections and components in the "system implementation" section of the model. This section of the document provides more information on the various property types and how to use them.

### 2.2.1 Cyber Attack Properties from TA 1
TA 1 and 2 teams collaborated to develop the following table of Cyber Attack Properties. The teams will use these properties in 2020 versions of the tool chain to communicate cyber requirements from TA 1 to TA 2. For example, the first Cyber Attack Property in the table is _Configuration Attack_. TA 1 will assign the _Configuration Attack_ property to the appropriate components and connections in the AADL model. If TA 1 assigns the _Configuration Attack_ property to the _Mission Management_ application in the AADL model, TA 2 would interpret that as "The _Mission Management_ application shall be resilient to _Configuration Attack_". 

![](./images/drone/TA1%20Cyber%20Attack%20Table.png)  

### 2.2.2 Port and Connection Properties
Port and Connection properties are declared in the VERDICT_Properties.aadl file shown in the following figure. All AADL models that use VERDICT can use the same VERDICT_Properties.aadl file. System and Design Engineers use the properties in the implementation section of the AADL model to describe important attributes such as whether or not the connection is _encrypted_ or _authenticated_.

![](./images/drone/Ports%20and%20Connection%20Properties.png)

### 2.2.3 Component Properties
Component properties are declared in the VERDICT_Properties.aadl file shown in the following figure. System and Design Engineers use the properties in the implementation section of the AADL model to describe important attributes such as whether or not the component is _inside the trust boundary_.

![](./images/drone/Component%20Properties%20Declaration.png)

### 2.2.4 Cyber Defense and Design Assurance Level Properties

Cyber Defense and Design Assurance Level (DAL) properties are declared in the VERDICT_Properties.aadl file shown in the following figure. System and Design Engineers use the properties in the implementation section of the AADL model to describe important defense attributes and level of design assurance such as whether or not the connection or component has _secure boot_ or _encrypted storage_.

![](./images/drone/Cyber%20Defense%20Properties.png)

### 2.2.5 Setting VERDICT Properties in the AADL model

The following figure shows VERDICT Component,Cyber Defense and DAL properties being set in the "Radio" _system_ _subcomponent_ in the _system implementation_ section of the model. The Port, Connection, Component, Cyber Defense and DAL Properties will become part of design practice and included as common attributes for reused components. We intend to develop a library of common component AADL models that include VERDICT properties. The System and Design Engineers will review and perhaps update VERDICT properties during design, then perform VERDICT analysis and, based on the feedback, recommend additional safety and\or security mitigation.    

![](./images/drone/Component%20Properties.png)

## 2.3 Mission, Cyber & Safety Requirements and Relations defined in VERDICT Annex

Mission, Cyber & Safety Requirements, Cyber & Safety Relations, and Error Events are written in the AADL model using the VERDICT annex. Cyber, Safety and Mission Requirements may only be declared in a VERDICT annex within the top-level system type. Cyber Requirements can be aggregated and associated to a particular Mission Requirement. Cyber & Safety Relations may only be declared within a subcomponent system type, and they describe the vulnerability flow between the inputs and outputs of an individual component within the system. The following figure shows an AADL system model of a  _Camera_. The _Camera_ has one input port labeled camera_in and 2 output ports labeled camera_out and health_status. The VERDICT annex is used to define Cyber & Safety Relations for the camera out port, and Error Events for _loss of availability_ and _undetected erroneous data_ of the _Camera_.   

![](./images/drone/Annex%20Set%20Parameters.png) 

### 2.3.1 Mission Requirements

The following figure shows the template for defining Mission Requirements in the VERDICT annex.

![](./images/drone/Annex%20Mission%20Requirements.png)

### 2.3.2 Security Relations & Requirements

The following figure shows the template for defining Cyber Relations in the VERDICT annex. Cyber Relations are used to map component vulnerability of inputs to outputs. For example, the figure below shows that the Availability of out1 is impacted by the the Availability of in1 or in2.  

![](./images/drone/Annex%20Cyber%20Relation.png)

VERDICT requires the user to declare the Cyber Relations for each of the components in the AADL model. Cyber Relations represent the relationship of the input and output signals of a component. Cyber Relations are defined in the declaration section of the AADL model using the verdict annex. The figure below shows the the Cyber Relations for a Radio component. 
The comm_out integrity is impacted by the plan_in integrity, etc.

![Cyber Relations](./images/drone/Cyber%20Relations.PNG)

The following figure shows the template for defining Cyber Requirements in the VERDICT annex. Cyber Requirements must only be declared at the top most system level of the AADL project. It's a good practice to enter a message of the form "The <Confidentiality,Integrity,Availability> of the _subject variable_ shall be <None, Minor, Major, Hazardous or Catastrophic> in the "description" field. For example - The **Integrity** of the estimated position signal input to the Navigator shall be **Hazardous**.  

![](./images/drone/Annex%20Cyber%20Requirement.png)

### 2.3.3 Error Events and Safety Requirements & Relations

The following figure shows the template for defining Error Events in the VERDICT annex. Error events are defined in the declaration section of the AADL model using the VERDICT annex.

![](./images/drone/Annex%20Error%20Event.png)

The following figure shows the template for defining Safety Relations in the VERDICT annex. Safety Relations are defined in the declaration section of the AADL model using the VERDICT annex.

![](./images/drone/Annex%20Safety%20Relation.png)

The following figure shows the template for defining Safety Requirements in the VERDICT annex. Safety Requirements must only be declared at the top most system level of the AADL project.

![](./images/drone/Annex%20Safety%20Requirement.png)

## 2.4 VERDICT User Feedback

The following figure shows MBAS user feedback in the VERDICT tool. After the VERDICT MBAS tool is executed, user feedback is provided in the MBAS Result console tab. When the Acceptable Likelihood is not satisfied, the user can right click on the red failure icon to view the Failure Paths. This tab shows the Likelihood of successful attack for each of the attacked components, along with the CAPEC Attack Type and Suggested NIST 800-53 Defense. The System and Design Engineers using the VERDICT tool will use this information to help them understand where this system is vulnerable and to suggest options for improving resilience.

![](./images/drone/MBAS%20Feedback.png)

### 2.4.1 [CAPEC](https://capec.mitre.org/) Threats

The following figure shows a table listing all of the CAPEC threats supported by the 19.1 version of VERDICT. For more information on CAPEC, follow the link in the section title to the Mitre web site.

![](./images/drone/MBAS%20STEM%20CAPEC.png)

The following figure shows the mapping of CAPEC threats to NIST 800-53 mitigation controls and Cyber Defense Properties. The table is very useful when analyzing the MBAS feedback in the Failure Path tab. 

![](./images/drone/MBAS%20STEM%20CAPEC%20Map.png)

### 2.4.2 Recommended Cyber Defense Mitigations ([NIST 800 - 53](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r4.pdf)) 

The following table shows a list of NIST Defenses supported by the 19.1 version of VERDICT. For more information on NIST 800-53 Control defenses follow the link in the section title.

![](./images/drone/MBAS%20STEM%20NIST.png)

### 2.4.3 Attack-Defense Tree

The following figure shows an example portion of an Attack Defense Tree graphic. These graphics are very broad and more appropriately viewed on a large scale display or poster plot. The Attack-Defense Tree svg files are located in the following directory - /home/ubuntu/VERDICT-0.6.0/extern/STEM/Output/Soteria_Output/

![](./images/drone/MBAS%20Attack%20Defense%20Tree.png)

### 2.4.4 Safety\Reliability Feedback

The following figure shows an example of the initial output from the fault tree analysis. Eventually, this output will be formatted to match the cyber feedback. The figure shows the Cutset probability of failure for Safety Requirement 2.  

![](./images/drone/MBAS%20Safety.png)

### 2.4.5 Fault Tree 

The following figure shows an example portion of a Fault Tree graphic. These graphics are very broad and more appropriately viewed on a large scale display or poster plot. The Fault Tree svg files are located in the following directory - /home/ubuntu/VERDICT-0.6.0/extern/STEM/Output/Soteria_Output/

![](./images/drone/MBAS%20Fault%20Tree.png)

## 2.5 User entered Cyber Defense Properties

The following figure shows Cyber Defense and Design Assurance Level properties being applied to the _Navigation_ AADL model component, and the MBAS Result tab which shows that the model succeeded in terms of satisfying the Acceptable Likelihood of Successful Attack.

![](./images/drone/MBAS%20Navigation%20Pass.png)