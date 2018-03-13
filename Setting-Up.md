_Remember that the prerequisites for VFrame are SFML (2.4 or higher), all the external libraries that depend on SFML for Graphics, Sound, Text, Network and Main as well as the GL Extension Wrangler (or GLEW for short). The latter is only required if you wish to use the 3D graphics system, otherwise, you need to set the pre-processor definition VFRAME_NO_3D in the VFrame project._

# Example with CMake

This will use the CMake GUI, in case you are new to CMake or are not a fan of the command line tool:
1. Clone the Github project.
2. Set both the source code and where to build the binaries to the path of the GitHub project (this is so you can keep both the Example and the VFrame in the same location as the project).
3. Select Configure, and select which IDE you want to generate the project too. This will configure the project from the CMakeLists so CMake will have everything needed to generate the project.
* If CMake cannot find one or any of the required libraries, you need to tell CMake where they are located. Add the paths for SFML, the SFML external libs and GLEW to the entry CMAKE_PREFIX_PATH. If done correctly it should configure.
* If you want to build with SFML’s static libraries, you need to add a BOOL entry called SFML_STATIC_LIBRARIES and set it to true. 
* If you need to statically link GLEW, you can only do it manually after you generated the project. You’ll also need to add the GLEW_STATIC pre-processor definition to the vigilante project to link successfully. To avoid linking GLEW altogether, you need to add the VFRAME_NO_3D pre-processor definition to the vigilante project.
4. Select Generate. If done successfully you should find the main project file for VigilanteGameFramework for the IDE you set up during Configuration.
5. Open up the project, select which build mode to do (Debug/Release), make sure the BUILD ALL project is selected and compile. If successful, run the vigilantedemo.
a. If it compiles successfully but doesn’t start up immediately, this could be because either the Assets folder and/or all the library files need to be in the same location as the build.

![Vigilante Source Code set up in CMake GUI.](Setup/CMake.png)

# Setting up your Own Project
This will be done using Visual Studio, but this same process can be done with any IDE if you know how it works:
1. Create your project.
2. Set the header locations and link the libraries for SFML. SFML’s tutorial can explain this part better than myself.
* If you want the 3D graphics, you also need to reference GLEW in your project by adding the header location and linking the library. To link it statically, the same steps mentioned in 3c of the CMake instructions need to be applied.
3. Link the vigilante.lib that was built in the previous instructions and include the location of the Vigilante Game Framework to access the headers. 
* Alternatively, add all the cpp and header files (including the ones in the depend/ subdirectory) from the VFrame to your project, and only include the header location. The latter would add to your compile time and make your project file much larger, but you can have less issues linking libraries and you can set the pre-processor definitions to one project instead of two. For Visual Studio I keep all the VFrame specific files in a filter called VFrame, so it’s out of the way of the game projects.
4. Create a main.cpp and a class (.h and .cpp), we’ll use PlayState as an example.
5. In PlayState.h, include VState.h and create a class called PlayState that inherits publicly from VState:

`#pragma once`
`#include <VFrame/VState.h>`

`class PlayState : public VState`
`{`
`public:`
	`typedef VState VSUPERCLASS;`
	`PlayState() = default;`
`};`

6. In main.cpp, include both VGame.h and PlayState.h, create a main function that will create a new VGame object, and call the Run function, adding in the parameter the title of the game, a new PlayState() object and the dimensions of the game window:

`#include <VFrame/VGame.h>`
`#include "PlayState.h"`

`int main()`
`{`
`VGame* game = new VGame();`
`return game->Run("Vigilante Framework Game", new PlayState(), 1280, 720);`
`}`

7. Compile your project, and assuming there are no errors, run the game and you should see a blank window. Congratulations! Your game is running through the Vigilante Game Framework!

![Working Blank Project.](Setup/Blank.png)