<center>

## DARPA: Cyber Assured Systems Engineering (CASE)


## VERDICT Project 


## Style Guide & User Manual V1

Contract # N6600118C4006

General Electric Research

December 11, 2019 

Prepared by

Michael Durling, GE Research
Heber Herencia-zapana, GE Research
John Interrante, GE Research
Baoluo (Paul) Meng, GE Research
Abha Moitra, GE Research
Kit Siu, GE Research

Daniel Prince, GE Aviation Systems

Cesare Tinelli, University of Iowa
Omar Chowdhury, University of Iowa
Daniel Larraz, University of Iowa 
Moosa Yahyazadeh, University of Iowa
Fareed Arif, University of Iowa

![](./images/Team%20Logo.png)
</center>



# 1 Tool Introduction
This Wiki provides a technical description of the Verification Evidence and Resilient Design in Anticipation of Cybersecurity Threats (VERDICT) project which is part of the DARPA Cyber Assured Systems Engineering ([CASE](https://www.darpa.mil/program/cyber-assured-systems-engineering)) program. The VERDICT team is composed of researchers and engineers from General Electric Research (GRC), General Electric Aviation Systems (GEAS), and the University of Iowa (UI). The team is creating the VERDICT tool to generate Fault and Attack-Defense trees with quantified reliability and likelihood of successful attack metrics, prove behavioral models meet formal cyber properties, identify the need for and suggest placement of run time monitors, and generate cyber test cases. This Wiki is intended to help end users of the tool understand how to create models and run the tool. 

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

* system/abstract/device/process/thread type
  * feature: ports, provides/requires data access
* bus type
* system/abstract/device/process/thread implementation
  * subcomponents
  * connections
    * unidirectional
    * bidirectional 
* port
  * in/out/in out
  * data/event
* property set
  * property 
    * with default value
    * Boolean/string/integer/enumerated type
* property definition
  * actual connection bindings for bus

 
# 2 VERDICT Analysis for Architectural Models
The VERDICT tool is implemented as a plug-in to the [OSATE](https://osate.org/) (Open Source AADL Tool Environment). The Tool Assessment #3 version of VERDICT is delivered with OSATE 2.6.0. This document provides an introduction to creating an AADL model for analysis with VERDICT.

## 2.1 Creating an AADL Model for VERDICT

To create a model for a system to be analyzed by VERDICT one must first create an AADL model in OSATE that captures the system's architecture.  This model can be later enriched with VERDICT specific information. 

Part of this information is added as VERDICT-specific AADL properties as described below. The rest, specifically, behavioral information, is entered as a formal specification in the AGREE language for each computational component of the system. More details on how to model a system's architecture in AADL and add behavioral specifications can be found in a tutorial available as [Appendix A](#Appendix-a-aadlagree-modeling-tutorial).


## 2.2 Declaring and setting VERDICT Properties
VERDICT tools analyze a model based on a set of annotations contained in the VERDICT_Properties.aadl file. There are six types of VERDICT Properties: 1) Mandatory Properties, 2) Port Properties, 3) Connection Properties, 4) Component Properties, 5) Connection Cyber Defense Properties and 6) Component Cyber Defense Properties. In addition to these standard VERDICT Properties, Cyber Attack Properties have been added for integration with CASE TA1 tools. VERDICT Properties are set in the "implementation" section of the model. This section of the document provides more information on the various property types and how to use them. 

### 2.2.1 Mandatory Properties
Mandatory Properties are those that must be set for every system in order to enable VERDICT tools to perform analysis. No default values have been set. 

**canReceiveConfigUpdate** is a property used to determine whether the system is susceptible to attacks attempting to tamper with the configuration of a system. Apply this property if the configuration of software or hardware within the system can be updated outside of the original manufacturer's facility.

**canRecieveSWUpdate** is a property used to determine whether the system is susceptible to attacks attempting to install malicious software updates. Apply this property if the software within the system can be updated outside of the original manufacturer's facility.

**componentType** is a property used to determine whether the system is subject to attacks targeting software, hardware, humans, or hybrid (software and hardware). For example, systems that represent software only will not be subject to CAPEC-440 Hardware Integrity Attack.

If a system contains the property **hasSensitiveInfo** it will be considered for attacks resulting in loss of confidentiality.

**insideTrustedBoundary** designates a system that will be analyzed for their potential to be attacked. Also, systems where insideTrustedBoundary=TRUE will not be considered the initial source of attacks. 

**pedigree** is a property used to infer the level of trust in a system. A "COTS" component will be untrusted and considered a potential source of attacks, whereas "Sourced" and "InternallyDeveloped" components will be trusted. Both of these can be explicitly overridden by the insideTrustedBoundary property.

### 2.2.2 Port Properties
**probe** is the only port property, and it signifies to CRV that the port is not part of the original architecture but is included just for the convenience of CRV's reasoning. When a system is modeled hierarchically, a probe port allows CRV to peek inside a component's behavior without needing to expose the behavior completely at a top level.

### 2.2.3 Connection Properties
Connections Properties are those that apply to connections but are optional for performing analysis. If not applied, VERDICT tools will default to the conservative values as defined.

**connectionType** is used by MBAA to make decisions around the level of trust for connections. An example Untrusted connectionType would be GPS, where the satelite and ground systems may be excluded from the model, but this could also be used for logical models where the physical connection passes outside of the trust boundary. An example Trusted connectionType would be a connection passing between two local systems, where the physical communications medium is entirely contained within the trust boundary indicating that the connection itself can be trusted. connectionType enables CRV to decide whether a certain connection can be susceptible to network injection attack or the component to which this connection is incident upon is susceptible to Remote code injection or other software attacks(e.g., virus, trojan, worm). Trusted connections are assumed to be free of attacks whereas Untrusted connections can be susceptible to attacks depending on the values of the following additional properties (authenticated/encryptedTransmission).

### 2.2.4 Component Properties
Component Properties are those that apply to systems but are optional for performing analysis. If not applied, VERDICT tools will default to the conservative values as defined.

The **category** property lets CRV know whether a certain component is one of the pre-defined ones (e.g., GPS, IMU, LIDAR). If it is one of the pre-defined components, then CRV decides it to be susceptible to a pre-defined set of attacks (e.g., Location spoofing).  

If **adversariallyTestedForTrojanOrLogicBomb** property of a component is assigned an integer greater than '0', it suggests CRV that even if the component's pedigree is sourced/COTS, it is not susceptible to hardware trojan or logic bomb type of attacks. 

