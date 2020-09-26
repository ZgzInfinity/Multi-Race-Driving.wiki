&nbsp;

<p align="center">
    <img src="https://i.ibb.co/bbHSK8h/logo.png" alt="Logo" width=200 height=200>
  </a>
</p>

&nbsp;

# Welcome to the Multi Race Driving wiki!

_**Multi Race Driving**_ is a general and customized platform for racing games with 2.5d graphics. This platform has been has been designed using **C++** as a high-level programming language and **SFML**, a simple interface to the various components of your PC, to ease the development of games and multimedia applications. 

&nbsp;

## 1. Getting started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

### Prerequisites

To run successfully _**Multi Race Driving**_, you must comply following requeriments:

* A version of **Windows** with 64-bit architecture.
* If you want to run it in **MAC** or **Linux**, currently you have to have installed **WineHq 5**.
* Download **SFML** and **RapidXML** from the links provided previously.
* Install **MinGW** in your computer to compile and run the code.

&nbsp;

### Compilation

In order to compile the code you have to do the following instructions:

* Clone or download this repository with all its content.
* Open Codeblocks and create a C++ project in the same folder of the repository. 
* Add all the all the source (.cc and .cpp) and interface (.h) files provided in the repository.
* Configure SFML in Codeblocks like it is indicated in the following [tutorial](https://www.sfml-dev.org/tutorials/2.1/start-cb.php).
* Add all the _.dll_ files with option _-d_ of SFML in the Debug folder for run the project in Debug mode. If you want to run the code project in Release mode you have to add the _.dll_ files without _-d_ option to the Release folder of the project. This step must be done only if you choose dinamic compilation of the libraries. If you choose static compilation, which is explained in the tutorial too, please omit this step.

&nbsp;

### Execution

In order to execute _**Multi Race Driving**_, you can do any of the following options:

* Execute the .exe file generated when you compile the project in your computer.
* Download the executable file provided in the Release section of the repository. This executable has been linked statically with both **MinGW** and **SFML** dependencies, so you don´t have to install anything.

&nbsp;

## 2. Software used

To carry out the development of _**Multi Race Driving**_ the following software has been used:

* The IDE for C++ programming [Codeblocks](http://www.codeblocks.org/), version 17.12.
* The API of [SFML](https://www.sfml-dev.org/download.php), version 2.5.1, which can be downloaded in the following link
* The XML parser library [RapidXML](http://rapidxml.sourceforge.net/).
* [Boreas](https://github.com/aeri/Boreas), a C++ implementation of the Linda framework under **GPL-3.O License**.

&nbsp;

## 3. Outstanding features

* Five racing games where the player can play in a solo adventure.
* Multiplayer mode to play with up to four people, randomly or with friends.
* Multiple cars available in different colours.
* Realistic and spectacular graphics in 2.5D.
* Compatible with many screen resolutions.
* Fantastic soundtracks and SFX fully customizable.
* Various difficulty levels.
* Numerous types of artificial intelligence integrated.
* Configuration of the controllers customizable.
* Completely new maps available.
* Fully customisable GUI.

&nbsp;

## 4. Controllers

These are the default controllers of the simulator, but you can change them whenever you want:

* Acceleration: Left Control.
* Braking: Left Alt.
* Turning left: Left arrow of the cursor.
* Turning right: Right arrow of the cursor.
* Select an option: Enter.
* Change the soundtrack which is been sounding during the game: Z.
* Exit the game during the navigation in the interface, pause the game while the player is driving: Esc.

&nbsp;

## 4. Author

* [ZgzInfinity](https://github.com/ZgzInfinity)

&nbsp;

## 5. License

Code is released under the GNU General Public License v3.0.

&nbsp;

## 6. Documentation

In order to know more information about what _**Multi Race Driving**_ can offer to you, please go to the following pages of the wiki.
