**Must?** Tag, Archive,Checks


	Cocoa-directives --> Loads directives.json			
        Project infos and project reference (using Xcodeproj lib)					
        Load submodules as tagger, archiver and checker
        Command has to match with the right component (`ccd tag` calls tag component. "Super" commands
	are ccd defined commands that don't call directly the component due to a multiple component need)
									



## JSON STRUCTURE
JSON doesn't contain project informations, but only the xcodefile name (as a workspace or a project)
It will be splitted in multiple objects to make it more extensible


    {
        "xcodefile":"file.xcodeproj/.xcworkspace",
        "version":"0.0.1",	/* If you leave it empty or you delete this voice, the script will take the version number from plist file */
        /* Starting tag object */
        "tag-infos": {
            "repo-infos": {
                "engine":"git",
                "url":"url for clone or for checkout",
                "credentials":{
                    "username":"dalu93",
                    "password":"my-pass"
                }
            },
            "path":{
                "source":"master or complete URL to trunk",
                "destination":"only for svn: url to tags path",
                "tag-name":"Appending the version number to the end: tag-name+version"
            },
            "pre-tag-hooks":[],
            "post-tag-hooks":[]
        },
        /* Starting archive object */
        "archive-infos":{
            "target":"release target name",
            "pre-archive-hooks": ["ruby file path", "ruby file path"],		/* are those the checks? what do you mean with Checks? */
            "post-archive-hooks": ["ruby file path", "ruby file path"]
        }
    }


Ruby included files can read properties as JSON and project object
You can also include non-ruby files, but you will lose the external properties

## TAG STRUCTURE
1. Collecting the needed elements: `tag-infos` object loading
2. Engine check. Must validate the `path` object depending on the chosen engine
3. Preliminary test-connection to the repository (check if the specified tag doesn't exist and if the source exists)
4. Pull/update of the working copy
5. Launch pre-tag-hooks
6. Tag the working-copy. If git, push the repo
7. Launch post-tag-hooks
8. Notifiy user


THINK ABOUT THE OPTION TO MAKE A GENERIC VALIDATE OF THE HOOKS: if the post-hooks fails, tag isn't reversible.
THINK ABOUT THE CREDENTIALS OBJECT: it has to be in the Keychain. Otherwise the git or svn connection will always fail

ARCHIVE STRUCTURE
I have to study the xcode command line tool.


## CCD STRUCTURE
1. JSON loading.
2. JSON validation (JSON lib checks the syntax). What does it means? It has to check, almost, the xcodefile and version property.
	The components will check the others.
3. Launch the right component, depending on the command. Some super commands are ccd internal functionality