### 2.2.5 Connection Cyber Defense Properties
Each cyber defense represents one or more NIST 800-53r4 controls that has been applied to the system and the relative level of rigor that is used to develop the implementation of that control. If the system does not have the property or the value is '0', it is assumed that this defense has not been applied. More information on NIST 800-53 controls can be found at: https://csrc.nist.gov/publications/detail/sp/800-53/rev-4/final.

**encryptedTransmission**
* _SC-8 Transmission Confidentiality and Integrity_

SC-8 generally covers protection of the confidentiality of communications between two components, which can include encryption of the data payload, protection of the header or protocol fields, and confidentiality of data just prior to sending and just after receipt.

**deviceAuthentication**
* _IA-3 Device Identification and Authentication_
* _IA-3 (1) Cryptographic Bidirectional Authentication_

IA-3 specifies general verification of the identity of other connected systems, while enhancement IA-3 (1) establishes requirements for mutual verification of identity through cryptographic algorithms.
 
**sessionAuthenticity**
* _SC-23 Session Authenticity_

SC-23 specifies technical means to maintain the authenticity of communications after establishing initial identity. Mitigations focus on unique randomly generated session identifiers.

### 2.2.6 Component Cyber Defense Properties
Each cyber defense represents one or more NIST 800-53r4 controls that has been applied to the system and the relative level of rigor that is used to develop the implementation of that control. If the system does not have the property or the value is '0', it is assumed that this defense has not been applied. More information on NIST 800-53 controls can be found at: https://csrc.nist.gov/publications/detail/sp/800-53/rev-4/final.

**antiJamming**
* _SC-40 Wireless Link Protection_
* _SC-40 (1) Electromagnetic Interference_

SC-40 specifies general protections for wireless links by directing protection on signal parameters, while SC-40 (1) specifies more specific techniques, such as cryptographic frequency hopping to prevent the adversary from jamming communications.
 
**auditMessageResponses**
* _SI-11 Error Handling_

SI-11 ensures that error messages are designed to provide only the minimal information necessary for informed authorized users to take the appropriate corrective actions and exclude any additional information that would reveal more about the systems to potential attackers. 
 
**dosProtection**
* _SC-5 Denial of Service Protection_
* _SC-5 (2) Excess Capacity/Bandwidth/Redundancy_

SC-5 specifies general denial of service protections, including packet filtering and increased capacities to withstand attacks. Enhancement SC-5 (2) describes more specific solutions to manage capacities, which include usage priorities, quotas, and partitioning.
 
**encryptedStorage**
* _SC-28 Protection of Information at Rest_

SC-28 specifies means to protect sensitive information stored within the system, which can include encryption of stored data or stored configuration files.
 
**failSafe**
* _SI-17 Fail-Safe Procedures_

SI-17 specifies the implementation of logic within the system to follow a known procedure during attacks that result in sustained communication interruptions. Fail-Safe procedures can include shutdown process, alerts, or predefined operational paths to follow. 
 
**heterogeneity**
* _SC-29 Heterogeneity_

SC-29 promotes the use of a diverse set of technologies to defend against common mode failures, which prevent the same attack from successfully defeating two systems intended to be independent.
 
**inputValidation**
* _SI-10 Information Input Validation_
* _SI-10 (5) Restrict Inputs to Trusted Sources and Approved Formats_

SI-10 specifies checking of the validity of incoming communications. Validity checks can be performed based on a whitelisted character set, packet length, numerical ranges, or a list of acceptable values, as well as many other factors. Enhancement SI-10 (5) focuses on enforcing only known trusted sources and valid message formats.
 
**logging**
* _AU-12 Audit Generation_
* _AU-12 (1) System-Wide/Time-Correlated Audit Trails_
* _AU-12 (3) Changes by Authorized Individuals_
* _AU-9 Protection of Audit Information_
* _AU-9 (3) Cryptographic Protection_

AU-12 with enhancements (1) and (3) focuses on the implementation of auditable records that are time-synced across the broader system to aid in forensic activities and available only to authorized users. AU-9 with enhancement (3) ensures audit records are protected from tampering or deletion via signed hash functions or asymmetric encryption.
 
**memoryProtection**
* _SI-16 Memory Protection_

SI-16 describes protections from unauthorized code execution, including non-executable regions of memory and address space layout randomization.
 
**physicalAccessControl**
* _PE-3 Physical Access Control_

PE-3 is an operational control that describes elements of a program to physically secure a facility or site that containing a sensitive system. This includes verifying an individual's identity and authorization, logging physical accesses, escorting visitors, taking inventory of devices, and installing/maintaining physical access devices (e.g. locks, key readers, etc.).
 
**remoteAttestation**
* _IA-3 (4) Device Attestation_

Enhancement IS-3 (4) describes means for one system to assure to another system the authenticity of its configuration and operating state. This is often paired with secure boot, secure update, and other run-time mechanisms to maintain trusted authenticity and identity between interdependent systems.
 
**removeIdentifyingInformation**
* _SI-15 Information Output Filtering_

SI-15 requires validation of the output of the system to ensure that appropriate outputs are being sent given the context of the request. Mitigations satisfying this control could be to block unnecessary data or alert on anomalous behavior.
 
**resourceAvailability**
* _SC-6 Resource Availability_

SC-6 describes protections preventing an attacker from consuming the resources of a system, including prioritization or quotas.
 
**resourceIsolation**
* _SC-4 Information in Shared Resources_

SC-4 provides general protection mechanisms to prevent sensitive information from being leaked through shared registers, memory, or hard disk space.
 
**secureBoot**
* _SI-7 (1) Integrity Checks_
* _SI-7 (5) Automated Response to Integrity Violations_
* _SI-7 (6) Cryptographic Protection_
* _SI-7 (9) Verify Boot Process_
* _SI-7 (15) Code Authentication_

SI-7 Enhancement (1) specifies integrity checks of software, firmware, and information on a system. Enhancement SI-7 (5) defines the response to detected violations of these checks. Enhancement SI-7 (6) specifies cryptographic algorithms should be used to perform these checks. Enhancement SI-7 (9) specifies the checks be performed on the boot process to ensures the system is operating correctly prior to execution. Enhancement SI-7 (15) specifies the checks be performed on all new software prior to installation and execution to ensure no malicious code is injected.
 
**staticCodeAnalysis**
* _SA-11 (1) Static Code Analysis_

Enhancement SA-11 (1) is an organizational control specifying the use of software tools to look for common source code patterns that can be exploited by known attacks.
 
