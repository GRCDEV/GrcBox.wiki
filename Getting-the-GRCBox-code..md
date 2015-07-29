# Getting the code
To get the code simply clone this repository by:
```
$ git clone git@github.com:GRCDEV/GrcBox.git
```
The GRCBox architecture is divided in different directories.
Each directory contains the following data:

* /GrcBoxCommon: This directory contains the common client/server libraries, basically the rest resources and the common types. It is an Eclipse Java Project.

* /NMDBusInterface: This directory contains a set of java libraries created using intronspection on the NetworkManager Dbus tree. Only the GrcBoxServer depends on it. It is an Eclipse Java Project

* /lib: this projects contains the required external libraries. It is rarely updated and is used only to avoid to have to collect each library from its own repository.

* /GrcBoxServer:The actual server that must run into the GrcBox in order to provide communication between smartphones in different vehicles.

* /GrcBoxLib: This directory contains an Android Library that simplifies the use of the GrcBox for developers of Android Applications.

* /AndroidRules: This directory contains an Android application that allows to check the status of the GRCBox and define new rules. It can be used as example on how to interact with the GrcBoxLib. It is an Eclipse Android Project, hence you will need the Android plug-in to import it.


Other pages of this Wiki:

* How to compile and install the GRCBoxServer in a RaspberryPi

* How the GRCBoxServer works

* How to create your own GRCBox aware application


