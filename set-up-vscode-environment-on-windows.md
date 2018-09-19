## Required applications
In order to set up a windows development environment for EmptyEpsilon, you need to install the following applications.  
These applications (as do most free windows tools) can be installed using [Chocolatey](https://chocolatey.org/) to save the trouble.
* [Git](https://git-scm.com/download/win).  
[This](https://tutesfornewdevelopers.wordpress.com/2017/08/27/git-windows/) tutorial seems reasonable, except that I chose `openSSL` instead of `Windows Secure Channel`, assuming openSSL will be better documented and addressed in mainstream git-related tutorials.  
Speaking of, you should also [create an SSH key and connect it to your github account](https://help.github.com/articles/connecting-to-github-with-ssh/).    
Also, [configure your git](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)  
Verify installation of git by using it in a new command prompt: `git --version` should print something like `git version {...}`  
Also, [verify ssh connection to github](https://help.github.com/articles/testing-your-ssh-connection/)

* [CMake](https://cmake.org/download/) version 3.12.2 at least.  
Verify installation of cmake by using it in a new command prompt: `cmake --version` should print something like `cmake version 3.12.2`  
Cmake is basically 'yo-dog I hear you like build configurations so here's a build configuration system to configure your build configuration system'. It compiles  3rd party build configurations from its own build configurations.
* [ninja](https://ninja-build.org/).  
Verify installation of ninja by using it in a new command prompt: `ninja --version` should print something like `1.7.2`  
Ninja is a build tool. If you want to use more standard build tools, you can choose to use visual studio (not vscode) build tool, or makefiles. Just download, install and [configure](https://vector-of-bool.github.io/docs/vscode-cmake-tools/configuring.html?highlight=ninja#a-crash-course-on-cmake-s-configuration-process) accordingly.
* [vscode](https://code.visualstudio.com/) with these [extensions](https://code.visualstudio.com/docs/editor/extension-gallery): 
  * [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
  * [CMake Tools](https://marketplace.visualstudio.com/items?itemName=vector-of-bool.cmake-tools) 
  * [CMake Tools Helper](https://marketplace.visualstudio.com/items?itemName=maddouri.cmake-tools-helper)
  * [vscode-lua](https://marketplace.visualstudio.com/items?itemName=trixnz.vscode-lua)

## Set up workspace files
* make a folder, we'll call it `workspace`
* clone EmptyEpsilon, SeriousProton into workspace
```
workspace> git clone git@github.com:amir-arad/EmptyEpsilon.git
Cloning into 'EmptyEpsilon'...
{...}
workspace> git clone git@github.com:daid/SeriousProton.git
Cloning into 'SeriousProton'...
{...}
```
* `workspace` should now have two subdirs : `EmptyEpsilon`, `SeriousProton`. Verify this using `dir` command:
```
workspace>dir /w
{...}
[.]                      [..]  
[EmptyEpsilon]           [SeriousProton] 
{...}
```
* download [SFML 2.5.0 for windows 32 bit](https://www.sfml-dev.org/files/SFML-2.5.0-windows-gcc-7.3.0-mingw-32-bit.zip) and extract it to `workspace`
* `workspace` should now have three subdirs : `EmptyEpsilon`, `SeriousProton`, `SFML-2.5.0`
* download [MinGW-W64 GCC-7.3.0 i686-win32-dwarf](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/7.3.0/threads-win32/dwarf/i686-7.3.0-release-win32-dwarf-rt_v5-rev0.7z) and extract it to `workspace`.  
notice that this version has to exactly match the version used to build SFML, so if at some point you update one you'd need to update the other. SFML usually provide good reference for that in their downloads page.
* `workspace` should now have four subdirs : `EmptyEpsilon`, `SeriousProton`, `SFML-2.5.0`, `mingw32`
* download [drmingw for windows 32 bit](https://github.com/jrfonseca/drmingw/releases/download/0.8.2/drmingw-0.8.2-win32.7z) and extract it to `workspace`
* `workspace` should now have five subdirs : `EmptyEpsilon`, `SeriousProton`, `SFML-2.5.0`, `mingw32`, `drmingw-0.8.2-win32`

## Set up workspace configurations
* open a new vscode window, you should see a welcome message.
* in vscode, choose `file > Add Folder to Workspace` and choose the `workspace\EmptyEpsilon` folder.
* in the bottom blue bar you'll see a bug icon. click it.
* at the top of the window, a selection list will appear, prompting you to select a kit choose `local mingw32`. you will only have to do this once.
* after some crunching (setting up the build environment), another selection list will appear at the top, prompting you to select a build target to debug. choose `EmptyEpsilon`. 
* the code will then compile. you will see a lot of action in the console tab, and then EmptyEpsilon will run in debug mode. how awesome is that? 😎 

## debugging EmptyEpsilon
Read the [Known Limitations](https://code.visualstudio.com/docs/languages/cpp#_known-limitations) of debugging C++ in vscode, and remember you're using MinGW. a particularly non intuitive detail to remember : 
> To set a breakpoint when the application is running {...} press Ctrl-C in the application's terminal.