Annotopia is a project composed of several different Grails modules. To make your (and our) life easier we wrote a shell script that take care of the cloning and the organization of all the needed modules:

##### Annotopia Cloning Shell Script

	#!/bin/sh
	# Cloning the full Annotopia
	echo " Cloning Annotopia"
	echo "-------------------"
	mkdir AnnotopiaInstance
	cd AnnotopiaInstance
	git clone https://github.com/Annotopia/Annotopia.git
	git clone https://github.com/Annotopia/AtDataCruncher.git
	git clone https://github.com/Annotopia/AtSmartStorage.git
	mkdir commonsemantics
	cd commonsemantics
	git clone https://github.com/commonsemantics/CsCommons.git
	git clone https://github.com/commonsemantics/CsAgents.git
	git clone https://github.com/commonsemantics/CsUsers.git
	git clone https://github.com/commonsemantics/CsGroups
	git clone https://github.com/commonsemantics/CsSystems.git
	git clone https://github.com/commonsemantics/CsSecurityDashboard.git
	git clone https://github.com/commonsemantics/CsOauth.git
	cd ..
	cd ..
	echo " Annotopia Cloned"
	echo "-------------------"

**Note**: In principle not all the modules are necessary for Annotopia to work. It is also possible to configure Annotopia in a lighter mode. 

##### Building Annotopia
Once completed the above script (and making sure that Grails 2.2.1 is installed) it is sufficient to run the following:

        #!/bin/sh
        cd AnnotopiaInstance
        cd Annotopia
        grails war

The war file will be in the directory **AnnotopiaInstance/Annotopia/target**