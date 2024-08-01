# School Assembly

<p align="center">
<img width="256" alt="mac1024" src="https://github.com/cantscript/SchoolAssembly/assets/123949240/df92e217-9935-4614-8849-eb14d301da2f">
</p>

----
### School Assembly Tool for Jamf School

School Assembly is a tool created specifically with Jamf School in mind using [Installomator](https://github.com/Installomator/Installomator) and [swiftDialog](https://github.com/bartreardon/swiftDialog) to provide feedback to users during onboarding. This tool will work for both 1:1 and Mac suite deployments but when I set out to build the tool is was aimed at admins that have to run around Mac Suites in the summer. It's much easier to know where your deployment is at when you can see what has and hasn't been installed!

<img width="576" alt="Screenshot 2024-04-15 at 16 42 54" src="https://github.com/cantscript/SchoolAssembly/assets/123949240/b4e5f77e-310a-43a2-b54e-77d7a345adce">

Although many onboarding tools exist for macOS most, if not all are completely focused on Jamf Pro deployments. To enable these tools to work with Jamf School they either have limitations or will need editing before use with Jamf School. For many Jamf School Admins this might already be a barrier to entry, especially if scripting is not in their wheelhouse. 

The goal of School Assembly is to provide an onboarding tool that requires zero scripting knowledge. An admin simply copies the script into the Jamf School console and then configures it using a Configuration Profile, no need to touch the script.  

---

### What Does School Assembly Do?

School Assembly has two different stages. The first utilises Installomator to **install** applications directly from vendors, displays the list of apps to install via the School Assembly window and providing feedback on their status. 

<img width="576" alt="Stage 1" src="https://github.com/cantscript/SchoolAssembly/assets/123949240/2b59aab6-be32-407f-8807-abcfecbfe9bd">

Installomater is a great tool for installing applications that admins would otherwise have to maintain packages for, but we all know that many apps are still provided by VPP, App Installers or Jamf Schools 'In-house' app option. Therefore only showing the status of apps installed with Installomater only shows a portion of the deployment. 

The second stage monitors the installation via these other methods by simply checking the presences of the application. If it exist, its been installed, if not, we can assume it is still installing. The School Assembly window will display the VPP, App Installers or 'in-house' apps chosen by the admin and provide feedback on their status. 

<img width="576" alt="watchpaths" src="https://github.com/cantscript/SchoolAssembly/assets/123949240/c9443a20-d4a9-4806-816e-c0ff2c594f20">

Further than the headline feature above School Assembly goes through the following process

- Checks to see if swiftDialog is installed, if not it uses Installomator to install
- Checks to see if there is a related Configuration Profile is installed, if not exits with info window
- Checks to see if there is a user logged in, if not waits until there is
- Runs through Stage 1: Installomator installations
- Runs through Stage 2: VPP, App Installers, 'in-house' deployment checks
- Displays a "completion" dialog so that its clear the workflow is finished

<img width="452" alt="Screenshot 2024-04-17 at 04 00 56" src="https://github.com/cantscript/SchoolAssembly/assets/123949240/9b87cf7b-7965-4594-bd64-55027ec78106">

School Assembly produces a log that can be found at `/var/tmp/jsmacOSOnboarder.log` \
Once School Assembly has ran it creates a done flag in the following location which will prevent further runs of School Assembly, until removed: `/Users/Shared/.SchoolAssembled`

---

### School Assembly Dependancies

This workflow utilises
- [Installomator](https://github.com/Installomator/Installomator)
- [swiftDialog](https://github.com/bartreardon/swiftDialog)

Installomator must be installed on the target device(s) prior to running.
swiftDialog will be installed via Installomator in script logic, if not already installed.

Use one of the following to deliver Installomator to target device(s) with Jamf School <br>
1) **RECOMMENDED** (V3.0+) Use Assembly Builder and deploy to devices <br>
2) By scripting installation before running School Assembly Tool                <br>
3) Deploying via a package and then running School Assembly Tool


---

### School Assembly Elements

In order to use School Assembly you will need
1) A package created with Assembly Builder (or The [School Assembly Script](https://github.com/cantscript/SchoolAssembly/blob/main/SchoolAssembly.sh) for "legacy deployment" workflows)
2) A configured School Assembly Configuration Profile ([Example Configuration Profile](https://github.com/cantscript/SchoolAssembly/blob/main/plist%20example/com.cantscript.schoolassembly.plist) for reference)

To discover the options available for a configurations see [Configuration Profile Keys](https://github.com/cantscript/SchoolAssembly/wiki/Configuration-Profile-Keys) \
For ways to create a configuration profile see [Profile Manifest](https://github.com/cantscript/SchoolAssembly/wiki/Profile-Manifest)

**Note** \
If the School Assembly Tool is ran without a configuration profile installed the tool will quit and will provide a message onscreen

<img width="452" alt="Screenshot 2024-04-18 at 12 26 53" src="https://github.com/cantscript/SchoolAssembly/assets/123949240/c2475c18-0168-40cf-adfd-efbab4c6c301">

---

### App Icons

App icons for the School Assembly install list can be sourced from icons on the device prior to the School Assembly running or from the internet. 

**Local Icons** <br>
Local icons need to be on the device _prior_ to School Assembly running. This could be icons included with the system or provided by a package deployed with Jamf School. 

If you wish to include local icons the recommended way is to use the New Deployment Workflow utlising Assembly Builder

If you wish to follow the "Legacy Deployment" you will need to create an icons package seperately. 

**Icons from the Internet**
You can choose to use icons sourced from the interent instead of using local icons. This stops the need to create an icons package or include icons for Assembly Builder for the deployment.

_You maybe wish to also combine icons from both local and internet sources_


### School Assembly Main Window Icon

Since School Assembly v2.1.1 the main window icon will attempt to use the new School Assembly Icon. If School Assembly cannot reach GitHub to pull the icon for display it will default back to the orignal "sync" icon. 

The sync icon is a local system resource which doesn't require a connection to GitHub. 

<img width="476" alt="NewIcon-MainWindow" src="https://github.com/cantscript/SchoolAssembly/assets/123949240/1e726c32-d27e-4fd9-9207-5ea7fadc83c4">