# 1) Tool Introduction
This Wiki provides a technical description of the Verification Evidence and Resilient Design in Anticipation of Cybersecurity Threats (VERDICT) project which is part of the DARPA Cyber Assured Systems Engineering (CASE) program. The VERDICT team is composed of researchers and engineers from General Electric Research (GRC), General Electric Aviation Systems (GEAS), and the University of Iowa (UI). The team is creating the VERDICT tool to generate Fault and Attack-Defense trees with quantified reliability and likelihood of successful attack metrics, prove behavioral models meet formal cyber properties, identify the need for and suggest placement of run time monitors, and generate cyber test cases. This Wiki is intended to help end users of the tool understand how to create models and run the tool.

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
1. Support for additional AADL language
2. Integrated translator with the UTRC TA 4 team
 
# 2) Architectural Model Analysis Introduction
## 2.1) Architectural Models
## 2.2) Properties
### 2.2.1) Cyber Attack Properties from TA 1
### 2.2.2) Component and Connection Properties
### 2.2.3) Cyber Defense Properties
## 2.3) CAPEC Threat Models
## 2.4) Mitigations
# 3) Behavioral Model Analysis Introduction
# 4) Delivery Drone Example Introduction
# 5) Capturing the AADL Model for VERDICT
## 5.1) Components & Connections
## 5.2) VERDICT AADL Annex
## 5.3) Declaring Data Types and VERDICT Properties
## 5.4) Cyber, Safety and Mission Requirements
## 5.5) Cyber and Safety Relations
# 6) Annotating an AADL Model for Architectural Analysis
# 7) Annotating an AADL Model for Behavioral Analysis
# 8) Working Example of the Delivery Drone Model
# 9) Working with the Virtual Machine(VM)
## 9.1) Introduction
## 9.2) Download instructions
## 9.3) Moving models to and from the VM
# 10) Summary and Conclusions