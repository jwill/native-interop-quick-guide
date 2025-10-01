# Case Study / Best Practices Converting A Plugin

1. Initial problems - age of project 
- Old flutter version
- Old architecture for Gradle on the Android side.....usually this doesn't matter but Java libraries have specific versions that they are built on
and that may be different that the maximum version the underlying version of gradle supports because an Gradle expecting Java 11 can't understand Java 17 or 21 libraries

2. Had to update the project first before doing any work that touched Java because of the Java/Gradle matrix

3. The simplest way is to
