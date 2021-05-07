# Model Based Architecture Analysis and Synthesis

The Model Based Architecture Analysis and Synthesis (MBAAS) consists of two functionalies: analysis (MBAA) and synthesis (MBAS). 

The analysis takes in architecture models annotated with properties, mission, safety and cyber-resiliency requirements, performs probablistic analysis, and generates fault and attack-defense trees with resiliency metrics. The analysis identifies system vulnerabilities (CAPEC threats) and suggests defenses (NIST Defenses) to mitigate them. The analysis encompasses two tools: [STEM](https://saemobilus.sae.org/content/11-03-02-0005/) and [SOTERIA++](https://ieeexplore.ieee.org/document/9153607), where SOTERIA++ is built as an extension to a Fault Tree modeling and synthesis tool named SOTERIA that was developed previously for NASA. 

The synthesis is to synthesize a minimal set of defenses with Design Assurance Level (DAL) while minimizing their implementation costs and satisfying all the cyber requirements. There are several operating modes for the synthesis tool based on the input. Synthesis can ignore the existing implemented defenses and yield a globally optimal defense solution, or it can find a locally optimal defense solution where it uses the existing implemented defenses. Synthesis with implemented defenses has two modes depending on whether the existing implemented defenses satisfy all the cyber requirements or not. 

The MBAAS tool enables the system engineer to model components, then synthesize architectures that meet both safety (based on fault tree analysis) and security (based on attack-defense tree analysis) design goals.

<!--- ![MBAAS_Overview_Chart](./images/MBAAS_CAPEC_NIST.png) --->

## Model Based Architecture Analysis

### CAPEC Threats

The following figure shows a table listing all the CAPEC threats supported by the 1.x version of VERDICT. For more information on CAPEC please refer to https://capec.mitre.org/.

![CAPEC_Table](./images/CAPEC_Table.png)


### Recomended Cyber Defenes Mitigations (NIST 800-53)

The following figure shows a list of NIST Defenses supported by the 1.x version of VERDICT. For more information on NIST 800-53 Control defenses please refer to https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r4.pdf.

![CNIST_800_Defenses_Table](./images/NIST_800_Defenses_Table.png)

The following tabls shows the mapping of CAPEC threats to NIST 800-53 mitigation controls and Cyber Defense Properties. The tables are very useful when analyzing the MBAAS feedback in the Failure Path tab.

CAPECs to Mitigations to NIST Controls where CAPECs map to single mitigation.

![CAPEC_to_NIST_Table_Single](./images/CAPEC_to_NIST_Table_Single.png)

CAPECs to Mitigations to NIST Controls where CAPECs map to multiple mitigations.

![CAPEC_to_NIST_Table_Mult](./images/CAPEC_to_NIST_Table_Mult.png)

The following figure shows MBAAS user feedback in the VERDICT tool. After the VERDICT MBAAS tool is executed, user feedback is provided in the MBAAS Result console tab. When the Acceptable Likelihood is not satisfied, the user can right click on the red failure icon to view the Failure Paths. This tab shows the Likelihood of successful attack for each of the attacked components, along with the CAPEC Attack Type and Suggested NIST 800-53 Defense. The System and Design Engineers using the VERDICT tool will use this information to help them understand where this system is vulnerable and to suggest options for improving resilience.

![MBAAS_Results_1](./images/MBAAS_Results_1.png)

## Model Based Architecture Synthesis


[Return to Home](https://github.com/ge-high-assurance/VERDICT/wiki)
