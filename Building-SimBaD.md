## Building on Linux
### Download required components
Make sure you have all the required components on your system. You can either use the packet manager in your system or build them by yourself.
* [cmake](www.cmake.org) tool,
* [Boost](www.boost.org) library,
* [Qt](qt-project.org) library (QtCreator not required).
You also need a C++ compiler that supports the C++11 standard. The project was tested on GCC in version 4.8 and 4.9.
### Download the source code

### Compile the program
First, go to the project directory by executing a command `cd project-dir`, where _project-dir_ should be substituted by the path to the directory with the project

In next step run _cmake_ to prepare the makefiles. This can be done with command `cmake CMakeLists.txt`.

To compile all modules the following command needs to be executed

`make all`
 
Building the project might take few minutes to complete. When it finishes both GUI and CLI subprojects can be executed. 

For advanced build configurations, f.e. to disable some components from being build please refer to the [cmake documentation](www.cmake.org/documentation).

