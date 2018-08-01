### Introduction

ownShell library lets you define your own tree of shell commands. You can create `ShellModules` that are containers for `ShellCmds` and other `ShellModules`

Once defined, your own shell will look like a filesystem where directories correspond to `ShellModules` and files to `ShellCmds`:

    / root
       |_ + module1
       |       |_ + submodule1
       |       |        |_ Command1
       |       |        |_ Command2
       |       |_ Command3
       |_ + module2
       |       |_ Command4
       |_ Command5

**Calling a command**

    your_shell> module1 submodul1 Command1 arg1 arg2 ...
    your_shell> module2 Command4 arg1 arg2 ...
    your_shell> Command5 arg1 arg2 ...

**Getting help for a command**

    your_shell> help module2 Command4

**Getting help for a module**

    your_shell> help module2
    your_shell> module2

**Getting top help**

    your_shell> help

### How to create your own shell command

You just have to inherit from `ShellCmd` and overload the `string ShellCmd::run(vector<string> args)` method. A very simple command (ignoring passed args) could be:

    #include "ownshell.h"
    using namespace std;
    using namespace ownshell;

    class MyShellSuccessCmd : public ShellCmd {
        public:
            MyShellSuccessCmd(ShellEnv* env, string name, string description):  ShellCmd(env, name, description) {};
            virtual string run(vector<string> args) {
                 args = args; /* to avoid warnings */
                return "good ! :-)";
            };
    };

    /* Note: you do not need a ShellEnv */
    MyShellSuccessCmd* success_cmd = new MyShellSuccessCmd((ShellEnv* ) NULL,
                                                           "success",
                                                           "success command that returns 'good'");
              
### How to build

The ownShell build is based on [CMake](http://www.cmake.org/). Follow these steps to generate the **libownshell.a** static library.

    git clone https://github.com/pierreroth64/ownshell.git
    cd ownshell
    cmake .
    make

### How to link with your app

Once you've got the libownshell.a archive, you have to build your app an link with it. Here's a simple **CMakeLists.txt** file that does the trick (just have to replace `<path/to/ownshell>` with the full path where your cloned the repo)

    cmake_minimum_required (VERSION 2.8)
    project(your_project)
   
    set(OWNSHELL_SOURCE_DIR <path/to/ownshell>/src)
    include_directories(${OWNSHELL_SOURCE_DIR})
    add_definitions(-Wall -Wextra)
   
    set(OWNSHELL_ARCHIVE "${OWNSHELL_SOURCE_DIR}/libownshell.a")
    add_library(libownshell STATIC IMPORTED)
    set_property(TARGET libownshell PROPERTY IMPORTED_LOCATION ${OWNSHELL_ARCHIVE})

    # Here's your app
    add_executable(your_app.bin your_app.cc)
    target_link_libraries(your_app.bin libownshell)

### Examples

Check the `<path/to/ownshell>/examples` directory for some shell apps examples