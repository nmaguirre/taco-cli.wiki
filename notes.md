# Setup Notes

TACO-CLI uses Maven. Since it uses several projects that are not available in Maven repositories, a Nexus manager is used, installed in felipe.dc.exa.unrc.edu.ar. This manager will need to be accessed through an SSH tunnel, due to traffic restrictions to reach the manager.

TACO-CLI uses Java 7.

To clone your own local setup, do the following:

1. Clone the taco-cli repository
2. Connect through an ssh tunnel to the repository manager Nexus at felipe.dc.exa.unrc.edu.ar (e.g., ssh -L 9000:localhost:8081 myusername@felipe.dc.exa.unrc.edu.ar)
3. Import the taco-cli project into Eclipse. It's a Maven project.
4. Make sure you are using Java 7 in the project.
5. To build the stand-alone jar package (all dependencies included), do Run As --> Maven install. The jar will be left in the target folder of the project.

The project includes a shell script to run taco-cli and hide unnecessary detailed output. It's located in the src/main/resources/scripts folder of the project. The project also includes some basic examples, in src/main/resources/examples.

 