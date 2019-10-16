# Introduction to the VERDICT Tool 
This Wiki provides a technical description of the Verification Evidence and Resilient Design in Anticipation of Cybersecurity Threats (VERDICT) project which is part of the DARPA Cyber Assured Systems Engineering (CASE) program. The VERDICT team is composed of researchers and engineers from General Electric Research (GRC) and General Electric Aviation Systems (GEAS), and the University of Iowa. The team is creating the VERDICT tool to generate a Attack-Defense tree with quantifiable likelihood of successful attack metrics, prove behavioral models meet formal cyber properties, identify the need for and place run time monitors, and generate cyber test cases. This Wiki is intended to help end users of the tool understand how to create models and run the tool.

## Overview
The Overall DARPA CASE Toolchain is shown in Figure 1 . The toolchain is designed to enable System Engineers to analyze security along with other desired properties (e.g., safety, performance, cost, weight) at design time. 

![Figure 1: DARPA CASE Program](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/CASE-Program-Diagram.png)
 

The program has seven Technical Areas (TA). TA 6 are the System Providers. They provide the systems to analyze including requirements, models, and code. TA 5 are the Systems Integrators. They facilitate integration of all the tools into a toolchain. TA 4 is focused on Explainable Formal Methods. They are developing technology and tools that enables system engineers to benefit from formal methods technology without being formal methods experts.  TA 3 supports Legacy Components such as binary and source code. TA 3 is working on tools that will extract models and properties from legacy code, so that it may be understood more clearly and reused. TA 2 is Design for Resiliency. The TA 2 performers are developing design tools to model, analyze and verify improvements in cyber-resiliency properties. The TA 1 performers are generating cyber-resiliency properties from the content provided to them by the TA 6 system providers.


 
Table 1 shows the CASE program Technical Areas and describes our interaction expectations as a TA2 performer. 
Technical Area	Our expectation
TA1: Design Cyber-resiliency requirements	Based on the inputs from TA6, provides a list of component-level functional requirements, mission-level requirements, and other cyber-resiliency properties in some formal language
TA3: Support Legacy Components	Based on the component source code/binary provided by TA6, develops an abstract model of the binary
TA4: Explainable Formal Methods	Provides improvements of underlying reasoning engines and design of an intermediate language that is general enough so that TA1, TA2, TA3, and TA4 tools can communicate effectively. 
TA5: Engineering Workflow Integration	Provides integration between different tools and writes translators when necessary to facilitate integration. 
TA6: Platform Provider	Provides architectural and behavioral models, functional requirements, mission-level requirements, source code/binary for legacy components
Table 1 Our expectation of all TA interfaces

The GE team is working on TA 2, Design for Resiliency. The GE VERDICT tool has two major functions. The first is the Model Based Architecture Synthesis (MBAS) shown in Figure 2. The MBAS tool, takes in architecture models, mission and cyber-resiliency requirements, then generates attack-defense trees with resiliency metrics. The MBAS tool uses the attack-defense tree information along with cybersecurity requirements and constraints as inputs to a synthesis function that in Phase 2 of the program will generate an architecture that meets predefined resiliency design constraints. The MBAS tool is built as an extension to a Fault Tree modeling and synthesis tool named SOTERIA [1] that was developed previously for NASA. The MBAS tool enables the system engineer to model components, then synthesize architectures that meet both safety (based on fault tree analysis) and security (based on attack-defense tree analysis) design goals.   
 
Figure 2 Model Based Architecture Synthesis
The second tool in the GE TA 2 Design for Resiliency project is the Cyber-Resiliency Verifier (CRV) shown in Figure 3. The CRV takes in cyber-resiliency properties/requirements, architecture, design and code models - performs a formal analysis using an improved version of the Kind2 model checker developed at the University of Iowa, then returns design proof evidence, localized design errors, suggested run time monitors, and test cases. 
 
Figure 3 Cyber-Resiliency Verifier
The document includes a Technical Goals & Approach section that provides a detailed technical description of the functionality of both the MBAS and CRV functions of the VERDICT Tool. It also includes an illustrative example of the tool working on an unmanned air system (UAS) along with mission and cyber requirements. 


## Model Based Architecture Analysis & Synthesis (MBAAS)
## Cyber Resiliency Verifier (CRV)

# Model Based Architecture Analysis & Synthesis
## Required elements and their placement
### Properties
1. Component & Connection
2. Cyber Attack
3. Cyber Defense
### Mission Requirements
1. Purpose
2. Placement
3. Content
### Cyber Relations
1. Purpose
2. Placement
3. Content
4. Wizard
## Running the Model Based Architecture Analysis & Synthesis (MBAAS)
1. Select the Model
2. VERDICT Pull Down Menu
3. Explore the Results
* Cyber Resiliency Metric (Likelihood of Successful Attack)
* Attack-Defense Tree
* Identified Cyber Threats ([CAPEC's](https://capec.mitre.org/))
* Recommended Cyber Defense Patterns ([NIST 800 - 53](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r4.pdf)) 

## Simple Example

## VERDICT Annex

 
