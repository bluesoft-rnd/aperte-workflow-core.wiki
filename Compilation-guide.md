This article presents a way to compiling aperte-workflow. If you don't want to build it yourself you can check our [[Quick Start Guide]].
# Setting required repositories
Due to internal constraints information about Maven repositories cannot be stored inside main pom.xml. Therefore it has to be added manually to your [[Maven settings | http://maven.apache.org/settings.html]] file located in `${user.home}/.m2/settings.xml`. For more details visit page [[Setting up development environment with Apache Maven]].

# Compilation
To build aperte-workflow you have to call `mvn install` from root folder of the project.