# Setup Notes

TACO-CLI uses Maven. Since it uses several projects that are not available in Maven repositories, a Nexus manager is used, installed in felipe.dc.exa.unrc.edu.ar. This manager will need to be accessed through an SSH tunnel, due to traffic restrictions to reach the manager.

TACO-CLI uses Java 7.

1. Import projects dynalloy4, jdynalloy and comitaco.
2. Create a Maven project taco-cli in Eclipse, using ar.edu.unrc.exa.dc as groupid, and taco-cli as artifact.

 