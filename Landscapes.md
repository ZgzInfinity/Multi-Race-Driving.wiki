# Landscapes

In order to generate the landscapes of the game, an automatic map generator has been implemented. The automatic map generator generates the game mode scenarios from the _**LandScape1**_, _**Landscape2**_, ..., _**LandscapeN**_ folders, located in the _**World Tour**_, _**Out Run**_, _**Pole Position**_, _**Driving Fury**_ and _**Demarrage**_ directories, accessible from the _**GameModes**_ directory, present in the main _**Data**_ directory. Each of these folders contains the information relating to each scenario, structured as follows.

&nbsp;

## Objects of the map

The objects are defined both by the images of the sprites, identified by a correlative digit ranging from the value 1 to the number of objects on that map (_**1.png**_, _**2.png**_, ..., and so on), and by the optional information of each element. This information is found in XML files whose names coincide with the identifiers of each object (_**1.xml**_, _**2.xml**_, ..., and so on).

The files relating to the properties of each element are simple XML files of optional existence. The properties of the landscape elements are specified through the following attributes:

* Scale.
* Hit_center.
* Hit_left.
* Hit_right.
* Hit_sides.

The values of all these nodes are decimal numbers. The _**Scale**_ node can take positive values from 0.0 to 3.40282e+038 and multiplies the size of the object by that value. The remaining types of nodes, _**Hit_center**_, ..., _**Hit_sides**_, indicate the percentage of the image that is collisions with the player's vehicles. The decimal values accompanying these node types range from 0.0 to 1.0. The value 0.0 states that the object is fully traversable and 1.0 indicates that the entire image is solid and the car can crash.

The **Hit_center**, ..., _**Hit_sides**_ nodes define the solid part of the object from the centre of the object, for example to define that only collisions with tree trunks are allowed. _**Hit_left**_, _**Hit_right**_ define the solid part of the object from the right and left of the object respectively. An example of its usefulness would be to define that only collisions with the L-shaped lamp post are allowed. The _**Hit_sides**_ node is the union of _**Hit_right**_ and _**Hit_left**_ simultaneously, used for example to indicate that only collisions with the ends of control points are allowed.

&nbsp;

## Background

The map background is defined in the _**bg.png**_ file and consists of a solid image of high quality and resolution.

&nbsp;

## The landscape layout

The layout of the stage is defined in the _**LandScape.xml**_ files and they contain all the information relating to the map, from its colours to its modelling, which is formed by horizontal rectangles.  Each rectangle contains the layout of the road, curved or straight, flat or with elevation, and possible decorative elements on the right, left, or both sides of the road. The structure of the landscape is configured through the following XML nodes.

* _**Name**_: this node indicates the name of the circuit, it is a field that may or may not be present in the file. For the World Tour scenarios this node is present but for the other modes it is not.

* _**Type**_: this node represents the type of terrain that the landscape has. This node is used to determine the type of terrain which the vehicle has to lift when it is off the road. Its possible values can be Grass, Land, and Snow.

* _**Sprites**_: this node contains a list of all the decorative elements present in the landscape. For each of these elements, the path of the image to be loaded into the simulator file system is indicated in the file.

* _**Terrain**_: this is the most important node in the file as it is where the entire landscape layout appears. The circuit is divided into different parts or fragments represented by the nodes with the identification code _**PX**_, where _**P**_ is an abbreviation of Part and _**X**_ is the number of the scene fragment.

* _**Color_grass**_: this node represents the colours with which the non-road scenery is painted.

* _**Color_road**_: this node represents the colours with which the road is painted.

* _**Color_rumble**_: this node represents the colours with which the edges of the road should be painted.

* _**Color_dash**_: This node represents the colour to paint the lanes that the road has been divided into.

All these colours are specified in _**RGB**_ format. The decision that the scenarios are divided into parts or fragments results in the file sizes being much smaller than if the scenarios had been built gradually, i.e. rectangle by rectangle. Intervals are therefore sets of scenario rectangles that share common properties.

Each of the intervals into which the circuit is divided can be a straight line, a curve or a change of gradient (up or down). For each of these sections, its original position and its finishing position are specified. According to the syntax of the file, every interval is defined with the Road node followed by the start and end positions of that interval. Such limits are marked by the attributes _**startPosGE**_, _**startPosGT**_, _**finalPosLT**_ or _**finalPosLE**_ followed by the number of the rectangle where it starts or ends. The endings _**GE**_, _**GT**_, _**LT**_ and _**LE**_ are abbreviations for the logical comparators _**Greater Equal**_, _**Greater Than**_, _**Lower Than**_ and _**Lower Equal**_.

