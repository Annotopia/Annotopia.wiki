Welcome to the Annotopia wiki!

Cloning Annotopia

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