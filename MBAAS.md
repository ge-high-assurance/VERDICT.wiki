# Model Based Architecture Analysis and Synthesis

The GE VERDICT tool has two major functions. The first is the Model Based Architecture Analysis and Synthesis (MBAAS). The MBAAS tool, takes in architecture models, mission, safety and cyber-resiliency requirements, then generates fault and attack-defense trees with resiliency metrics. The MBAAS tool uses the fault and attack-defense tree information along with cybersecurity requirements and constraints as inputs to a synthesis function that in Phase 2 of the program will generate an architecture that meets predefined resiliency design constraints. The MBAAS tool is built as an extension to a Fault Tree modeling and synthesis tool named SOTERIA that was developed previously for NASA. The MBAAS tool enables the system engineer to model components, then synthesize architectures that meet both safety (based on fault tree analysis) and security (based on attack-defense tree analysis) design goals.

The MBAAS tool uses the architectural model, mission, safety and cyber-resiliency requirements, to generate fault and attack-defense trees with resiliency metrics. Using the system architectural information along with the resiliency (safety & cyber) requirements of the system, MBAAS identifies system vulnerabilities (CAPEC threats) and suggests defenses (NIST Defenses) to mitigate them.  

![MBAAS_Overview_Chart](https://github.com/ge-high-assurance/VERDICT/blob/master/docs/images/MBAAS_CAPEC_NIST.png)

## CAPEC Threats

The following figure shows a table listing all the CAPEC threats supported by the 1.0.0 version of VERDICT. For more information on CAPEC please refer to https://capec.mitre.org/.

![CAPEC_Table](./images/CAPEC_Table.png)


## Recomended Cyber Defenes Mitigations (NIST 800-53)

The following figure shows a list of NIST Defenses supported by the 1.0.0 version of VERDICT. For more information on NIST 800-53 Control defenses please refer to https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r4.pdf.

![CNIST_800_Defenses_Table](./images/NIST_800_Defenses_Table.png)

The following tabls shows the mapping of CAPEC threats to NIST 800-53 mitigation controls and Cyber Defense Properties. The table is very useful when analyzing the MBAAS feedback in the Failure Path tab.

CAPEC to NIST Table

![CAPEC_to_NIST_Table](./images/CAPEC_to_NIST_Table.png)

The following figure shows MBAAS user feedback in the VERDICT tool. After the VERDICT MBAAS tool is executed, user feedback is provided in the MBAAS Result console tab. When the Acceptable Likelihood is not satisfied, the user can right click on the red failure icon to view the Failure Paths. This tab shows the Likelihood of successful attack for each of the attacked components, along with the CAPEC Attack Type and Suggested NIST 800-53 Defense. The System and Design Engineers using the VERDICT tool will use this information to help them understand where this system is vulnerable and to suggest options for improving resilience.

![MBAAS_Results_1](./images/MBAAS_Results_1.png)

[Return to Home](https://github.com/ge-high-assurance/VERDICT/wiki)