In order to represent whether that piece of road contained in the Road node is a straight line, a curve or a change of grade, the following nodes are used:

* _**Straight**_: indicates that the interval marked from the start coordinate, reflected by the _**startPosGE**_ or _**startPosGT**_ attributes, to the finish coordinate, marked by the _**finalPosLT**_ or _**finalPosLE**_ attributes, is a straight line.

* _**Curve**_: indicates that the interval marked from the start coordinate, reflected by the _**startPosGE**_ or _**startPosGT**_ attributes, to the finish coordinate, marked by the _**finalPosLT**_ or _**finalPosLE**_ attributes is a curved line. Parallel to the previous attributes, there is another additional attribute, the _**Direction**_ attribute, whose value is a decimal number that indicates the direction of the curve, left if it is negative and right if it is positive. The more positive or negative the decimal value, the more pronounced the radius of the curve will be in one direction or the other.

* _**Climbing**_: indicates that the interval marked from the start coordinate, reflected by the _**startPosGE**_ or _**startPosGT**_ attributes, to the finish coordinate, marked by the _**finalPosLT**_ or _**finalPosLE**_ attributes is an upward (upward) gradient change. As with curves, a _**Direction**_ attribute is used to determine the possible curve path. If the decimal is positive the rise is to the right, if it is negative the rise is to the left and if it takes value 0.0 the rise is straight. Additionally, there is an _**Elevation**_ attribute that indicates how steep the slope is, marked with a positive integer.

* _**Dropping**_: indicates that the interval marked from the start coordinate, reflected by the attributes _**startPosGE**_ or _**startPosGT**_, to the finish coordinate, marked by the attributes _**finalPosLT**_ or _**finalPosLE**_ is a downward change of slope (descent). The direction of the descent is coded exactly the same as the direction of the rise.

Unlike straight lines and curves, the changes in gradient can be made up of several internal fragments. Thus, in the same ascent or descent there can be both curves and straights. These fragments are coded with _**PX**_ identifiers, where _**P**_ is an abbreviation for Part and _**X**_ is the fragment number of the rise or fall.

Finally, for each of the fragments of the circuit, it is specified which are the decorative elements to be drawn. This information is represented by the following nodes:

* _**SpriteNearLeft**_: this node represents the elements that appear near and to the left of the road.
* _**SpriteNearRight**_: this node reflects the elements that appear near and to the right of the road.
* _**SpriteFarLeft**_: This node represents the elements that appear far away and to the left of the road.
* _**SpriteFarRight**_: This node represents elements that appear far away and to the right of the road.

The previous nodes, to represent the decorative elements, have the following properties:

* The _**Each**_ node reflects how often that element should be shown in the interval.
* The _**Offset**_ node indicates the distance at which the element appears from the road. If the offset takes a positive value, it moves away from the road. If it takes a negative value, it is closer to the road, and if it takes a value of 0.0, it is stuck to the edge. If it takes a random value, it appears in a random position. 
* The _**Code**_ node indicates the identification code of the decorative element on the map.

The _**CheckPoint**_ node is used to indicate the control points in the scenarios. As with the decorative elements, the _**Offset**_ node indicates at what distance the checkpoint appears from the road. The _**Position**_ node marks the exact point in the interval where the checkpoint appears. Unlike normal decorative elements, checkpoints only appear once. Finally, the _**Code**_ node marks the identification code of the checkpoint on the map.

An important aspect to emphasize is that not only the individual configuration of the scenarios is possible. It is also possible to configure all scenarios at the same time in a specific game mode. Within the folders _**World Tour**_, _**Out Run**_, _**Pole Position**_, _**Driving Fury**_ and _**Demarrage**_, located in the directory _**GameModes**_, accessible from the main folder _**Data**_, there is a folder called Configuration that contains a file in XML format where the general configuration aspects of all the scenarios of a mode are saved. Such configuration aspects are the width of the road, the number of lanes it has and its thickness.

The syntax of the XML file is extremely simple. First you specify the XML version and the character encoding of the file. Then there is the main node of the file, called _**Configuration**_, where the properties are specified as such. Next, there are the following nodes:

_**Width_road**_: represents the width of the road. It should take positive values, preferably between 1000 and 3000. The units do not express magnitude of length or distance, it is an invented metric.

_**Number_tracks**_: represents the number of lanes into which the roadway should be divided. All of them of equal size.

_**Rumble_limit**_: represents the limit of thickness of the lines that represent the lanes of the road.

It is important to bear in mind that although the range of values for each factor is quite wide, not all combinations render a correct landscape, but it can be distorted. For this reason, it is recommended that you use settings similar to those provided by default.

