The Moving Teapot Title is a smoke test for Magic Lantern. This page discusses how to build the title and run it using the Magic Lantern Rehearsal Player.

## Table of Contents
* [Build the Moving Teapot Title](#build-the-moving-teapot-title)
* [Execute the Moving Teapot Title](#execute-the-moving-teapot-title)

# Build the Moving Teapot Title

These instructions are used to build the Moving Teapot demo for the Rehearsal Player. 

  1. Use _$MLE_HOME\Titles\mtea\build\msvc10\mtea.sln_ to build the Moving Teapot demo using Visual Studio 2010. The Rehearsal Player only requires the SpinnerActor component to be built since we will not be executing a mastered title. 
  2. Building the Moving Teapot Title for the Rehearsal Player does not involve mastering the title. A Digital Playprint, as discussed in _"$MLE_HOME\Titles\mtea\src\Readme.txt"_, is not required. The Rehearsal Player uses the Digital Workprint directly. 

# Execute the Moving Teapot Title

To run from a command shell: 

  1. Make sure that _$MLE_HOME\bin_ and _$MLE_HOME\bin\rehearsal_ are in your PATH 
  2. cd _$MLE_HOME\Titles\mtea\src_
  3. run _"player mtea.dwp"_
  4. you should see a rotating teapot with an SGI texture map. 