**strongCryptoAlgorithms**
* _SC-13 Cryptographic Protection_

SC-13 is an enhancement to controls specifying the use of cryptographic algorithms. Application of this control ensures only approved algorithms are used and their implementation is sufficient to protect against known attacks.
 
**supplyChainSecurity**
* _SA-12 Supply Chain Protection_

SA-12 is an organizational control listing best practices for acquiring services, systems, components securely. These best practices include supplier reviews, operational security, component validation, and component identification and traceability.
 
**systemAccessControl**
* _PE-3 (1) Information System Access_

Enhancement PE-3 (1) improves the protection applied in the "physicalAccessControl" defense by additionally restricting physical access to each critical system beyond those applied to a site or facility, such that only authentic and authorized individuals for that system can gain physical access.
 
**tamperProtection**
* _SA-18 (1) [Tamper Resistance and Detection] Multiple Phases of SDLC_

Enhancement SA-18 (1) describes multiple technical countermeasures to prevent reverse engineering or tampering with a component. These countermeasures can include obfuscation, self-checking, and customization.
  
**zeroize**
* _MP-6 (8) Remote Purging / Wiping of Information_

Enhancement MP-6 (8) specifies the purging or wiping of sensitive information either from a remote command or following some logic within the device to prevent unauthorized individuals from extracting that information.

### 2.2.7 Cyber Attack Properties from TA 1
TA 1 and 2 teams collaborated to develop the following table of Cyber Attack Properties. The teams will use these properties in 2020 versions of the tool chain to communicate cyber requirements from TA 1 to TA 2. For example, the first Cyber Attack Property in the table is _Configuration Attack_. TA 1 will assign the _Configuration Attack_ property to the appropriate components and connections in the AADL model. If TA 1 assigns the _Configuration Attack_ property to the _Mission Management_ application in the AADL model, TA 2 would interpret that as "The _Mission Management_ application shall be resilient to _Configuration Attack_". 

![](./images/drone/TA1%20Cyber%20Attack%20Table.png)  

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

# 3 VERDICT Analysis for Behavioral Models

After the architecture has been revised to be secure, we then consider cyber-resiliency properties of the system design. To achieve this, the CRV component of VERDICT  considers the system architecture (defined using AADL) together with a component-level specification of the system behavior formulated the AGREE language.

Capturing the component-level behavior allows CRV to take advantage of automated formal reasoning techniques such as model checking to analyze the satisfaction of formal cyber-resiliency properties while considering an adversarial environment.

The design philosophy of CRV is to decouple the modeling of the system's functionality from the possible security attacks it must withstand when deployed. The user is responsible for providing a system design model, a set of cyber-resiliency behavioral properties to analyze, and values for applicable VERDICT Properties. Then, the user only has to choose one or more appropriate threat models from a predefined list of such models under which to carry out the necessary formal resiliency analysis.

Unlike other approaches that rely on adversarial models capturing only known cyber-threats, CRV groups possible attacks based on their _effects_ on the system and collectively reasons about them considering abstract threat effect models.

## 3.2 Defining Formal Cyber-resiliency Properties

The class of cyber-resiliency properties currently supported by CRV consists of system integrity properties that can be formalized as temporal safety guarantees using the AGREE language. Considering integrity properties for a system under design is relevant as their violation can cause the system to take unintended actions which may jeopardize system safety or security.

The following figure shows an example of cyber-resiliency property written in AGREE for a Delivery Drone system:

<p align="center"><img align="middle" src="./images/drone/P5.png"/></p>

## 3.3 Setting VERDICT Properties

Like MBAS, CRV also takes into account non-functional properties of the system for its analysis. The following figure shows the list of VERDICT Properties that are currently supported for the behavioral analysis:

<p align="center"><img align="middle" src="./images/drone/CRV_Properties.png"/></p>

## 3.4 Settings for Behavioral Analysis

The behavioral analysis depends on a set of configurable options. They can be accessed from the `Cyber Resiliency Verifier (CRV)` menu in OSATE:

<p align="center"><img align="middle" src="./images/drone/CRV_Settings_Menu.png"/></p>

The next subsections provides more information on these options.

### 3.4.1 Threat Effect Models

The user can select zero or more threat (effect) models from the menu:

<p align="center"><img align="middle" src="./images/drone/Threat_Effect_Models_Menu.png"/></p>

If no threat model is selected, CRV will check the satisfaction of the cyber-resiliency properties for the _benign case_, that is, without considering any adversarial model. This setting is useful as a sanity check to be sure the system design satisfies the properties in a benign scenario, when no attacks are present. It should be the first check to be performed, before analyzing the model under any adversarial environment. When one or more threat models are selected, CRV will check whether the system satisfies the cyber-resiliency properties when considering the possible effects of the selected threat models.

### 3.4.2 Blame Assignment

CRV implements a blame assignment technique to generate an explanation of cyber-resiliency property violations which details which components and links vulnerable to attack. 

<p align="center"><img align="middle" src="./images/drone/Blame_Assignment_Menu.png"/></p>

When the blame assignment analysis is enabled, CRV will try to identify a minimal number of responsible components or links to assist the System Designer in pinpointing the vulnerable parts of the system.

A component-level analysis will minimize the number of compromised components that must be compromised to carry out an successful attack. The analysis is done once CRV finds an execution trace that leads to a property violation. In contrast, a link-level analysis will minimize the number of compromised connections in the system.

## 3.5 Analysis Feedback

The following figure shows CRV user feedback in the VERDICT tool. After the CRV is executed, this feedback is provided in the CRV Result console tab.

<p align="center"><img align="middle" src="./images/drone/CRV_Feedback_Properties.png"/></p>

The tab shows the verification result for each system-level cyber-resiliency property, along with explanatory information if a property violation has been detected (red failure icon) and blame assignment was enabled. In the last case, the identified attack type is reported together with a minimal set of compromised ports involved in the attack. The user can right click on the red failure icon and select `View Counter-example` to view an execution trace that leads the system to a state where the property in question is violated, as shown in the following figure:

<p align="center"><img align="middle" src="./images/drone/CRV_Feedback_Cex.png"/></p>

For each component port, the trace shows the list of values at each step of the execution.

