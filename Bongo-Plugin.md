# Moodle Bongo Plugin
Bongo is a video assessment solution for soft skill development, knowledge application, and skill demonstration. Bongo provides four different assignment workflows and a web conferencing tool. It installs a free trial but ongoing usage requires a (https://www.bongolearn.com)[Bongo] subscription.

## Installation
### Prerequisites 
To install the Bongo plugin to your Moodle, please ensure the following criteria are met:
* Requires Moodle 2.7+
* Write access to \<moodle\>/mod/
* Internet access is allowed so that the Bongo tool and synchronize with the Bongo servers.

### Installation steps
* Find the Moodle plugin on the Moodle store, or download this repository.
    * Package the repository using the `package_plugin.sh` script on Mac/Linux, or zip the `bongo` folder in Windows.
* Log into your Moodle as an administrator and open the Site Administration settings.
* Navigate to Plugins and select Install Plugin.
* Upload the zip and select Install.
* Continue after the plugin has been installed.
* Upgrade the database when the Bongo plugin asks for a database upgrade.

The Bongo plugin has been installed! Configuration is now required to synchronize the Bongo plugin with the Bongo servers.

### Configuration
Navigate to the Bongo configuration through the Site Administration settings.
* On the Site Administration page, click the plugins tab.
* Under the Activity Modules section, click on Bongo.
* Enter your school name
* Enter a valid email address where we can contact you.
* Enter the code provided to you by Bongo. If you do not have a code, please [Contact Bongo](https://www.bongolearn.com)
* Enter the approximate region of the world you will be installing the plugin to.  This helps us reduce any networking latency that may occur.
* Click save.
* Continue to Bongo!
* The Bongo plugin has set up an example course to show how Bongo can be used in a class. Take a look around!

### Adding Bongo to an existing class
The Bongo plugin uses an LTI external tool to connect to Bongo. It is available from the Add Activity/Resource button in every course.

### Building the plugin
#### Building the JavaScript (amd) directory
[Moodle Documentation](https://docs.moodle.org/dev/Javascript_Modules) For building JavaScript libraries for plugins.

Run the build script, `package.sh` which will zip the ./bongo directory into a usable plugin file.

### Troubleshooting the plugin
* Turn on [developer mode](https://docs.moodle.org/dev/Developer_Mode)
* Point the plugin at a development server
    * Go into the Bongo plugin directory. For example, /var/www/moodle/mod/bongo
    * Change the constants.php file to point to a development server. The value to change is `MOD_BONGO_MOODLE_LAMBDA_ADDRESS`
    * Watch the logs of the development server to see what request is being sent.

