## Legacy Deployment Workflow

##### It is recommended as of verion 3.0 that you use the the New Deployment Workflow. For the sake of current users this legacy deployment page is still available. This page will be shut down in a future release. 
--


### **Step 1:** Adding Installomator to Jamf School

Since School Assembly requires Installomator, the first step to any deployment is ensuring that Installomator is installed on the target device(s). 
1) Aquire the [latest version](https://github.com/Installomator/Installomator/releases) of Installomator
2) Log into Jamf School and navigate to `Apps` -> `Inventory` and click `+ Add App`
3) Choose `Add In-House macOS Package`
4) Navigate to the Installomator package on your machine and drag to the Jamf School window
5) Once uploaded click `save`

See the Jamf School documentation for more information on [In-House Content Distribution](https://learn.jamf.com/en-US/bundle/jamf-school-documentation/page/In-House_Content_Distribution.html)

---

### *(Optional - A)* Adding swiftDialog to Jamf School

School Assembly has been created to try and keep things as simple as possible. As such swiftDialog will be installed, if it's not already installed on the target device(s), when the School Assembly Tool is ran. 

However, if you'd like to maintain the swiftDialog installation yourself, acquire the [latest version](https://github.com/swiftDialog/swiftDialog/releases) of swiftDialog and run through the same steps as adding Installomator to Jamf School

---

### *(Optional - B1)* Creating An Icon Package

Adding icons to School Assembly can be done by entering a URL value in the `appIcon` key of the configuration profile *(next step)* or by entering a location of a local icon. An admin can also choose to mix both icons from the web and local icons

There are many system icons that can be used with the School Assembly Tool without needing to create an additional package. 

However most people will want to display the icon of the app that is currently being installed or checked.  

This requires that you collect the icons needed for the workflow, place them somewhere and then package them up ready for deployment with Jamf School.

To package the icons use a tool like [Jamf Composer](https://www.jamf.com/products/jamf-composer/). Please refer to the [Composer User Guide](https://learn.jamf.com/en-US/bundle/composer-user-guide-current/page/Composer_Overview.html) for information on how to use the tool

**Some recommendations** 
- Rename the icons that you choose to simple, shorter names. This will help when creating the configuration profile
- Store all the icons in a location that isn't easily found by users and make sure that all users have read access to the folder. A suggested location is `/Library/Application Support/SchoolAssembly`

Once you have created an icon package upload to Jamf School by
1) Navigating to `Apps` -> `Inventory` and click `+ Add App`
2) Choose `Add In-House macOS Package`
3) Navigate to the Icon package on your machine and drag to the Jamf School window
4) Once uploaded click `save`

---

### *(Optional -B2)* Create a single Package including Installomator & Icons

As an alternative to adding the installomator package to Jamf school and then creating an icon package and adding a second package to Jamf School. Create a single package using Jamf Composer or other tool which includes both the Installomator tool and the icons, creating a custom 'repackaged' version of Installomator for your deployment. 

Start with [Creating Package Sources From Existing Packages](https://learn.jamf.com/en-US/bundle/composer-user-guide-current/page/Creating_Package_Sources_from_Existing_Packages.html) using Installomator as the existing package and then add your folder with the icons using the [Creating Package Sources with Drag and Drop](https://learn.jamf.com/en-US/bundle/composer-user-guide-current/page/Creating_Package_Sources_with_Drag_and_Drop.html) method before building the package

Refer to the Jamf [Composer User Guide](https://learn.jamf.com/en-US/bundle/composer-user-guide-current/page/Composer_Overview.html) for best practises

---

### **Step 2:** Creating a School Assembly Configuration Profile

The School Assembly Tool is configured and controlled by a Configuration Profile which is delivered by Jamf School like any other profile. This is so that an admin does not need to worry about editing the School Assembly script and accidentally making an edit that would break the script. 

To see what options are controllable and what each option does refer to the [Configuration Profile Keys](https://github.com/cantscript/SchoolAssembly/wiki/Configuration-Profile-Keys) section. There is also an [Example Configuration Profile](https://github.com/cantscript/SchoolAssembly/blob/main/plist%20example/com.cantscript.schoolassembly.plist) available. 

If you are familiar with constructing profiles from scratch using tools like BBEdit or PlistEdit Pro that is possible. If you are not, I have created a Profile Manifest to be used with popular GUI profile creator apps [Profile Creator](https://github.com/ProfileCreator/ProfileCreator) and [iMazing Profile Editor](https://imazing.com/profile-editor)

For more information about how to use Profile Creator or iMazing Profile Editor to create a School Assembly see the [Profile Manifest](https://github.com/cantscript/SchoolAssembly/wiki/Profile-Manifest) section. 

**Tip**
Remember, when adding icon locations, the file path to the icons can be 
1) Icons bundled with with the system *(file path)* \
*For example:* `/System/Library/CoreServices/CoreTypes.bundle/Contents/Resources/ToolbarFavoritesIcon.icns`
2) Icons found in on the web *(URL)* \
*For example:* `https://macadmins.software/icons/Office-Union-1024.png`
3) Icons deployed with the optional *(B1)* icon package \
*For example:* `/Library/Application Support/SchoolAssembly/Pages.icn`
*(Using simple, short names for icons is a benefit at this stage.)*

Once you have a Configuration Profile ready
1) Log into Jamf School and navigate to `Profiles` -> `Configuration Profiles` and click `+ Create Profile`
2) Choose `Upload custom profile`
3) Navigate to the School Assembly Profile on your machine and drag to the Jamf School window
4) Once uploaded click `next`
5) Add a `Profile Name` (and a `Description`, as required) and click `Next`
6) Click `Finish` on the next page
7) Click `Save`

