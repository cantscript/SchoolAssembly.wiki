## Required Keys

### `AppInstalls` Key
[`array` of `dict`]

### `AppWatch` Key
[`array` of `dict`]

---

## Optional Keys

### `runLocal` Key
[`bool`] \
default: `false`

This option is used to toggle between deployment and testing modes. 

Setting `runLocal` to `true` will configure macOS Onboarder to testing mode. This disables *full-screen blur* for the swiftDialog window and requires an admin password to be entered in an interactive way (for example, if ran through terminal you will get a password prompt in the terminal window)

Setting `runLocal` to `false` will configure macOS Onbaorder to deployment mode. This assumes that the script is deployed and run with `root` privileges through the Jamf School Scripting Module. macOS Onbaorder will run with *full-screen blur* enabled, resulting in a locked screen for end users during the onboarding workflow. 

If this key is not present in the configuration profile it will default to `false` (Deployment Mode)

Running macOS Onboarder locally **without** setting this key to `true` will result in failed Installomator installations

### `appLogging` Key
[`bool`]

### `userGreeting` Key
[`bool`]

### `mainMessage` Key
[`string`]

### `completeTitle` Key
[`string`]

### `completeMessage` Key
[`string`]

