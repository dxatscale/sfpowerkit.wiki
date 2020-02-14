Use Case: Let's say a business group has two different applications installed in the form of packages in an Org, how would you modularise the profile specific to one application?

Roadblocks for the above use case:
1. How to deploy both packages to the same scratch org?
2. How to configure system admin profile to have access to fields from both the packages?
3. How do I retrieve/extract the meta-data of a profile of an org, which is not present by default in the 
   application's meta-data files.
4. How can you retrieve one specific profile(lets say sysadmin profile) and Where do you keep the retrieved 
   SysAdmin Profile in your folders?
5. Can you deploy/push a package with a profile which holds metadata of both the packages to a scratch org?
6. How to seperate the profile meta-data specific to one application from a profile which holds meta-data of both 
   the applications combined?
7. What is the approach to keep your profiles modular?

Pre-Requisites:
1.  Enable the Developer Hub (Dev Hub) in your Developer Edition, trial, or production org (if you're a customer), 
    or your business org (if you're an AppExchange partner). 
2.  Install Salesforce CLI.
3.  Have a Github Account.
  
Approach for the above Scenario step by step:
1. Creating sfdx unlocked packages for two different projects:
   * In order to create Unlocked packages, first step is to clone the projects from the git repository on to your 
      local machine. Example: Run the command `git clone https://github.com/dreamhouseapp/dreamhouse-sfdx.git`.
   * Log into your Dev-hub through CLI. 
     Example: `sfdx force:auth:web:login -d -a DevHub`.
   * Create an unlocked package without a namespace, and supply the alias or username for your Dev Hub org if it’s 
     not already set as the default by running the sfdx force:<zero-width space>package:create. 
     Example: `sfdx force:package:create --name dreamhouse --description "My Package" --packagetype Unlocked -- 
     path force-app --nonamespace -- targetdevhubusername DevHub`.
   * Now create a package version to test it in a scratch org. In order to create a version of the package, run 
     the sfdx force:<zero-width space>package:version create 
     Example:`sfdx force:package:version:create -p dreamhouse -d force-app - k test1234 --wait 10 -v DevHub`.
   * Now create a scratch org, to test the package version that you have created. 
     Example:`sfdx force:org:create --definitionfile config/project-scratch-def.json --durationdays 30 --setalias 
     MyScratchOrg -v DevHub`.
   * Now install the package version in the scratch org by passing sfdx force:<zero-width space>package:install
     Example:`sfdx force:package:install --wait 10 --publishwait 10 --package dreamhouse@1.0.0-1 -k test1234 -r -u 
     MyScratchOrg`.
   * Follow the same steps to create an unlocked package for second project and install it in the scratch org.
   * Now you have two packages installed in the same scratch org.

2. Configure Sys-admin profile to have access to fields from both the installed packages.
   * Now to assign the permission-set to the system administrator profile, run the command-`sfdx 
     force:user:permset:assign --permsetname <permset_name>` or assign the permission-set through UI by going to 
     Permission Sets > manage assignments.
3. Retrieve the meta-data of the profile(system admin) from an org.
   * By default, we do not have a the salesforce "Profiles" meta-data component in the application's meta-data 
     files. So in order to retrieve the meta-data of profiles, run the command-`sfdx 
     sfpowerkit:source:profile:retrieve`.
     Example:`sfdx sfpowerkit:source:profile:retrieve -f force-app -n "My Profile"  -u prod`.(Before running this 
     command, make sure to install sfpowerkit plugin).
   * Now you have the system administrator profile assigned with permission sets of both the packages.
     key-point: You cannot push a package with a profile which holds information about both the packages to 
     scratch org, it will throw an error saying there are In-field dependencies from the other package, so you 
     need to seperate the profile specific to the package).
4. Seperate/Extract the profile meta-data specific to one package:
   * In order to the profile specific to one package, you need to retrieve the profile first and then run the 
     command `sfdx sfpowerkit:source:profile:reconcile  -u myscratchorg -d destfolder`.
   * This command cleans up the retrieved combined profile(which has field permissions of both the packages) to a 
     profile specific to the package.
     key point: here, when you run the above command with -d, it would create a folder within the application 
     folder and if you don't define -d, it would overwrite the existing profile folder.
   * Once you get the profile specific to a package, create a version of that package by following the steps 
     defined in step 1.
Thus, you now have a version of the profile specific to one application, where in the team can contribute to profiles without impacting others.

REFERENCES:
https://trailhead.salesforce.com/en/content/learn/modules/unlocked-packages-for-customers/build-your-first-unlocked-package
https://github.com/Accenture/sfpowerkit#sfpowerkitsourceprofileretrieve-beta