See the Jamf School documentation for more information on [Device Profiles](https://learn.jamf.com/en-US/bundle/jamf-school-documentation/page/Device_Profiles.html)

---

### **Step 3:** Adding School Assembly Script to Jamf School

Before you can add scripts to Jamf School you must first [enable the Scripting Module](https://learn.jamf.com/en-US/bundle/jamf-school-documentation/page/Scripts.html) for your environment

Once the Scripting Module is enabled for your environment navigate to the [School Assembly script](https://github.com/cantscript/SchoolAssembly/blob/main/SchoolAssembly.sh) page and copy the entire contains of the script

Next in Jamf School
1) Navigate to `Scripts` and click on `+ Create new script`
2) Name the script `School Assembly`
3) In the `When to run` dropdown menu select `Just once`
4) In the `Content` window paste the script contain
5) Click `Save`

See the Jamf School documentation for more information on [Scripts](https://learn.jamf.com/en-US/bundle/jamf-school-documentation/page/Scripts.html)

---

### **Step 4:** Creating a School Assembly Workflow With Jamf School

With the above steps complete you now have all of the additional parts added to Jamf School. It's time to create a workflow to make use of the tool. There are multiple ways that you can do this but the one described below is intended to be used with new devices or devices that are being redeployed. 

There are two additional things to create in the Jamf School Console before building out the workflow. 

**Create Assembly Deployed Trigger Profile**
1) Navigate to `Profiles` -> `Configuration Profiles` and click `+ Create Profile`
2) Select `macOS`, then`Device Enrollment` and click `Next`
3) Name the Profile `Assembly Deployed` and click `Next`
4) Click `Finish` in the next window
5) Click `Save`

**Create Assembly Target DEP Profile**
1) Navigate to `Profiles` -> `Automated Device Enrollment Profiles` and click `+ macOS`
2) Name the Profile `School Assembly Onboarding`
3) Configure the rest of the profile as required but it is recommended, where possible, to use the `Enable Zero-Touch Setup` option

Now everything is in place to create the workflow

**Step 1: Create Target Devices Smart Group**
1) Navigate to `Devices` -> `Device Groups` and click `+ Add Group`
2) Name the group `School Assembly Workflow` and click `Smart Group`
3) Click `Profiles` and click `Automatic` next to the `Assembly Deployed` and `School Assembly Configuration` profiles *(this is the profile you created in the `Creating a School Assembly Configuration Profile` step)* 
4) Click `Apps` and click `Automatic` next to your Installomator and Icon packages
5) Click `Members` and `+ Add Filter`
6) Select `Automated Device Enrolment Profile` -> `equals` -> `School Assembly Onboarding`
7) Click `Finish` \
*(this group deploys Installomator and the Icon packages before commands for other installations take place)*

**Step 2: Add Script to Target Devices Smart Group**
1) Navigate to `Scripts` and click on the `School Assembly` script
2) Click the `+` and choose the `School Assembly Workflow` group
3) Click `Save`

**Step 3: Add All Additional Content & Configuration to Target Devices**
1) Navigate to `Devices` -> `Device Groups` and click `+ Add Group`
2) Name the group `macOS Management & Apps` and click `Smart Group`
3) Click `Profiles` and add any and all other configuration profiles needed to deploy the target device(s)
4) Click `Apps` and add any and all other Apps needed to deploy the target devices(s) *(remember, for best results these apps should be checked by the School Assembly Tool)* 
5) Click `Members` and `+ Add Filter`
6) Select `Operating System` -> `equals` -> `macOS`, leave the `min` and `max` boxes blank *(this targets only macOS devices)*
7) Click `+ Add Filter`
8) Select `Managed Profile (Installed)` -> `equals` -> `Assembly Deployed` *(this ensures that other configuration and app install commands get trigger AFTER commands to install the School Assembly Tool and configurations have been triggered)*
9) Click `Finish`

**Step 4: Assign DEP profile, wiped devices (or unbox) and enrol**
1) Navigate to `Devices` -> `Automated Device Enrollment`
2) Select the target device(s) with the check box and select `Assign Profile`
3) Select the profile `School Assembly Onboarding` and click `Save`
4) When ready wipe the device (done whichever way works for your environment)

Once the device and been wiped and has been enrolled back into Jamf School is will run School Assembly the first time the first user logs in, completing the onboarding process. 

An Example of this workflow in action can be seen at my JNUC 2023 presentation [Advanced Mac Deployments with Jamf School](https://www.youtube.com/watch?v=6M_1ruG6Pys) presentation (00:00 until 19:30)
