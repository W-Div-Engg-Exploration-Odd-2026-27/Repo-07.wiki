1. Question and Answers

| Sl No. | Question | Answer | O/C/F|
|----------|----------|----------|----------|
| 1 | What is the purpose of the machine? | To automatically sort grains | F |
| 2 | How are grains stored initially?| In a hopper| O |
| 3 | What is the cost? | Upto 2000| C |
| 4 | How will the user know the machine is ready? | LED Indicator| O |
| 5 | How can grains be separated? | Using a servo-operated flap| O |
| 6 | How can the machine be made portable?| Use a lightweight frame | C|
| 7 | Where does unwanted grain go?| Into a separate reject bin | F |

2. Basic Survey and Requirements

| Sl No. | Observation from survey | Requirements |
| :---: | :--- | :--- |
| 1 | Turn on the machine | Turinng on the switch|
| 2 | Store/Feed the grain | Provide hopper and indicate machine readiness |
| 3 | Feed grains one by one | Use a controlled feeder/conveyor |
| 4 | Detect the grain | Use a IR/colour/optical sensor |
| 5 | Indentify good and unwanted grains | Program the controller based on sensor readings |
| 6 | Separate the grains | Operate servo motor/flop to direct the grain |
| 7 | Collect sorted grains | Provide separate collection containers |
| 8 | Remove unwanted material | Direct rejected grains into a separate bin |
| 9 | Stop the machine | Provide ON/OFF switch or stop control |
| 10 | Know machine status | Use LED/Buzzer indication |
| 11 | prevent grain blockage | Design a suitable slide and controlled feeding |
| 12 | Get consistent sorting | Maintain controllred grain flow and sensor position |










3. OBJECTIVES : The primary objective of this project is to design, construct, and program an automated grain sorting prototype capable of accurately differentiating and separating grains based on predefined visual characteristics, such as color or defect presence. This project aims to integrate fundamental engineering principles—spanning mechanical design, optical sensor integration, and microcontroller programming—into a cohesive mechatronic system. By developing this prototype, the team seeks to demonstrate a reliable, cost-effective method for automated quality control that minimizes human error and increases sorting efficiency, serving as a foundational proof-of-concept for scalable agricultural automation.

4. CONSTRAINTS : Several critical constraints govern the design, construction, and operation of this grain sorter prototype. Technically, the system is bound by the processing latency of the microcontroller and the physical response time of the actuators, which cap the maximum throughput rate (grains processed per second) before sorting accuracy begins to degrade. Mechanically, the overall footprint of the machine must remain compact and lightweight enough for a tabletop academic demonstration, restricting the maximum volume of the hopper and storage bins. Furthermore, as a first-semester project, development is strictly constrained by a fixed financial budget and a tight academic deadline, necessitating the use of accessible, off-the-shelf electronic components and 3D-printable materials rather than industrial-grade hardware.

5. FUNCTIONS : The grain sorter operates through a continuous, three-stage automated process: singularization, detection, and actuation. First, a mechanical feeding system (such as a gravity-fed hopper or vibratory ramp) dispenses the mixed bulk grains into a controlled, single-file stream. As the grains pass through the central inspection zone, a detection module—utilizing optical color sensors or an edge-AI camera—scans each individual grain to identify its specific properties in real-time. The central microcontroller instantly processes this incoming data and triggers the actuation mechanism, utilizing a rapid servo-driven gate or pneumatic air jet to physically deflect accepted and rejected grains into their respective collection bins.

6. PROBLEM DEFINITION 

 PROBLEM DEFINITION 1.1 : Design a grain sorter which is able to accurately sort grains based on colour and size.The main goal of this project is to build a simple, low-cost machine that automatically separates mixed grains by their size or color. To do this, the project aims to create a smooth feeding system so the grains don't jam, use basic sensors and a simple controller (like an Arduino) to identify the grains as they fall, and use small motors to push them into the correct bins.

 PROBLEM DEFINITION 1.2 : Design a grain sorter which is able to accurately sort grains based on colour and size.The main goal of this project is to build a simple machine that automatically separates mixed grains by their size or color, using a smooth feeder, basic sensors, and small motors to push them into the right bins with at least 80% accuracy. However, the design must work within several strict constraints: it must be built on a tight budget using only easy-to-find, everyday parts, and completed. Additionally, the machine must be compact enough to fit on a standard classroom desk, completely safe to operate without exposed wires or dangerous moving parts, and designed so that it can be built using only beginner-level coding and building skills.

 PROBLEM DEFINITION 1.3 : Design a grain sorter which is able to accurately sort grains based on colour and size . The primary objective are to accurately separate grains based on physical properties like color or size, reduce manual processing time, and demonstrate the principles of automated quality control using affordable components. However, the design must operate within strict constraints, including the processing limits and mechanical delays of the Arduino and servos and other components, the high sensitivity of optical sensors to ambient light and dust, and the budget restrictions. To accomplish this, the system functions by using a gravity-fed hopper or other means to dispense grains individually, electronic sensors to scan their characteristics in real time, and an Arduino microcontroller that instantly processes this data to trigger mechanical flaps, efficiently routing each grain into its correct collection bin.

