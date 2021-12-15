This page describes how to use the Ant _build.xml_ file to build the Magic Lantern IDE for the J2SE platform.

# **Table of Contents**
* [Linux Build Environment](#linux-build-environment)
* [Windows Build Environment](#windows-build-environment)

# **Linux Build Environment**

On Linux, make sure to install the ant libraries:

````
sudo apt update
sudo apt install ant ant-contrib
````

## **Generate Ant build.xml Configurations**

These instructions use the Eclipse environment to build the Jars. Because Eclipse may be installed in different locations for individual, local development platforms, the _build.xml_ file must first be created for the project. Use the [Ant build.xml File Generation](https://github.com/magic-lantern-studio/mle-documentation/wiki/Ant-build.xml-File-Generation) instructions to generate an Ant build configuration.

> :information_source: **Note**: The must be done for each of the Java projects.

## **Build com.wizzer.mle.math** Jar

The following instructions will build the project, if necessary, and then create the **mlmath.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Core/math/java/com.wizzer.mle.math
ant create-jar
````

## **Build com.wizzer.mle.runtime** Jar

The following instructions will build the project, if necessary, and then create the **mlert.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Core/mlert/java/com.wizzer.mle.runtime
ant create-jar
````

## **Build com.wizzer.mle.parts** Jar

The following instructions will build the project, if necessary, and then create the **parts.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/base/java/com.wizzer.mle.parts
ant create-jar
````

## **Build com.wizzer.mle.parts.actors** Jar

The following instructions will build the project, if necessary, and then create the **actors.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/actors/java/com.wizzer.mle.parts.actors
ant create-jar
````

## **Build com.wizzer.mle.parts.mrefs** Jar

The following instructions will build the project, if necessary, and then create the **mrefs.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/mediaref/java/com.wizzer.mle.parts.mrefs
ant create-jar
````

## **Build com.wizzer.mle.parts.props** Jar

The following instructions will build the project, if necessary, and then create the **props.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/props/java/com.wizzer.mle.parts.props
ant create-jar
````

## **Build com.wizzer.mle.parts.roles** Jar

The following instructions will build the project, if necessary, and then create the **roles.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/roles/java/com.wizzer.mle.parts.roles
ant create-jar
````

## **Build com.wizzer.mle.parts.sets** Jar

The following instructions will build the project, if necessary, and then create the **sets.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/sets/java/com.wizzer.mle.parts.sets
ant create-jar
````

## **Build com.wizzer.mle.parts.stages** Jar

The following instructions will build the project, if necessary, and then create the **stages.jar** file in _$MLE_HOME/lib/java/runtime_.

````
cd $MLE_HOME/Parts/stages/java/com.wizzer.mle.parts.stages
ant create-jar
````

# ** Windows Build Environment**

TBD
