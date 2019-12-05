# 1) Tool Introduction
This Wiki provides a technical description of the Verification Evidence and Resilient Design in Anticipation of Cybersecurity Threats (VERDICT) project which is part of the DARPA Cyber Assured Systems Engineering ([CASE](https://www.darpa.mil/program/cyber-assured-systems-engineering)) program. The VERDICT team is composed of researchers and engineers from General Electric Research (GRC), General Electric Aviation Systems (GEAS), and the University of Iowa (UI). The team is creating the VERDICT tool to generate Fault and Attack-Defense trees with quantified reliability and likelihood of successful attack metrics, prove behavioral models meet formal cyber properties, identify the need for and suggest placement of run time monitors, and generate cyber test cases. This Wiki is intended to help end users of the tool understand how to create models and run the tool. 

## 1.1) Overview
The Overall DARPA CASE Toolchain shown below is designed to enable System Engineers to analyze security along with other desired properties (e.g., safety, performance, cost, weight) at design time. 

![Figure 1: DARPA CASE Program](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/CASE-Program-Diagram.png)
 
The program has seven Technical Areas (TA). TA 6 are the System Providers. They provide the systems to analyze including requirements, models, and code. TA 5 are the System Integrators. They facilitate integration of all the tools into a tool-chain. TA 4 is focused on Explainable Formal Methods. They are developing technology and tools that enables system engineers to benefit from formal methods technology without being formal methods experts.  TA 3 supports Legacy Components such as binary and source code. TA 3 is working on tools that will extract models and properties from legacy code, so that it may be understood more clearly and reused. TA 2 is Design for Resiliency. The TA 2 performers are developing design tools to model, analyze and verify improvements in cyber-resiliency properties. The TA 1 performers are generating cyber-resiliency properties from the content provided to them by the TA 6 system providers.

## 1.2) Model Based Architecture Analysis & Synthesis (MBAAS)
The GE team is working on TA 2, Design for Resiliency. The GE VERDICT tool has two major functions. The first is the Model Based Architecture Synthesis (MBAS). The MBAS tool, takes in architecture models, mission, safety and cyber-resiliency requirements, then generates fault and attack-defense trees with resiliency metrics. The MBAS tool uses the fault and attack-defense tree information along with cybersecurity requirements and constraints as inputs to a synthesis function that in Phase 2 of the program will generate an architecture that meets predefined resiliency design constraints. The MBAS tool is built as an extension to a Fault Tree modeling and synthesis tool named [SOTERIA](https://github.com/ge-high-assurance/SOTERIA) that was developed previously for NASA. The MBAS tool enables the system engineer to model components, then synthesize architectures that meet both safety (based on fault tree analysis) and security (based on attack-defense tree analysis) design goals.   
 
## 1.3) Cyber Resiliency Verifier (CRV)
The second major function in the GE TA 2 Design for Resiliency project is the Cyber-Resiliency Verifier (CRV). The CRV takes in formal cyber-resiliency properties/requirements, architecture, and behavioral models - performs a formal analysis using an improved version of the Kind2 model checker developed at the University of Iowa, then returns design proof evidence, localized design errors, suggested run time monitors, and test cases. 

## 1.4) New Capabilities since the PI Meeting in August
The VERDICT 19.1 release includes the following new capabilities:
1. Support for additional component, connector, Cyber Attack and Cyber Defense Properties
2. Support for additional CAPEC threats and NIST-800-53 mitigations
3. Support for hierarchical AADL models
 
## 1.5) New Capability targeted for February PI Meeting
The VERDICT 20.0 reease planned for the PI Meeting in February 2020 intends to include the following new capabilities:
1. Support for additional AADL language elements
2. Update on integration of translator with the UTRC TA 4 team
 
# 2) VERDICT Analysis for Architectural Models
The VERDICT tool is implemented as a plug-in to the [OSATE](https://osate.org/) (Open Source AADL Tool Environment). The Tool Assessment #3 version of VERDICT is delivered with OSATE 2.6.0. This document provides an introduction to creating an AADL model for analysis with VERDICT. For more information on VERDICT Modeling see [VERDICT Modeling Tutorial 1](https://github.com/ge-high-assurance/VERDICT/wiki/VERDICT-Modeling-Tutorial) and [VERDICT Modeling Tutorial 2](https://github.com/ge-high-assurance/VERDICT/wiki/VERDICT-Modeling-Tutorial-II).

## 2.1) Creating Architectural Models
To create an AADL model ... 

## 2.2) Declaring VERDICT Properties
### 2.2.1) Cyber Attack Properties from TA 1
TA 1 and 2 teams collaborated to develop the following table of Cyber Attack Properties. The teams will use these properties in 2020 versions of the tool chain to communicate cyber requirements from TA 1 to TA 2. For example, the first Cyber Attack Property in the table is Configurations Attack. TA 1 will assign the Configuration Attack property to appropriate components and connections in the AADL model. If TA 1 associated the Configuration Attack property with the Mission Management application, TA 2 would interpret that as "The Mission Management application shall be resilient to Configuration Attack". 

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/TA1%20Cyber%20Attack%20Table.png)  

### 2.2.2) Component and Connection Properties
Component and connection properties are declared in the VERCICT_Properties.aadl file shown in the following figure. 

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/Component%20and%20Connection%20Properties.png)

### 2.2.3) Cyber Defense Properties

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/Cyber%20Defense%20Properties.png)

## 2.3) Cyber & Safety Requirements and Relations
### 2.3.1) VERDICT AADL Annex
### 2.3.2) Security Requirements & Relations 
### 2.3.3) Safety Requirements & Relations

## 2.4) VERDICT User Feedback
### 2.4.1) [CAPEC](https://capec.mitre.org/) Threats
### 2.4.2) Recommended Cyber Defense Mitigations ([NIST 800 - 53](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r4.pdf)) 
### 2.4.3) Attack-Defense Tree
### 2.4.4) Reliability Cut Set Feedback
### 2.4.5) Fault Tree 

## 2.5) User entered Cyber Defense Properties

# 3) VERDICT Analysis for Behavioral Model Analysis (Iowa)
## 3.1) Creating Behavioral Models
## 3.2) Defining Formal Properties
## 3.3) Options for Analysis
## 3.4) Analysis Feedback

# 4) Delivery Drone Example
## 4.1) The Architectural Model
## 4.2) Architectural Analysis 
### 4.2.1) Annotating the Delivery Drone AADL Model for Architectural Analysis
### 4.2.2) Performing Architectural Analysis
### 4.2.3) Reviewing the Architectural Analysis Results

## 4.3) Behavioral Analysis (Iowa)
### 4.3.1) Extending the Architectural Model with Behavior 
### 4.3.2) Performing Behavioral Analysis
### 4.3.3) Reviewing the Behavioral Analysis Results
 
## 4.4) Summary of Delivery Drone Example

# 5) Working with the Virtual Machine(VM)
## 5.1) Introduction
## 5.2) Download instructions
## 5.3) Moving models to and from the VM
1. Move the mouse to the folder icon in your VirtualBox window’s tray.

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/VM1.png)

2. Click the right mouse button on the folder icon, then click on the Shared Folder Settings when it pops up.

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/VM2.png)

3. Click on the green folder+ icon to add a new shared folder.

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/VM3.png)

4. Enter the new folder’s location in the Folder Path.  Click the OK button.

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/VM4.png)

5. Click the OK button to save the new Shared Folder setting.

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/VM5.png)

6. Now the folder icon in the VirtualBox window’s tray will have a blue color and if you mouse over it, it will pop up the name of the shared folder that is available to the VM.

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/VM6.png)

7. You still need to do one more step before the VM can use the shared folder.  Open a terminal window and run the following command: sudo mount -t vboxsf VMShare /mnt. 

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/VM7.png)

8. Now you can copy files between /mnt and /home/ubuntu as necessary.  If you need to remove or change the shared folder later, run the following command: sudo umount /mnt.

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/VM8.png)

# 6) Summary and Conclusions