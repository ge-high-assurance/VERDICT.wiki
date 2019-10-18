# Introduction to the VERDICT Tool 
This Wiki provides a technical description of the Verification Evidence and Resilient Design in Anticipation of Cybersecurity Threats (VERDICT) project which is part of the DARPA Cyber Assured Systems Engineering (CASE) program. The VERDICT team is composed of researchers and engineers from General Electric Research (GRC) and General Electric Aviation Systems (GEAS), and the University of Iowa. The team is creating the VERDICT tool to generate a Attack-Defense tree with quantifiable likelihood of successful attack metrics, prove behavioral models meet formal cyber properties, identify the need for and place run time monitors, and generate cyber test cases. This Wiki is intended to help end users of the tool understand how to create models and run the tool.

## Overview
The Overall DARPA CASE Toolchain is shown below is designed to enable System Engineers to analyze security along with other desired properties (e.g., safety, performance, cost, weight) at design time. 

![Figure 1: DARPA CASE Program](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/CASE-Program-Diagram.png)
 
The program has seven Technical Areas (TA). TA 6 are the System Providers. They provide the systems to analyze including requirements, models, and code. TA 5 are the Systems Integrators. They facilitate integration of all the tools into a tool-chain. TA 4 is focused on Explainable Formal Methods. They are developing technology and tools that enables system engineers to benefit from formal methods technology without being formal methods experts.  TA 3 supports Legacy Components such as binary and source code. TA 3 is working on tools that will extract models and properties from legacy code, so that it may be understood more clearly and reused. TA 2 is Design for Resiliency. The TA 2 performers are developing design tools to model, analyze and verify improvements in cyber-resiliency properties. The TA 1 performers are generating cyber-resiliency properties from the content provided to them by the TA 6 system providers.

## Model Based Architecture Analysis & Synthesis (MBAAS)
The GE team is working on TA 2, Design for Resiliency. The GE VERDICT tool has two major functions. The first is the Model Based Architecture Synthesis (MBAS). The MBAS tool, takes in architecture models, mission and cyber-resiliency requirements, then generates attack-defense trees with resiliency metrics. The MBAS tool uses the attack-defense tree information along with cybersecurity requirements and constraints as inputs to a synthesis function that in Phase 2 of the program will generate an architecture that meets predefined resiliency design constraints. The MBAS tool is built as an extension to a Fault Tree modeling and synthesis tool named [SOTERIA](https://github.com/ge-high-assurance/SOTERIA) that was developed previously for NASA. The MBAS tool enables the system engineer to model components, then synthesize architectures that meet both safety (based on fault tree analysis) and security (based on attack-defense tree analysis) design goals.   
 
## Cyber Resiliency Verifier (CRV)
The second major function in the GE TA 2 Design for Resiliency project is the Cyber-Resiliency Verifier (CRV). The CRV takes in cyber-resiliency properties/requirements, architecture, design and code models - performs a formal analysis using an improved version of the Kind2 model checker developed at the University of Iowa, then returns design proof evidence, localized design errors, suggested run time monitors, and test cases. 

# Model Based Architecture Analysis & Synthesis
This section of the document introduces the critical content required in the AADL model in order to use the VERDICT MBAS analysis capability. See [OpenAADL](http://www.openaadl.org/) for general modeling in AADL guidelines. The VERDICT analysis engine requires: 1) Properties, 2) Mission Requirements, and 3) Cyber Relations to be defined in the AADL model.
## Required elements and their placement
### Properties
VERDICT uses Properties associated with architectural components and connections to identify cyber vulnerabilities. Properties are defined by the system engineers in the AADL models. There are 3 Property types - 1 General Component and Connections, Cyber Attack and Cyber Defense. The following figure shows an example of properties declared in the VERDICT_Properties.aadl file.
![VERDICT Properties Declared](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/Properties.PNG)
General Component & Connection Properties are used to describe important aspects of a  
**All Properties MUST be declared in the VERDICT_Properties.aadl file before they are used.** 
As shown in the figure below, VERDICT Properties are applied in the component implementation section of the AADL model.
![Property Implementations](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/Propeerty_Implementations.PNG)

### Mission Requirements
VERDICT generates Attack-Defense Trees and calculates Likelihood of Successful Attack based on Mission Requirements. The Mission Requirements represent the top of the Attack-Defense Tree. The AD Tree shows all the attacks and defenses that impact the ability to successfully achieve the Mission Requirement. VERDICT calculates the Likelihood of Successful Attack that would prevent the Mission Requirement. 

As shown below, Mission Requirements are placed in the System declaration section of the AADL model. VERDICT created an AADL annex to capture Mission Requirements. The system engineer modeler includes a description of the Mission Requirement, the condition (connection impacted by CIA), and the severity. The figure below shows a Mission Requirement that impacts the Integrity of the system at a Hazardous level. The severity level is used by VERDICT as an acceptance criteria for the Likelihood of Successful Attack. 

![Mission Requirements](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/MissionRequirements.PNG)

### Cyber Relations
VERDICT requires the user to declare the Cyber Relations for each of the components in the AADL model. Cyber Relations represent the relationship of the input and output signals of a component. Cyber Relations are defined in the declaration section of the AADL model using the verdict annex. The figure below shows the the Cyber Relations for a Radio component. 
The comm_out integrity is impacted by the plan_in integrity, etc. VERDICT has a Wizard to automatically generate Cyber Relations and place them in the AADL model. 

![Cyber Relations](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/Cyber%20Relations.PNG)

Connections at the outer edges of the AADL need to be "terminated". The following figure shows how to capture Cyber Relations for connections at the outer edges of an AADL model to support VERDICT analysis.

## AADL Language Elements Currently Supported by VERDICT
At the time of the 2019 PI Meeting VERDICT 19.0 Release, the VERDICT tool supported a subset of the AADL language which is shown in the following list.

* system
* in data port
* out data port 

## Simple Delivery Drone Example
The VERDICT team created the Delivery Drone model to demonstrate the tool functionality. The figure below shows an AADL model diagram of a delivery drone that may be used to deliver packages to residential locations.

![Delivery Drone AADL Model Graphic](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/Delivery%20Drone%20AADL.PNG)

The Delivery Drone Model is available to download in a VM <link>

## Running the Model Based Architecture Analysis & Synthesis (MBAAS)
1. Select the Model and call the MBAS function from the VERDICT menu

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/Call%20MBAS.PNG)

2. Explore the Results
* Cyber Resiliency Metric (Likelihood of Successful Attack)
* Identified Cyber Threats ([CAPEC's](https://capec.mitre.org/))
* Recommended Cyber Defense Patterns ([NIST 800 - 53](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r4.pdf)) 

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/VERDICT%20Feedback%20-%20fail.PNG)

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/VERDICT%20Feedback%20Details%20-%20fail.PNG)

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/Defense%20Properties%20Impl%20Commented%20out.PNG)

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/Defense%20Properties%20Impl.PNG)

![](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/MBAS%20All%20Pass.PNG)

## VERDICT Annex

 