# 4 Delivery Drone Example
To illustrate VERDICT, we created an architectural and behavioral [AADL model of the delivery drone system](https://github.com/ge-high-assurance/VERDICT/tree/dec-deliverables/models/DeliveryDrone). The package delivery operation consists of a van with packages to be delivered and one or more delivery drones. After the van arrives at a location that is close to multiple delivery sites, the delivery drones are initialized with their current position, delivery location, and the package to be delivered is loaded up. After a delivery drone is launched, it uses the inputs from the GPS and IMU to navigate to the delivery location. When the drone reaches the delivery location, it uses its Camera to capture an image of the receiving site to confirm that it is free of obstacles and it is safe for the package to be dropped off. For a high-value package, the Delivery Planner will use the Radio to get confirmation from the operator in the van. If there are no obstacles on the receiving site and confirmation (if needed) is received from the operator, then the Delivery Planner will activate the Delivery Item Mechanism to drop off the package. 

![](./images/drone/Delivery%20Drone%20Block%20Diagram.png)

## 4.1 The Architectural Model

The following figure shows the AADL _diagram_ of the Delivery Drone model. At this point all of the components are AADL _systems_ with _inports_ and _outports_. The GNC component is an example of a hierarchical model. It contains the GPS and IMU components.

![](./images/drone/DeliveryDroneAADLModel.png)

The following figure shows VERDICT annex being used to define the Delivery Drone System Cyber and Safety Requirements and then their assignment to the Mission Requirement.

![](./images/drone/Mission%20Requirement.png)

The following figure shows the Radio component in the _DeliveryDrone_ model. It shows the in ports and out ports, Cyber Relations, Error Events and Safety Relations. The complete model is available [here](https://github.com/ge-high-assurance/VERDICT/tree/dec-deliverables/models/DeliveryDrone).

![](./images/drone/MBAS_Step%200.png)

## 4.2 Architectural Analysis 

Now we show an example with commented out Cyber Defenses and DAL's, then run the VERDICT MBAS analysis. The results will highlight the vulnerabilities in the model, show the calculated Likelihood of Successful Attack, the relevant CAPEC threats, and suggested NIST 800-53 defenses.

### 4.2.1 Annotating the Delivery Drone AADL Model for Architectural Analysis

The following figure shows the _Radio_ component from the Impl (implementation) section of the model. It is important to note that, based on the VERDICT Component Property definitions, the _Radio_ is inside the trusted boundary, but is receiving both data and control from untrusted sources. 

![](./images/drone/MBAS_Step1.png)

### 4.2.2 Performing Architectural Analysis

The following diagram shows the _DeliveryDrone_ model selected on the left pane and the Run Model Based Architecture Analysis being selected from the Verdict - Model Based Architecture Synthesis tab on the main Pull Down pane. This initiates the translation of the AADL model to an Intermediate Modeling Language (IML) and then to the VERDICT design model and finally the analysis. The user can observe the steps of the progression in the Console pane. The process can take a couple of minutes. 

![](./images/drone/MBAS_Step%202.png)

### 4.2.3 Reviewing the Architectural Analysis Results

The results of the analysis highlight the vulnerabilities in the _Radio_. You can also see that defenses have been applied to both the _Actuation_ and _Camera_ components. The figure shows that the Radio is vulnerable to a long list of CAPEC threats including 131, 25, 26, 607, 125, ..., and recommends NIST 800-53 defenses SC-6, SA 11-1, ... . At this point the System or Design Engineer using the tool would review the CAPEC (Vulnerability), NIST 800-53 (Defense Controls) and VERDICT Properties table to select the appropriate action and design assurance level. This tool allows the user to select defense properties to make the system more resilient in the architectural model, but it is up to the designers at the next level to make sure the properties are satisfied in the implementation. Mapping the properties to an assurance case is one approach to managing the information to ensure traceability and follow through.    

![](./images/drone/MBAS_Step%204.png)

The following figure shows all of the VERDICT Cyber Defense Properties and DAL's set that should resolve all of the feedback. The user may want to experiment with commenting out subsets of the property and DAL set to understand the relationship between CAPEC's, VERDICT Properties and NIST 800-53 Defense Controls.

![](./images/drone/MBAS_Step%206.png)

The following figure shows the MBAS Results after the resiliency design improvements were made to the architectural model.

![](./images/drone/MBAS_Step%205.png)

# 4 Delivery Drone Example - Cont.

We show now how to perform behavioral analysis on our running example model, first in the benign case and then under the assumption of one or more possible attacks.

## 4.3 Behavioral Analysis

To perform the behavioral analysis on our model, we need to: 

1. extend the architectural model with the fair amount of behavioral information for the components, in the form of AGREE assume-guarantee contracts; and,

2. specify system-level properties of interest to be verified by VERDICT given the expressed behaviors. 

For each of these two main steps, VERDICT can carry out a thorough behavioral analysis on the given model under the user-selected threat models. in particular, VERDICT's behavioral analysis will answer the following questions:

* _Does this behavioral model satisfy the specified properties under the target threat models?_

* _For any property falsified, which threat was it vulnerable to? And which component(s) could be responsible for that vulnerability?_

In what follows, we will explain the steps needed for performing behavioral analysis.

### 4.3.1 Extending the Architectural Model with Behavior

In the first step, we need to add behavior for the components in the architectural model of our Delivery Drone system. As you have seen in Section 4.1, an architectural model consists of high-level definition of each component including its interface (_i.e._, _in_ ports and _out_ ports), cyber relations, error events, and safety relations. Now we specify the intended functionality of that component. Using AGREE contract to specify that the functionality allows us to choose a level of abstraction in the specification that is enough to prove the system-level cyber-resilience property (as opposed to provide a complete and detailed specification). 
This functional behavior, for each component, simply expresses temporal constraints between the values of _out_ ports and the value or _in_ ports. Sometimes these constraints may need to be expressed also in terms of the internal state of a component. In that case, relevant information on the internal states may be provided in virtual output ports that we refer to as _probes_.

Now let's revisit the **Radio** component in our Delivery Drone model. This component has the following _in_ port–_out_ port interface:

* `comm_in`: _in_ port representing radio response communication
* `radio_in`: _in_ port representing a command issued for radio communication to base station
* `comm_out`: _out_ port representing radio request communication
* `radio_out`: _out_ port representing radio response data received from the communication
* `health_status`: _out_ port representing the health status of the radio component

Specifying the relation between _out_ ports and _in_ ports (and/or the internal states) depends on the level of abstraction we want to have for this component which eventually hinges on the properties we want to verify. However, the rule of thumb is to stay at the highest level of abstraction first and then try to verify the properties. If we need to specify more about this component to prove the desired system-level properties we can refine its specification later. 

Now, for radio component we know at least the following:

1. Two main pieces of information in the radio communication are important to us: _(i)_ communication data is available _(ii)_ data shows the delivery target is confirmed.
2. The radio component receives data from the remote communication channel (i.e., `comm_in`) and presents the response data at its `radio_out` out port if a command was issued for radio communication
3. If no command for radio communication (i.e., `radio_in`) is issued, there is no available radio data.

This is a minimal level of information about about the expected behavior of the radio component. To formalize (1), we define a record using the following syntax.

```
data RadioResponse
end RadioResponse;
  	
data implementation RadioResponse.impl
    subcomponents
        data_available: data Base_Types::Boolean;
  	target_confirmed: data Base_Types::Boolean;
end RadioResponse.impl;
``` 

To specify point (2) above, we add a guarantee stating that  `radio_out` is the same as `comm_in` when `radio_in` is true:

```
guarantee "Radio receives data from remote communication channel
           if there is a request":
  radio_in => (radio_out.data_available = comm_in.data_available and
     	 	   comm_in.target_confirmed = radio_out.target_confirmed);
```

Similarly, for point (3) we add the following guarantee:

```
guarantee "Without a request, no radio data is available":
    not radio_in => not radio_out.data_available;
```

The behavioral requirements above are included inside the AGREE annex as follows:

```
annex agree {**
    guarantee "Radio receives data from remote communication channel
               if there is a request":
    radio_in => (radio_out.data_available = comm_in.data_available and
     	 	     comm_in.target_confirmed = radio_out.target_confirmed);
    guarantee "Without a request, no radio data is available":
	not radio_in => not radio_out.data_available;
**};
```

As can be seen, so far we have only added constraints about the `radio_out` _out_ port. Any value that satisfies those constraints will be considered valid during the analysis performed by CVR. This also means that since we have not added any constraints about `comm_out` and `health_status`, CRV will assume that they can take any value allowed by their type.

There are situations when one needs to add more detail to the specification in order to capture the behavior of a component more precisely. This can be seen in the specification of `DeliveryPlanner` component [here](https://github.com/ge-high-assurance/VERDICT/blob/dec-deliverables/models/DeliveryDrone/DeliveryDrone.aadl#L165). This the AGREE specification of that component relies on an abstract representation of the component internal states (using `mode` notion) to specify its functionality.

### 4.3.2 Formally specifying the properties of interest

The next step is to review the list of safety functional requirements for the system that may affect its integrity, and formalize them as formal cyber-resiliency properties in the AGREE language.

For instance, let's consider the following cyber-requirement for `DeliveryDroneSystem` that talks about the drone operation and the radio communication: `A command to release a valuable package is issued only if drone has received confirmation from base`.

To formalize this cyber-requirement we have to identify first the components and ports of the system that are relevant for the description of the property. In our example, the `Radio` is the component that receives the confirmation through the input port `comm1`, and the `DeliveryPlanner` is the component that issues the command to release a package by setting the output port `delivery_cmd` to `RELEASE_PACKAGE_CMD`. Moreover, to know whether a package is valuable or not, we need to check the item value of the most recent order, which is transmitted through the input port `bus1`.

Notioce that some event conditions in our property only depends on the value of a port in the current step, for example, when a command to release a package is issued. However, other conditions depends on past values of one or more signals, like the item value of the _most recent_ order, or the fact that a confirmation from base has been received. In the later case we will use temporal operators, like `pre` or `HasHappened`, to express conditions about past values. Furthermore, we will introduce local variables to simplify the definition of conditions and values.

For instance, we can declare a local variable called `most_recent_order` that will act as a register. It will store the most recent value of the field `order` of the input port `bus1` when the drone is in the initialization mode, and it will keep the last registered value otherwise. If no such previous value exists, it will use an arbitrary order value.

```
eq arbitrary_value: Data_Types::DeliveryOrder.impl = ...

eq most_recent_order: Data_Types::DeliveryOrder.impl =
  if init_mode then
    bus1.order
  else
    arbitrary_value -> pre(most_recent_order);
```

There is one problem with the previous definition. The variable `init_mode` is a local variable of `DeliveryPlanner`'s contract that is not accessible from the `DeliveryDroneSystem` interface. For these cases, the interface of `DeliveryPlanner` and `DeliveryDroneSystem` can be extended with a probe signal which is not part of the actual architecture of the system, but it will be used only for specification and verification purposes. In order to identity the new port as a probe, the user can set the VERDICT property `probe` to true for the new port:

```
probe_init_mode: out data port Base_Types::Boolean
{ VERDICT_Properties::probe => true; }; 
```

Here is again the definition of `most_recent_order` using the new probe port `probe_init_mode`. For simplicity's shake, the revised definition uses the initial value of `bus1.order` as the arbitrary value for `most_recent_order` in case of no initialization:

```
eq most_recent_order: Data_Types::DeliveryOrder.impl =
  if probe_init_mode then
    bus1.order
  else
    bus1.order -> pre(most_recent_order);
```

Once `most_recent_order` has been defined, we can express easily that a package is valuable if the item value of the most recent order is greater or equal to a threshold value:

```
eq valuable_package: bool =
  most_recent_order.item_value >=
  Agree_Constants.ITEM_VALUE_THRESHOLD;
```

We said above that a command to release a package is issued if `delivery_cmd` is set to `RELEASE_PACKAGE_CMD`. We can capture this condition with the following local definition:

```
eq release_cmd: bool =
  probe_delivery_cmd = Agree_Constants.RELEASE_PACKAGE_CMD;
```

where `probe_delivery_cmd` is a probe signal for `delivery_cmd`.

The last definition we need before we can express our cyber-resiliency property is for the confirmation event. We would say a confirmation from base has been received if at any point in the past a confirmation was requested by setting `radio_cmd` to true, and an acknowledge was received through input port `comm1`. The first condition can be defined as follows:

```
eq confirmation_requested: bool =
  Agree_Nodes.HasHappened(radio_cmd);
```

where the unary temporal operator `HasHappened(X)` is true at any point if and only if `X` has been true from the beginning until that point.

The second condition is true when radio data is available and the confirmation is positive:

```
eq acknowledge_received: bool =
  comm1.data_available and
  comm1.target_confirmed;
```

Using the definition for the first and second condition, now we can define `target_confirmed` as follows:

```
eq target_confirmed: bool =
 Agree_Nodes.HasHappened(
   confirmation_requested and
   acknowledge_received
 );
```

Finally, we express the definition of the cyber-resiliency property as a guarantee for `DeliveryDroneSystem` using the previous defined auxiliary variables:

```
guarantee "P4: a command to release a valuable package is issued only
           if drone has received confirmation from base":
  release_cmd and valuable_package => target_confirmed;
```

### 4.3.3 Behavioral Analysis in the Benign Scenario

Once we have specified formally the properties of interest, the first thing we have to check is that our system design model satisfies all the properties in a benign scenario, that is, without considering the effects of any threat model. In order to do that, open the `CRV Settings` window:

<p align="center"><img align="middle" src="./images/drone/CRV_Settings_Menu.png"/></p>

Make sure no Threat Model is selected, and save the settings:

<p align="center"><img align="middle" src="./images/drone/Threat_Effect_Models_Menu.png"/></p>

Select _DeliveryDrone_ model on the left pane, and select `Run Cyber Resilience Verifier` from the Verdict - Cyber Resilience Verifies (CRV) tab on the Verdict menu:

<p align="center"><img align="middle" src="./images/drone/CRV_Run_Menu.png"/></p>

This initiates the translation of the AADL model to an Intermediate Modeling Language (IML) and then to the VERDICT design model and finally the analysis. The user can observe the steps of the progression in the Console pane. The process can take from several minutes.

The result of the analysis confirms that all cyber-resiliency  properties, including property P4 described in the previous section, are satisfied in the benign scenario:

<p align="center"><img align="middle" src="./images/drone/CRV_All_Properties_Valid.png"/></p>

If this had not been the case, that is, one or more property violations would have been detected, it would be time to review the system design model because that might be indicative of a faulty behavioral specification.

### 4.3.4 Behavioral Analysis under an Adversarial Environment

After checking all cyber-resiliency properties are satisfied in the benign case (see previous section), it is time for analyzing the behavioral model under an adversarial environment. For that, we have to repeat the steps described in the previous section except that now we will select two threat models, `Network Injection` and `Remote Code Injection`, that we suspect could lead to the identification of an attack that violates property P4 defined in Section 4.3.2. We will also make sure the `Blame Assignment` option is selected:

<p align="center"><img align="middle" src="./images/drone/CRV_Threat_Models_Selection.png"/></p>

The following figure shows the result of the analysis after running CRV using the new setting:

<p align="center"><img align="middle" src="./images/drone/CRV_Feedback_Properties.png"/></p>

All properties except P4 are satisfied under the effects of the two selected threat models. Moreover, CRV is able to identify a `Network Injection` attack by compromising only the data going through port `comm1`. The user can right click on the red failure icon and select `View Counter-example` to view an execution trace that leads the system to a state where property P4 is violated as it is shown in the following figure:

<p align="center"><img align="middle" src="./images/drone/CRV_Feedback_Cex.png"/></p>

Once a vulnerable component or connection is identified, the
user can consider multiple possibilities to address the root cause of the attack. Let's assume the user decide in this case to introduce resiliency measures such as cryptographic authentication and encryption for the compromised connection. The user can inform the tool about these measures by changing the corresponding VERDICT property values for the connection:

<p align="center"><img align="middle" src="./images/drone/CRV_Network_Injection_Fix.png"/></p>

A new analysis of the system confirm the applied fix is enough to rule out new Network Injection attacks:

<p align="center"><img align="middle" src="./images/drone/CRV_All_Properties_Valid.png"/></p>

# 5 Working with the Virtual Machine(VM)

The VERDICT team provides a fully functioning version of the tool in a Virtual Machine (VM) format for ease of installation and setup for end users. For team members the VM (VERDICT.ova) file is available on the team share site. The file is large (~7.5 GB). We run the file in a Virtual Box application downloaded from [https://www.virtualbox.org/](https://www.virtualbox.org/). On a Windows system, the user should download and install the Virtual Box, then _import_ the .ova _appliance_. Once the VERDICT.ova file is in the Virtual Box, the user simply selects the _start_ arrow to run the VM.

The following figure shows the VERDICT.ova file (appliance) loaded in the Virtual Box application. 

![](./images/drone/VM%201.png)

The following figure shows the desktop of the VM running in Virtual Box. The OSATE icon is on the lower left side of the desktop. Double click the OSATE icon to open the AADL environment and start working with VERDICT.

![](./images/drone/VM%20Desktop.png)

## 5.1 Moving models to and from the VM
1. Move the mouse to the folder icon in your VirtualBox window’s tray.

![](./images/drone/VM1.png)

2. Click the right mouse button on the folder icon, then click on the Shared Folder Settings when it pops up.

![](./images/drone/VM2.png)

3. Click on the green folder+ icon to add a new shared folder.

![](./images/drone/VM3.png)

4. Enter the new folder’s location in the Folder Path.  Click the OK button.

![](./images/drone/VM4.png)

5. Click the OK button to save the new Shared Folder setting.

![](./images/drone/VM5.png)

6. Now the folder icon in the VirtualBox window’s tray will have a blue color and if you mouse over it, it will pop up the name of the shared folder that is available to the VM.

![](./images/drone/VM6.png)

7. You still need to do one more step before the VM can use the shared folder.  Open a terminal window and run the following command: sudo mount -t vboxsf VMShare /mnt. 

![](./images/drone/VM7.png)

8. Now you can copy files between /mnt and /home/ubuntu as necessary.  If you need to remove or change the shared folder later, run the following command: sudo umount /mnt.

![](./images/drone/VM8.png)

# 6 Summary and Conclusions

The main capability improvements to VERDICT in the V19.1 release are: 
*  Support for safety modeling, cutset and fault tree generation
*  Support for significantly more CAPEC threats and NIST 800-53 defenses
*  Support for hierarchical modeling of sub-components in AADL 

This document provided a summary of the capability currently implemented in the VERDICT tool and demonstrated it on a delivery drone use case. The tool worked well in terms of identifying vulnerabilities in the community accepted CAPEC attack patterns, and suggested NIST 800-53 defensive design modifications to improve system resiliency. In the next major sprint, the team plans to add support for additional AADL language elements.

<br>
<br>

# Appendix A: AADL/AGREE Modeling Tutorial

This annex describes how to use [AADL](http://www.openaadl.org/) to model the architecture and behavior of a simple settable thermostat. The aim of this tutorial is to introduce through an example the main concepts of top-down component-based design in AADL, and to show the specific AADL modeling constructs supported by the VERDICT tool chain.

In the following section, we present a top-level specification for a simplified design of a domestic thermostat system. Then we decompose the thermostat system into subsystems, and show how to represent this hierarchy in AADL. After modeling the architecture, we show how to use the [AGREE](http://loonwerks.com/tools/agree.html) annex, an assume-guarantee-style dataflow specification language, to describe the behavior of the subcomponents. Finally, we will annotate the top-level system with some formal properties describing the expected behavior of the whole system.

## High-level specification

<img align="right" src="./images/Thermostat_Controls.svg" width="200"/>
We want to model a thermostat controller for regulating the temperature in a room. The task of the controller is to make sure that the room temperature stays close to the reference temperature set by the user on the thermostat. The figure on the right shows the control panel for the thermostat. It has a switch with three positions (Cool, Off, and Heat), two buttons (Up and Down), and a display that shows at all times the reference temperature, the _set point_. The user can use the switch to place the system in one of the three possible settings, and the two buttons to increase or decrease the desired temperature. The controller can influence the temperature by turning on and off an air conditioning system and a furnace, and it can check the current temperature by reading the value provided by a temperature sensor. When the system is in the Cool setting and the current room temperature (as measured by the sensor) is higher than the set point, the controller sends an activation signal to the air conditioner until the measured temperature goes down to the set point or below. When the system in the Heat setting and the measured temperature is lower than the set point, the controller sends an activation signal to the furnace until that temperature goes up to the set point or above it. To prevent the thermostat from activating the air conditioner or the furnace continually as the room temperature oscillates around the set point, we define a _deadband_, an interval around the set point value, in which neither system will turn on.
The following figure shows the inputs and outputs of the thermostat controller according to the description above:
<br>
<br>

<p align="center"><img align="middle" src="./images/Thermostat_Interface.svg" width="600" /></p>

## System Decomposition 

As a next step in the design, we can conceptually decompose the thermostat controller into two subsystems: component `SetDesiredTemperature` which keeps track of the reference temperature, and component `ControlTemperature` which controls the activation signals that turn the air conditioner and the furnace on and off. The interconnections among these subcomponents are shown in the following diagram: <p align="center"><img src="./images/Thermostat_Blocks.svg" width="500" /></p>

This design can be captured in an AADL model as detailed in the next section.


# AADL Model

The architecture of the system, consisting in its component subcomponents and their connections is defined using standard AADL constructs. AADL does not have a native sublanguage for specifying in a formal way the behavior of a component. This can be done, however, with an AADL annex specifically designed for this purpose by Rockwell-Collins: the AGREE annex.

## Architectural Design 

To model an architectural design like this one in AADL one starts by defining each (sub)component and its interface. Each component is defined independently as a `system`. Here is a possible specification in AADL of `ThermostatController`, the top-level component in our example, that reflects the first diagram above:

<p align="center"><img src="./images/Thermostat_Controller_Type.png" /></p>

And here is the specification for the `ControlTemperature` subcomponent:

<p align="center"><img src="./images/ControlTemperature_Type.png" /></p>

For each component we list the set of input and output ports that the component uses to communicate with its environment, and the type of data exchanged in each of its port. In addition to base types, such as `Boolean`, `Float` and so on, AADL allows one to use user-defined data types for ports. For instance, `SwitchPosition` is an user-defined enumeration type that models the three possible positions of the thermostat switch:

<p align="center"><img src="./images/SwitchPosition_Data.png" /></p>

Once we have defined the interface of the components, we can describe their internal structure. Starting with the top-level component `ThermostatController`, we do that by defining a _system implementation_ for the component: 

<p align="center"><img src="./images/Thermostat_Controller_Impl.png" /></p>

The implementation construct allows us to specify the system's subcomponents as well as how they are connected together. In this case, the subcomponents are `set_desired_temperature` and `control_temperature` defined respectively as instances of  `ThermostatController` and `ControlTemperature`. (In terms of object-oriented programming concepts, one can understand systems are classes and subcomponents as class instances).


## Behavioral specification

Once the architectural design is in place, we can describe the behavior of each subcomponent. We do that by associating an _assume-guarantee contract_ to each component. The contract specifies the component's input-output behavior as guarantees provided by the component whenever its environment satisfies certain given assumptions. Intuitively, assumptions describe the expectations the component has on the environment, while guarantees describe restrictions on its output. Assume-guarantee contracts in AGREE are in essence statements in a temporal logic rich enough to describe precisely a component's behavior from the point of view of an observer that, at all times, has access to all the input and output values until so far. Contracts provide a mechanism for capturing the information needed to specify and reason about component-level properties at a desired level of abstraction.

**Technical note:** The AGREE language is inspired by, and is very close to, the synchronous dataflow language Lustre. In AGREE, every system can be seen as taking as input one or more infinite streams of values (with all values in a stream having the same type), and producing one or more infinite streams as output. The overall system is assumed to run on a universal base clock that represents the smallest time span the system is able to distinguish. Note that the restriction to a synchronous model of computation is intentional, because of its simplicity, but does not cause a loss of generality since asynchronous systems can be faithfully simulated in it in a variety of ways. Our thermostat example can be modeled directly as a synchronous system. The behavior of this system can be formalized by specifying how, at each tick of the base clock, or _step_, the system's output relates to the current input and past values of the input and output ports as well as the current and past values of local variables (which can be understood as registers).

### Tracking the desired temperature

Let's start with the specification of component `SetDesiredTemperature`. Recall that this component receives two inputs, `up_button` and `down_button`, each of them indicating if the corresponding button is being pressed in the current step, and computes one output, the current value of `setpoint`. When the user presses the up button, the set point is increased by some fixed amount. We will use a global constant called `DIFF` to represent such amount. When the user presses the down button, the set point is decreased by the same amount. If neither button is pressed, the set point value doesn't change in that step. More precisely, the set point value changes as long as it stays within a reasonable temperature range, given by a minimum value and a maximum value, denoted respectively by the global constants `MIN_TEMPERATURE` and `MAX_TEMPERATURE`. The following AADL snippet shows the interface and AGREE contract specification for `SetDesiredTemperature` that captures the requirements above: 

<p align="center"><img src="./images/SetDesiredTemperature_Type1.png" /></p>

Each guarantee specifies the current value of `setpoint` in terms of the _auxiliary variable_ `prev_setpoint`, which represents the value of `setpoint` in the previous step. The contract includes the definition of two more auxiliary variables, `increment_condition` and `decrement_condition`, that specify the condition under which the setpoint value is to be incremented or decremented. 

Auxiliary variables are introduced by `eq` keyword and are given a name, a type and a definition. The definition of `prev_setpoint` is given by the combination of the infix initialization operator `->` and the delay operator `pre`. The `->` operator can be used to specify the initial value of a port or variable (with the left-hand argument) and later values (with the right-hand argument). An expression of the form `e1 -> e2` evaluates to the value of expression `e1` initially and to the value of `e2` at all later steps of the system's computation. The `pre` operator is used to refer to the value of an expression in the previous step, if any. That is, at each step i other than the initial one `pre(e)` denotes the value that `e` had in step i-1, and is undefined at step 0, the initial step. This means that a `pre` application should always be guarded by an `->` expression, as in the definition of `prev_setpoint`. That definition specifies that the initial value of `prev_setpoint` is that of the global constant `INITIAL_TEMPERATURE`; at each later step it is instead the previous value of `setpoint`.

Assumptions and guarantees are introduced respectively by the keyword `assume` and `guarantee`. They have an optional name, given as a string literal, and a definition. The latter is any expression of (AGREE) type `bool` which is a synonym of the AADL type `Boolean`. Expressions of type `bool` can be built out of ports of type `Boolean`; auxiliary variables of type `bool`; relational operators such as `=`, `<`, `<=`, `>=`, and so on; and various Boolean operators for negation (`not`), conjunction (`and`),disjunction (`or`), , implication (`=>`), and alternative (`if _ then _ else`).

### Controlling the room temperature

Now we will model the behavior of the component `ControlTemperature`. This component receives as input the position of the switch, the current room temperature, and the current set point, and outputs (as Boolean values) activation signals for the external heating and cooling units. Its behavior can be naturally modeled by describing what the component should do depending on the specific situation, or _mode_, it is in. Abstractly, we can say that at any one time, the component is in one of three different modes which we represent by three Boolean variables: `cool_mode`, `heat_mode`, and `off_mode`. Each of them is supposed to be true exactly when the thermostat is in the corresponding mode. The cooling (resp., heating) activation signal should be true exactly when controller is in Cool (resp., Heat) mode. Let's consider first the definition of the Cool mode. The component should be in Cool mode in exactly two cases:

1.  The current room temperature is outside the deadband region, and the switch is in the Cool position. 

2. The current temperature was outside the deadband region in an earlier step, the switch has been in the Cool position since then, and the current temperature is still higher than the set point. 

The definition of the Heat mode is analogous. Finally, the component should be in Off mode exactly when it is not in Cool or Heat mode. Intuitively this includes all times the input switch is in the off position but also the times when switched has been most recently moved to one of the other two positions but the current temperature is still within the deadband region. (Recall that we do not want heating or cooling to start until the current temperature is outside that region.)

All requirements are formalized by the following AGREE specification `ControlTemperature`.

<p align="center"><img src="./images/ControlTemperature_Agree.png" /></p>

By the definition of the binary operator `enum` in AGREE, the predicate `enum(SwitchPosition, Cool)` is true exactly at those times when the value of `SwitchPosition` is `Cool`. The values of the other applications of `enum` are defined analogously.

Note that since we decided to make the definition of the Cool and Heat modes coincide with the cases when the corresponding activation signals are supposed to be true, the definition of those signals becomes trivial and corresponds directly to the values of the Boolean variables `cool_mode` and `heat_mode`.

### Formal properties for the thermostat controller 

Once we have defined a contract for the subcomponents of the thermostat controller, we can proceed to specify some properties that the controller should satisfy. We will express these properties as a contract for the top-level component `ThermostatController`. Note that, in the spirit of compositional reasoning enabled by assume-guaranteed contracts, we do not need, and _should not_ need, to know how the two subcomponents are implemented to be able to reason about whether the the top-level component satisfies its contract.  In other words, the implementation of `ThermostatController` and the contracts of `SetDesiredTemperature` and `ControlTemperature`, are supposed to be enough to prove the properties of `ThermostatController`. If they are not, then one of the three contracts or the specification of `ThermostatController`'s implementation needs to be revised. We illustrate this in some detail next, in particular, showing how the results of the analysis provided by VERDICT suggests which part of the behavioral model needs revising when one of the top-level properties is falsified.

We start with four basic properties over the activation signals:

<p align="center"><img src="./images/Controller_Properties_1.png" /></p>

Then we specify four properties over the set point: 

<p align="center"><img src="./images/Controller_Properties_2.png" /></p>

Unfortunately, the last two properties don't hold with the current specification. To see why let's consider the last one. This property is violated every time the current value of `setpoint` is `MIN_TEMPERATURE` and the up and down input signals are simultaneously true. VERDICT can show this by providing a counterexample trace for the property. The same analysis will show that the increment condition defined in the `SetDesiredTemperature` contract is satisfied. It must be then the case that `setpoint` is increased by `DIFF`. But this violates the property when the down button is also pressed. We can argue about the other property in a similar way. Our first reaction to this should be to double-check the two properties and convince ourselves that we have formalized them correctly. Since this is the case here, we should then ask ourselves whether it is justified to assume that `up_button` and `down_button` are never true at the same time given that the problem identified by the analysis occurs when they are both true. If this assumption about the system's environment is justified, we can formalize it by adding the following clause to the specification: 

<p align="center"><img src="./images/Controller_Assumption.png" /></p>

Observe that the assumption talks explicitly about the values of the two inputs being mutually exclusive just in the _current_ step. However, since the current step is arbitrary it effectively expresses a universal restriction on all steps. The same observation applies to guarantees as well.

Finally, we consider these other properties that involve the activation signals, the set point, and the current temperature: <p align="center"><img src="./images/Controller_Properties_3.png" /></p>

The last two properties use the binary temporal operator `Since` which is defined so that `Since(X,Y)` is true precisely when `X` has been true at some point, and `Y` has been continuously true afterwards. AGREE provides a number of temporal operators that facilitate the formalization of assumptions and guarantees. Thanks to the power of the specification language, however, none of them is primitive as it can be defined (basically as a macro) in terms of the operators we have already seen. For instance, here is the definition of `Since`: 

<p align="center"><img src="./images/Since_Node.png" /></p>

Additional operators, temporal or not, can be defined by the user by providing `node` definitions like the one above.


## Full AADL Model

The final AADL model for the Thermostat Controller is available [here](https://github.com/ge-high-assurance/VERDICT/blob/master/models/Thermostat/Thermostat.aadl). You can comment out the assumption `"Up/Down button signals are mutually exclusive"` (by prepending it with `--`) to verify the failure of the two `setpoint` properties mentioned earlier. 