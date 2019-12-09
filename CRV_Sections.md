# 3) VERDICT Analysis for Behavioral Models

After the architecture has been revised to be secure, we then consider cyber-resiliency properties of the system design. To achieve this, CRV considers the system architecture (defined using AADL) together with a component-level specification of the system behavior using the AGREE language. For details on how to create a behavioral model using AGREE, please refer to our [AADL/AGREE Modeling Tutorial](VERDICT-Modeling-Tutorial.md).

Capturing the component-level behavior allows CRV to take advantage of automated formal
reasoning techniques such as model checking to analyze the satisfaction of formal cyber-resiliency properties while considering an adversarial environment.

The design philosophy of CRV is to decouple the modelling of the system's functionality from the possible security attacks it must withstand when deployed. The user is responsible for providing a system design model, a set of cyber-resiliency properties to analyze, and values for applicable VERDICT Properties. Then, the user only has to choose one or more appropriate threat models from a predefined list of such models under which to carry out the necessary formal resiliency analysis.

Unlike other approaches that relies on adversarial models that capture only known cyber-threats, CRV groups possible attacks based on their _effects_ on the system and collectively
reasons about them considering abstract threat effect models.

## 3.2) Defining Formal Cyber-resiliency Properties

The class of cyber-resiliency properties currently considered by CRV consists of system integrity properties that can be formalized as temporal safety properties using the AGREE language. Considering integrity properties for a system under design is relevant as their violation can cause the system to take unintended actions which may severely jeopardize system safety or security.

The following figure shows an example of cyber-resiliency property written in AGREE for a Delivery Drone system:

<p align="center"><img align="middle" src="./images/drone/P5.png"/></p>

## 3.3) Setting VERDICT Properties

Like MBAS, CRV also takes into account non-functional properties of the system for its analysis. The following figure shows the list of VERDICT Properties that are considered in the behavioral analysis:

<p align="center"><img align="middle" src="./images/drone/CRV_Properties.png"/></p>

## 3.4) Settings for Behavioral Analysis

The behavioral analysis depends on a set of configurable options. They can be accessed from the `Cyber Resiliency Verifier (CRV)` menu in OSATE:

<p align="center"><img align="middle" src="./images/drone/CRV_Settings_Menu.png"/></p>

The next subsections provides more information on these options.

### 3.4.1 Threat Effect Models

The user can select zero or more threat models from the menu:

<p align="center"><img align="middle" src="./images/drone/Threat_Effect_Models_Menu.png"/></p>

If no threat model is selected, CRV will check the satisfaction of the cyber-resiliency properties without considering any adversarial model. This setting is useful as a sanity check to be sure the system design satisfies the properties in a benign scenario, and should be the first check to perform before analyzing the model under any adversarial environment. When one or more threat models are selected, CRV will check whether the system satisfies the cyber-resiliency properties when considering the possible effects of the selected threat models.

### 3.4.2 Blame Assignment

CRV implements a blame assignment technique to generate an explanation of property violations which details which components and links allow a violation to happen and hence are prone to attack. 

<p align="center"><img align="middle" src="./images/drone/Blame_Assignment_Menu.png"/></p>

When the blame assignment analysis is enabled, CRV will try to identify a minimal number of responsible components or links to assist the System Designer in pinpointing the vulnerable parts of the system.

A component-level analysis will minimize the number of compromised components to carry out an attack once an execution trace that leads to a property violation has found, whereas a link-level analysis will minimize the number of compromised connections in the system.

## 3.5) Analysis Feedback

The following figure shows CRV user feedback in the VERDICT tool. After the VERDICT CRV tool is executed, user feedback is provided in the CRV Result console tab.

<p align="center"><img align="middle" src="./images/drone/CRV_Feedback_Properties.png"/></p>

This tab shows the verification result for each system-level cyber-resiliency property, along with explanatory information when a property violation is detected (red failure icon) and blame assignment was enabled. In the last case, the identified attack type is reported together with a minimal set of compromised ports involved in the attack. The user can right click on the red failure icon and select `View Counter-example` to view an execution trace that leads the system to a state where the property in question is violated as it is shown in the following figure:

<p align="center"><img align="middle" src="./images/drone/CRV_Feedback_Cex.png"/></p>

For each component port, the trace shows the list of values at each step of the execution.


