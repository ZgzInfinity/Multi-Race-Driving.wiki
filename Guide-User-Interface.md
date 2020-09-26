# Guide User Interface

The _**Multi Race Driving**_ interface consists of a wide variety of menus through which the player can navigate and perform various actions. The aesthetics and appearance of the menus that make up the simulator's GUI are very similar to those used in a C++ remake of the video game [_**Out Run**_](https://github.com/ZgzInfinity/OutRun), an open source project licensed under the GPL-3.0. Each menu has an XML file where aspects such as the content of the texts, the font used, the background images or even the colours can be freely modified by the players.

## Configuration of the GUI

This last section of this appendix describes in a more comprehensive way the mechanism to be followed in order to configure the menus that make up the _**Multi Race Driving**_ GUI. It emphasizes the fact that although all the menus have a very similar aesthetics and appearance, there are always some differences between them since they do not show players the same information.

Given this reality, we have tried to ensure that all the XML configuration files have a syntax that is easily understood by players, especially those who wish to modify the GUI. The following is an example of a configuration file for the single player game mode selection menu.

The configuration menus are located in the _**Menus**_ directory, accessible from the main folder of the simulator file system, called _**Data**_. There are several subfolders in this folder. Each of them corresponds to a specific menu in the GUI. The directory searched for in this example is _**GameModesMenu**_. Within each of these folders, including the one now mentioned, there are two subfolders called _**Images**_ and _**Configuration**_, where the images to be used in the menu and the XML configuration file of that menu are stored, respectively. The configuration file has the syntax explained below.

The first of these is the _**Background**_ node where you must specify the path of the image you wish to use as the menu background. Next is the _**MenuPanel**_ node, which reflects the main square of the menu in which all the contents of the menu appear. This node has two descending nodes, _**Background**_ and _**ColorBorder**_, where you specify the path of the panel background image and the color of the border, in _**RGB**_ format.

Next, there is the _**Title**_ node, which contains all the information regarding the menu title, located in the upper central part. This node has the following configuration aspects:

* _**Content**_: this node allows you to modify the content of the menu title.
* _**Font**_: this node controls the font with which the text of the menu title is written.
* _**ColorText**_: contains the RGB colour of the letters in the title.
* _**ColorBorder**_: manages the colour of the title border.

Then there is the _**DescriptionPanel**_ node, present in all those menus where an information panel appears, as in this case or for example the player mode selection menu. In this panel you can set the internal colour and the border colour, which are marked by the _**ColorPanelInside**_ and _**ColorPanelBorder**_ nodes, both in _**RGB**_ format, respectively.

Next, there is the _**MenuButtons**_ node where all the information regarding the menu buttons resides. Obviously this node and all the configuration aspects derived from it are only available in the menus with buttons. The _**Font**_ node is used to configure the font in which the text for the different buttons is to be written, and the _**ColorFont**_ node is used to color code the text in _**RGB**_ format.

Once the general attributes of the buttons have been processed, the specific attributes of each one will be explained. The different buttons have been integrated within the Buttons node, as a list, where the _**BX**_ type nodes represent the different menu buttons, where _**X**_ is a correlative numerical code to identify each button. The specific aspects of each button to be modified are those detailed below:

* _**Content**_: as in the title, this field represents the content of the button's text.

* _**InitialState**_: this node represents the initial state of the button (selected or not selected), expressed by a 1 or a 0 respectively.

* _**Colors**_: in this node the two possible colours that a button can have based on its state are marked. Thus, node _**C1**_ expresses in _**RGB**_ format the color when the button is not marked, and node _**C2**_ marks the colour when the button is selected.

* _**Description**_: this is an optional node that represents the description of the meaning of each button. It only appears in menus that have a descriptive panel, hence it is optional. The description is divided into different parts, marked by the _**DX**_ node, where _**X**_ is the identifier of each description fragment. These nodes are only used in order to better structure the description in smaller lines instead of putting it on a single longer line. The simulator processes the different parts and puts them together into a single one automatically.

If the players want to modify the aspects of any menu they only have to access the corresponding XML configuration file, change the values that the nodes take and save the changes in the file. At the time of starting, the simulator will take care of processing them automatically through the menu generation module. At this point, captures of the recently explained XML document are shown.



