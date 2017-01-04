Here, in Handmade FTW Wiki, I will try to address important questions about using the library:

## How to setup the environment for my workspace?
- It is as simple as cloning the project and creating an environment variable called **HFTW_PATH** pointing to the root directory of the library.

## How to create new project using your workspace style?
1. Create folder containing all your new **hftw** style projects.
1. Append the folder to your **%PATH%** environment variable.
  1. **OR** Create single project folder and copy all the tools from `hftw tools\` folder to the project folder. Then skip to 5.
1. Copy tools from `hftw tools\` folder to the newly created directory. (Except __updocs.scr__)
1. Create new folder containing your project. Let's call it **example**.
1. Make sure you have Microsoft Visual Studio 2015 14.0 x64 installed.
1. If not, edit **msvc.bat** to suit your tools.
1. Create **build.bat** batch file containing the following script formula:
	```
	@echo off
	set LIBS="<used libraries to link against>"
	
	if not exist build mkdir build
	pushd build
	msvc.bat ../<source file name> <D -- Debug Mode; R -- Release Mode> %LIBS%
        OR if msvc.bat is not in %PATH% but in project's root directory:
        ../msvc.bat ../<source file name> <D -- Debug Mode; R -- Release Mode> %LIBS%
	popd
	
	Example:
	set LIBS="kernel32.lib user32.lib gdi32.lib opengl32.lib"
	
	if not exist build mkdir build
	pushd build
	msvc.bat ../example_main.c D %LIBS%
	popd
	```
8. Create any additional batch files to improve your productivity, as you see fit.
9. Include __hftw.h__ header file in your **example_main.c** to start using the library.

## How to use this library in an existing Visual Studio project.
1. Add hftw to your include directories / add hftw to your project and include all header files.
1. Copy all preprocessor warning directives from variable __WARN__ in __msvc.bat__ to __C/C++__ -> __Command Line__.
1. (Optional) Copy __OPTS__ directives in __msvc.bat__ to the same place if required, or update project accordingly.
1. (Optional) Add additional linked libraries to your __Linker__ -> __Input__ -> __Additional Dependencies__.