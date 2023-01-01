Homebridge relies on npm, a package manager for NodeJS to manage the user's plugins. It is used to install, remove and also update installed plugins. By default, Homebridge will install plugin versions from the `latest` tag. However it is possible to instruct Homebridge to use another alternate plugin version, for example for testing purposes.

Execute the following steps to install an alternate plugin version

1. Login to the Homebridge UI
1. In the top menu bar click the `Plugins` button to get to the plugin list
![image](https://user-images.githubusercontent.com/44918997/210179928-eb2a2851-a075-4180-a505-5a663657b643.png)
1. In the plugin list, find the plugin for which you want to install the alternate version and click the wrench icon
![image](https://user-images.githubusercontent.com/44918997/210180033-04a49229-9b6d-4a28-abdd-40cde012cf50.png)
1. In the drop-down menu that opens select `Install Alternate Version`.
1. Homebridge loads the plugin versions from npmjs. After that you can use the drop-down to select the version you want to install. If the version is tagged, the tag is also shown in the drop-down, separated by a dash.
<img width="413" alt="image" src="https://user-images.githubusercontent.com/44918997/210180078-25ce26cd-f790-4d9f-88f9-0e23b6f7572e.png">
1. When you have selected a target version, click the `Install` button to install it. If the installed version is tagged, Homebridge will offer updates for the selected tag in the future.
![image](https://user-images.githubusercontent.com/44918997/210180154-9efc6697-52fb-4a9d-a7ca-22828f4e66c2.png)
1. When Homebridge is done installing the new version, click the `Restart` button to restart the Homebridge service and apply the update.

![image](https://user-images.githubusercontent.com/44918997/210180377-e1efd7be-1800-40f1-a8c7-ac53e87d9732.png)

## Disclaimer

Use caution when installing untested plugin versions. If possible, do not use your productive Homebridge instance for testing. Regular backups are also highly advisable.