# 4) Delivery Drone Example - Cont.

## 4.3) Behavioral Analysis
In order to perform the behavioral analysis on our model, we need to: 
1. extend the architectural model with the fair amount of behaviors for the components; and,
2. specify the properties of interest that can be verified by VERDICT given the expressed behaviors. 

After these two main steps, VERDICT can carry out a thorough behavioral analysis on the given model under the user-selected threat models. Particularly, VERDICT's behavioral analysis will answer the following questions:
* _Does this behavioral model satisfy the specified properties under the target threat models?_
* _For any property falsified, which threat it was vulnerable to? and which component can be blamed for that vulnerability?_

In what follows, we will explain the steps needed for performing behavioral analysis.

### 4.3.1 Extending the Architectural Model with Behavior
In the first step, we need to add behavior for the components in the architectural model of our Delivery Drone system. As you have seen in Section 4.1, an architectural model consists of high-level definition of each component including its interface (_i.e._, _in_ ports and _out_ ports), cyber relations, error events, and safety relations. Now what we want to add as behavior to this high-level definition of a component is the functionality of that component with the appropriate level of abstraction. 
This functional behavior, for each component, simply expresses how _out_ ports produces their values given the _in_ ports and/or its internal states.

Now let's revisit the **Radio** component in our Delivery Drone model. This component has the following _in_ port–_out_ port interface:
* `comm_in`: _in_ port representing radio response communication
* `radio_in`: _in_ port representing a command issued for radio communication to base station
* `comm_out`: _out_ port representing radio request communication
* `radio_out`: _out_ port representing radio response data received from the communication
* `health_status`: _out_ port representing the health status of the radio component

Specifying the relation between _out_ ports and _in_ ports (and/or the internal states) depends on the level of abstraction we want to have for this component which eventually hinges on the properties we want to verify. However, the rule of thumb is to stay at the highest level of abstraction first and then try to verify the properties. If we need to specify more about this component to prove those properties we can come back later and do so. 

That being said, for radio component we know at least the following:
1. there are two main pieces of information in the radio communication which is important to us: _(i)_ communication data is available _(ii)_ data shows the target is confirmed for making the delivery  
2. radio component receives data from remote communication channel (i.e., `comm_in`) and presents the response data at its `radio_out` out port.
3. if there is no command issued for radio communication (i.e., `radio_in`), there will be no available radio data

These are the minimum abstraction we expect from radio component. To realize (1), we need to define a struct using the following syntax to include those pieces of information.

```
data RadioResponse
end RadioResponse;
  	
data implementation RadioResponse.impl
    subcomponents
        data_available: data Base_Types::Boolean;
  	target_confirmed: data Base_Types::Boolean;
end RadioResponse.impl;
``` 

To specify the second requirement, we need to pass `comm_in` to `radio_out` via following expression:

```
guarantee "Radio receives data from remote communication channel":
    (comm_in.data_available = radio_out.data_available and
     comm_in.target_confirmed = radio_out.target_confirmed);
```

And similarly for the third requirement, we will have:

```
guarantee "Without a request, no radio data is available":
    not radio_in => not radio_out.data_available;
```

The above behavioral expressions will eventually be included inside the AGREE annex as following:

```
annex agree {**
    guarantee "Radio receives data from remote communication channel":
        (comm_in.data_available = radio_out.data_available and
     	 comm_in.target_confirmed = radio_out.target_confirmed);
    guarantee "Without a request, no radio data is available":
	not radio_in => not radio_out.data_available;
**};
```

As can be seen, we have only specified `radio_out` _out_ port. If you do not specify any expression for an _out_ port, the system non-deterministically generates values for it given its type. For example, in our case, we do not care about `comm_out` so we leave it unspecified and also do the same thing for `health_status` since we intentionally what to be non-determinist in our model.

There are some other situations that you need to add more details in order to capture the behavior of a component. For instance, you can see such level of abstraction in the specification of `DeliveryPlanner` component [here](https://github.com/ge-high-assurance/VERDICT/blob/dec-deliverables/models/DeliveryDrone/DeliveryDrone.aadl#L165). This component uses some internal states (using `mode` notion) to specify its functionality.

### 4.3.2 Formally specifying the properties of interest

### 4.3.3 Performing Behavioral Analysis

### 4.3.4 Reviewing the Behavioral Analysis Results