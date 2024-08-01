### Assembly Builder

Reduce School Assembly deployment complexity by creating a single package with all resources rather than following many steps

----

[Assembly Builder](https://github.com/cantscript/SchoolAssembly/blob/main/AssemblyBuilder.sh) is a script that accepts a number of build options and results in a _**single package**_ which includes the School Assembly tool, installomator and optionally any icons required. 

<img width="860" alt="SCR-20240730-oyfc" src="https://github.com/user-attachments/assets/57f09044-9d22-4cd9-a0d1-fd59f255f97d">


It is **Recomended** to use Assembly Builder and the New Deployment Workflow for School Assembly


---

### What Does Assembly Builder Do?

Assembly Builder creates a single package ready for deployment with Jamf School.

Running the Assembly Builder script with no additional arguments will
* Download the latest version of the Installomator script
* Download the latest version of the School Assembly script
* Apply permissions to the scripts
* Build a `.pkg` named `SchoolAssembly-< versionNo >.pkg`
* Be saved to the current logged in Users `Desktop`

The resulting `pkg` is ready for deployment with Jamf School and when deployed will
* Install Installomator in the correct location
* Install the School Assembly script to `/Library/Application\ Support/SchoolAssembly`

There are additional arguments that can be used with Assembly Builder to add functionality to the resulting `pkg`

**Note** <br>
Assembly Builder requires access to the internet and specifically access to `GitHub`

---

### Using Arguments

` -v | --ver` <br>
**`Required`**

There must be a version number supplied when building a School Assembly Package.

_Example_ <br>
`/Users/MyUser/Documents/Scripts/AssemblyBuilder.sh --ver 1.2.1`

If there is no `--ver` supplied to the Assembly Builder script it will exit with the error <br>
`You must provide a version number for your pkg`

--
` -i | --icons` <br>
**`Optional`**

Use this option to package any icons that that are required to be on the machine locally when running the SchoolAssembly script. Supply the file path to a folder that contains the required icons. White spaces must be escaped with '\'

_Example_ <br>
`/Users/MyUser/Documents/Scripts/AssemblyBuilder.sh --ver 1.2.1` <br>
`--icons /Users/MyUser/Documents/SchoolAssemblyIcons`

When this option is used the resulting `pkg` will install the images to `/Library/Application\ Support/SchoolAssembly`. Be sure to use this location in a School Assembly Configuration Profile when creating a package using Assembly Builder

_Example_ <br>
`/Library/Application\ Support/SchoolAssembly/myIcon.icns`

--
` -r | --run` <br>
**`Optional`**

Use this option if you wish to invoke the School Assembly script after installation of the package. In order for the School Assembly workflow to be successful the device must have the required configuration profile installed. 

This is an alternative to invoking the script via Jamf School

_Example_ <br>
`/Users/MyUser/Documents/Scripts/AssemblyBuilder.sh --ver 1.2.1` <br>
`--run`

--
` -s | --sign` <br>
**`Optional`**

Use this option if you wish to sign the resulting .pkg with your developer ID. This is not required to deploy with Jamf School, as Jamf School will sign any deployed pkg with a cert enrolled devices trust. 

Use this option if you intend to deploy the resulting pkg manually or your IT policy requires it

_Example_ <br>
`/Users/MyUser/Documents/Scripts/AssemblyBuilder.sh --ver 1.2.1` <br>
`--sign 12345A6BC6`

--
` -h | --help` <br>
**`Optional`**

Use this option to show the help menu in the terminal window

---

### First Usage

Download the [Assembly Builder](https://github.com/cantscript/SchoolAssembly/blob/main/AssemblyBuilder.sh) script to an Admin machine and into a suitable memorable location

Before using the Assembly Builder script you will need to make the script executable. Open Terminal and drag the Assemnly Builder script into the terminal window adding `chmod +x` after the script and press enter

**Example** <br>
`/Users/MyUser/Documents/Scripts/AssemblyBuilder.sh chmod +x`

The Script is now ready to use on an admin machine

---

### How To Use Assembly Builder

Locate the [Assembly Builder](https://github.com/cantscript/SchoolAssembly/blob/main/AssemblyBuilder.sh) script from the memorable location on the admin machine

Open Terminal and drag the Assembly Builder script into the terminal window. Provide a version number (required) and any optional arguments and press enter.

Arguments can be provided in any order and as many as required for the specifics of a deployment 

**Example**
`/Users/MyUser/Documents/Scripts/AssemblyBuilder.sh --ver 1.2.1 \` <br>
`--icons /Users/MyUser/Documents/SchoolAssemblyIcons \` <br>
`--sign 12345A6BC6`


