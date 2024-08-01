## New Deployment Workflow (v3.0+)


**As of version 3.0 the below is the recommended workflow to deploy School Assembly**

--


### **Step 1:** Adding a SchoolAssembly.pkg to Jamf School

Use the Assembly Builder script to create a `SchoolAssembly.pkg`. For more information see the Assembly Builder Wiki page. 

Once you have a `SchoolAssembly.pkg` prepared on your `Desktop`

1) Log into Jamf School and navigate to `Apps` -> `Inventory` and click `+ Add App`
2) Choose `Add In-House macOS Package`
3) Navigate to the `SchoolAssembly.pkg` on your machine and drag to the Jamf School window
4) Once uploaded click `save`

See the Jamf School documentation for more information on [In-House Content Distribution](https://learn.jamf.com/en-US/bundle/jamf-school-documentation/page/In-House_Content_Distribution.html)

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
3) Icons included with Assembly Builder PKG \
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

### **Step 3:** Adding School Assembly Starter Script to Jamf School

Before you can add scripts to Jamf School you must first [enable the Scripting Module](https://learn.jamf.com/en-US/bundle/jamf-school-documentation/page/Scripts.html) for your environment

Once the Scripting Module is enabled for your environment 
1) Navigate to `Scripts` and click on `+ Create new script`
2) Name the script `School Assembly Starter`
3) In the `When to run` dropdown menu select `Just once`
4) In the `Content` window type <br>
`#!/bin/bash`

`/usr/local/SchoolAssembly/SchoolAssembly.sh`
5) Click `Save`

**Note** <br>
_If you have used the argument `--run` while creating a pkg with [Assembly Builder](https://github.com/cantscript/SchoolAssembly/blob/main/AssemblyBuilder.sh) this step can be skipped._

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
4) Click `Apps` and click `Automatic` next to your `SchoolAssembly-<verson>.pkg` package that was created via Assembly Builder
5) Click `Members` and `+ Add Filter`
6) Select `Automated Device Enrolment Profile` -> `equals` -> `School Assembly Onboarding`
7) Click `Finish` \
*(this group deploys Installomator and the Icon packages before commands for other installations take place)*

**Step 2: Add Script to Target Devices Smart Group**
1) Navigate to `Scripts` and click on the `School Assembly Starter` script
2) Click the `+` and choose the `School Assembly Workflow` group
3) Click `Save` 

**Note** <br>
This step is not required if you used `--run` option when building your package using [Assembly Builder](https://github.com/cantscript/SchoolAssembly/blob/main/AssemblyBuilder.sh)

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
