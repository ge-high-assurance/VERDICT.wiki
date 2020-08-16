# Illustrative Example

Delivery Drone
To illustrate VERDICT, an architecture model of a representative delivery drone system was constructed. This model was created in AADL within the OSATE toolchain. The drone system is a part of the delivery operation which consists of a van with packages to be delivered and one or more of these delivery drones. After the van arrives at a location that is close to multiple delivery sites, the delivery drones are initialized with their current position, delivery location, and the package to be delivered is loaded up. After a delivery drone is launched, it uses the inputs from the GPS and IMU to navigate to the delivery location. When the drone reaches the delivery location, it uses its Camera to capture an image of the receiving site to confirm that it is free of obstacles and it is safe for the package to be dropped off. For a high-value package, the Delivery Planner will use the Radio to get confirmation from the operator in the van. If there are no obstacles on the receiving site and confirmation (if needed) is received from the operator, then the Delivery Planner will activate the Delivery Item Mechanism to drop off the package. The Delivery Drone also needs to avoid certain locations and airspace, for example airports, schools and government buildings. The GPS and IMU are subcomponents of GNC to illustrate model hierarchy. 

![Delivery_Drone_Intro](./images/Delivery_Drone_Example_Intro.png)

To analyze the system design of the Delivery Drone using VERDICT, the system designer will have to model the system architecture in AADL, specify the properties of the system and its sub-components in VERDICT annex along with the defense properties, and specify safety and cyber requirements at the system and sub-component level.

**Step 1:** Create the architectural model of the system in AADL.

![Delivery_Drone_AADL](./images/Delivery_Drone_AADL.png)


**Step 2:** Declare and set VERDICT properties.

The following figure shows Component, Cyber Defense and Design Assurance Level (DAL) properties being applied to the radio AADL model component.

![Delivery_Drone_Properties](./images/Delivery_Drone_Properties.png)

**Step 3:** Capture Mission, Cyber and Safety Requirements at system level.

Next, define the Mission, Cyber and Safety Requirements at the system level using the VERDICT annex.

![Delivery_Drone_Mission_Cyber_Safety_Requirements](./images/Delivery_Drone_Mission_Cyber_Safety_Requirements.png)

**Step 4:** Capture Cyber and Safety Relations at component level.

![Delivery_Drone_Cyber_Saftey_Relations](./images/Delivery_Drone_Cyber_Saftey_Relations.png)