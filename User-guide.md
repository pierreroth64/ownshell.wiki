### Introduction

ownShell library lets you define your own tree of shell commands. You can create `ShellModules` that are containers for `ShellCmds` and other `ShellModules`

One defined, your own shell will look like a filesystem where directories correspond to `ShellModules` and files to `ShellCmds`:

    / root
       |_ + module1
       |       |_ + submodule1
       |       |        |_ Command1
       |       |        |_ Command2
       |       |_ Command3
       |_ + module2
       |       |_ Command4
       |_ Command5

              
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