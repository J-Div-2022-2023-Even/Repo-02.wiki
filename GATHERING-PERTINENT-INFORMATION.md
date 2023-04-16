### ROPE WALKING BOT
A rope-walking bot is a robot that is designed to walk or balance on a rope. These robots typically use a combination of sensors, motors, and algorithms to maintain their balance and stability while navigating along the rope or cable.
Rope walking bots can be used for a variety of applications, such as inspecting power lines or other hard-to-reach structures, or for entertainment purposes in circus or performance shows. Some designs of rope walking bots may also be used for search and rescue operations in rugged or hazardous terrain.
Overall, rope walking bots are an interesting and challenging area of robotics research, as they require precise control and coordination to navigate safely and effectively along a narrow path.
### Some of the uses of rope walking bot
1. Entertainment: Rope walking bots can be used for entertainment purposes, such as in circus or acrobatic performances.
1. Military and defence: Rope climbing bots can be used for military purposes, such as scaling walls or cliffs during rescue missions.
1. Industrial inspections: Rope walking bots can be used to inspect machinery, pipelines, and other equipment in industrial settings. 
1. Power line inspection: Rope walking bots can be used to inspect high-voltage power lines, which can be dangerous for human workers. The bots can navigate along the lines to detect and repair any damage or issues.
1. Wind turbine inspection: Rope walking bots can be used to inspect the blades and components of wind turbines, which can be located at great heights and in remote locations.
1. Building maintenance: Rope walking bots can be used for maintenance tasks on tall buildings, such as window cleaning, painting, or repairing façades.
1. Bridge inspection: Rope walking bots can be used to inspect the undersides of bridges, which can be difficult or dangerous for humans to access.
1. Firefighting: Rope walking bots can be used in firefighting operations, to navigate through burning buildings or to reach otherwise inaccessible areas.
1. Search and rescue: Rope walking bots can be used for search and rescue operations in rugged or hazardous terrain, such as steep cliffs or mountainsides.
1. Agriculture: Rope walking bots can be used in agriculture to inspect crops, apply pesticides or fertilizers, or perform other tasks that require access to tall plants.
1. Mining: Rope walking bots can be used in mining operations, to navigate through narrow tunnels or to inspect equipment located at heights or in dangerous areas.

## Resources we used to understand the working and construction of rope walking robot
1. [Tightrope-walking powered Gyroscope](https://www.youtube.com/watch?v=XdVXrno-3B4)
2. [How does a gyroscope work?](https://www.youtube.com/watch?v=zbdrqpXb-fY)
3. [DIY 1](https://www.youtube.com/watch?v=ITJvy-HNXKY)
4. [DIY Zipline bot PART-1](https://youtu.be/vaK8PrcZtYE)
5. [DIY Zipline bot PART-2](https://youtu.be/SpRBj7fPQjU)
 ## DIFFERENT COMPONENTS REQUIRED FOR ROPE WALKING BOT
|SL.NO|COMPONENTS OR PARTS|MECHANISM|LINKS|
|---|---|---|---|
|1.|GRIPPING MECHANISM|MECHANISM TO GRIP THE ROPE||
|2.|ACTUATORS|CONTROL THE MOVEMENT OF WHEELS OR GRIPPERS THAT GRIP THE ROBOT ALONG IT||
|3.|ARDUINO|CONTROLS ALL COMPONENTS AND RUNS THE CODE THAT ENABLES TO BALANCE AND MOVE THE ROBOT ALONG IT||
|4.|STRUCTURAL COMPONENTS|FOR STUDY AND LIGHTWEIGHT STRUCTURE||
|5.|GYROSCOPE|TO BALANCE ON ROPE||

### Rope climbing bot

### Motivation 
People from various fields like mining , military , or other often come across situations where they can not get direct access to certain area say inside a cave in a mine . There was a need of rope climbing robot which uses a single rope and can reach easily to any desired place in any terrain and most of the robots we come across uses double rope and are difficult to use. Also many day to day households work can be done easily with a rope climbing robot and thus we need a robot which can used in daily lives.



![ropeclimbing](https://user-images.githubusercontent.com/130591009/232332714-43461ed8-1691-4004-a162-54fec0896aee.jpg)

![image](https://user-images.githubusercontent.com/130591009/232334862-fd2de871-4c87-4e26-910f-51f1c6f66e28.png)

The assembly consists of two wheels attached to a rectangular metal sheet which is attached to the lead screw nut .
The wheels are connected to the sheet with 3-D printed supports , bearings and shafts such that they are free to rotate about the shaft .
To grip the rope , sliding roller assembly has to ascend on a lead screw , for that a spur gear is attached to the lead screw on the rear side . An encoder and motor are also attached sideways such that the lead screw attached to the spur gear simultaneously runs the spur gear attached to the encoder and the motor.
For the working of the assembly , when the motor rotates , the spur gear rotates the lead screw which in turn rotates the encoder shaft through the trail of gears . The information of number of the rotations which the motor has to perform is already calculated and fitted into the encoder . Thus we can grip the rope.
To prevent the sliding roller assembly to deviate from its path in a rotatory motion it is supported with a slider assembly. The slider is created with a shaft and a rectangular box which can slide on it . It is connected to "SRE" by a L hinge.
The slider also creates a second support for the lead screw . Otherwise the lead screw will deviate from its position.
After gripping the rope firmly, the bot has to climb the rope . The basic principal used along the rope is rolling.
The design consists of a DC motor which is connected to three spur gear asssembly . The end gears are connected to each wheel . The design consists of two wheel pairs on either side of the rope.
The wheels rolls on the surface of the rope which is powered by a DC motor (motor should provide high torque and power). In presence of sufficient friction between the wheels and the rope , the robot traverses the rope .

### Materials and cost structure

materials | quantity | cost
-- | -- | --
Arduino UNO | 1 | 425
Lipo battery | 1 | 1100
Motor controller | 1 | 160
Ultrasonic sensor | 2 | 360
DC motor | 2 | 300
Lead screw | 1 | 600
Materials for body | 1 | 1230
Manufacturing | 1 | 600
total |   | 4775|


