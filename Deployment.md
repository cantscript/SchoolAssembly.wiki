### **Step 1:** Adding Installomator to Jamf School

Since School Assembly requires Installomator, the first step to any deployment is ensuring that Installomator is installed on the target device(s). 
1) Aquire the [latest version](https://github.com/Installomator/Installomator/releases) of Installomator
2) Log into Jamf School and navigate to `Apps` -> `Inventory` and click `+ Add App`
3) Choose `Add In-House macOS Package`
4) Navigate to the Installomator package on your machine and drag to the Jamf School window
5) Once uploaded click `save`

See the Jamf School documentation for more information on [In-House Content Distribution](https://learn.jamf.com/en-US/bundle/jamf-school-documentation/page/In-House_Content_Distribution.html)

---

### *(Optional)* Adding swiftDialog to Jamf School

School Assembly has been created to try and keep things as simple as possible. As such swiftDialog will be installed, if it's not already installed on the target device(s), when the School Assembly Tool is ran. 

However, if you'd like to maintain the swiftDialog installation yourself, acquire the [latest version](https://github.com/swiftDialog/swiftDialog/releases) of swiftDialog and run through the same steps as adding Installomator to Jamf School

---

### **Step 2:** Creating An Icon Package

Due to a current "logic issue" with the School Assembly Tool we can only use icon that are local to the device. There are many system icons that can be used with the School Assembly Tool without needing to create an additional package. 

However most people will want to display the icon of the app that is currently being installed or checked. This requires that you collect the icons needed for the workflow, place them somewhere and then package them up ready for deployment with Jamf School.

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

### *(Optional)* Create a single Package including Installomator & Icons


### Creating a School Assembly Configuration Profile



### Deploying jsmacos-onboarder Script via Jamf School

### Creating an Onboarding Experience Workflow with Jamf School