The Annotopia external configuration file ([Annotopia-config.properties](https://github.com/Annotopia/Annotopia/blob/master/Annotopia-config.properties)) allows to externalize the configuration of the Annotopia server so that the code does not have to be re-build after each configuration change.

What follows will need to be places in the same `Annotopia-config.properties` file. 

**Note: The file will need to be placed in the server classpath to be read at startup**.

#### This server details

	# This server location/details
	# ----------------------------------------------------------------
	grails.server.protocol=http
	grails.server.port.http=8090
	grails.server.host=localhost
	grails.server.port.https=
        
#### Storage systems properties

	# MySQL
	# ----------------------------------------------------------------
	dataSource.username = root
	dataSource.password = passwordhere
	dataSource.url = jdbc:mysql://localhost/Annotopia?useUnicode=true&characterEncoding=UTF-8

	# Virtuoso triple store
	# ----------------------------------------------------------------
	annotopia.storage.triplestore.host=jdbc:virtuoso://localhost:1111
	annotopia.storage.triplestore.user=dba
	annotopia.storage.triplestore.pass=dba

	# The Named Graph storing annotation provenance metadata
	annotopia.storage.uri.graph.provenance=annotopia:graphs:provenance


#### Customization of Users/Groups/Systems plugins

	# Customization Persons properties
	# - hide: will hide the property in the application
	# - missing or any other value: will show the property
	# ----------------------------------------------------------------
	org.commonsemantics.grails.persons.model.field.title			= hide
	org.commonsemantics.grails.persons.model.field.firstName		= hide
	org.commonsemantics.grails.persons.model.field.middleName		= hide
	org.commonsemantics.grails.persons.model.field.lastName			= hide
	org.commonsemantics.grails.persons.model.field.country			= hide
	org.commonsemantics.grails.persons.model.field.affiliation		= hide
	org.commonsemantics.grails.persons.model.field.uris     		= show

	# org.commonsemantics.grails.persons.model.fields.mandatory		= ['firstName','lastName','affiliation','country']

	# Customization Softwares properties
	# - hide: will hide the property in the application
	# - missing or any other value: will show the property
	# ----------------------------------------------------------------

	org.commonsemantics.grails.software.model.fields.mandatory		= ['name','ver']

	# Customization Groups properties
	# - hide: will hide the property in the application
	# - missing or any other value: will show the property
	# ----------------------------------------------------------------
	org.commonsemantics.grails.groups.model.field.name      		= show
	org.commonsemantics.grails.groups.model.field.shortName			= show
	org.commonsemantics.grails.groups.model.field.description		= show

	org.commonsemantics.grails.groups.model.fields.mandatory 		= ['name','description']

	# Customization Systems properties
	# - hide: will hide the property in the application
	# - missing or any other value: will show the property
	#org.commonsemantics.grails.systems.model.field.secretkey		= hide

#### JSON-LD references
These are used to generate and consume JSON-LD content

	# JSON-LD references
	annotopia.jsonld.openannotation.context=https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json
	annotopia.jsonld.openannotation.framing=https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAFrame.json
	annotopia.jsonld.annotopia.context=https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json
	annotopia.jsonld.annotopia.framing=https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaFrame.json
	annotopia.jsonld.annotopia.framinglight=https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaFrameLight.json

#### Branding	

	# Branding displaying details
	annotopia.general.about.title = Annotopia
	annotopia.general.about.link = http://annotationframework.org
	annotopia.general.copyright.label = Mass General Hospital
	annotopia.general.copyright.link = http://annotationframework.org



