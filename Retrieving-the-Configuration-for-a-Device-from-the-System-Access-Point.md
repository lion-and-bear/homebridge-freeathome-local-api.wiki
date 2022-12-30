# The Terminal Way

The quickest way to get the configuration for a device is to retrieve it with a HTTP Request to the System Access Point. All you need is a terminal and one of the tools below. Please note that all of the commands outlined below will cause your credentials to appear in the command history of the shell you are using. This might pose a security risk. You should not use them on a public computer and consider to clear your command history when you're done.

## Using cURL

cURL is a very common tool for creating HTTP request that's available on macOS, almost any Linux distribution and even included in PowerShell Core.

In the script below, please replace `<SYSAP IP OR HOSTNAME>`, `<DEVICE ID>`, `<LOCAL API USER ID>` and `<PASSWORD>` with the values for your environment.

~~~shell
curl -X GET \
  http://<SYSAP IP OR HOSTNAME>/fhapi/v1/api/rest/device/00000000-0000-0000-0000-000000000000/<DEVICE ID> \
  -H 'accept: application/json' \
  --user '<LOCAL API USER ID>:<PASSWORD>' > config.json
~~~

The script retrieves the JSON-encoded configuration for the specified device and saves the configuration to the `config.json` file in the directory from which you are sending the command.

## Using wget

In the script below, please replace `<SYSAP IP OR HOSTNAME>`, `<DEVICE ID>`, `<LOCAL API USER ID>` and `<PASSWORD>` with the values for your environment.

~~~shell
wget --method GET \
  --header "Authorization: Basic `echo -n <LOCAL API USER ID>:<PASSWORD> | base64`" \
  http://<SYSAP IP OR HOSTNAME>/fhapi/v1/api/rest/device/00000000-0000-0000-0000-000000000000/<DEVICE ID> \
  -O config.json
~~~

The script retrieves the JSON-encoded configuration for the specified device and saves the configuration to the `config.json` file in the directory from which you are sending the command.

## Using Invoke-WebRequest

If you're using Windows you can also use the `Invoke-WebRequest` cmdlet in PowerShell. In the script below, please replace `<SYSAP IP OR HOSTNAME>`, `<DEVICE ID>`, `<LOCAL API USER ID>` and `<PASSWORD>` with the values for your environment.

~~~powershell
Invoke-WebRequest -Uri 'http://<SYSAP IP OR HOSTNAME>/fhapi/v1/api/rest/device/00000000-0000-0000-0000-000000000000/<DEVICE ID>' -Headers @{ Authorization = "Basic "+ [System.Convert]::ToBase64String([System.Text.Encoding]::ASCII.GetBytes("<LOCAL API USER ID>:<PASSWORD>")) } -OutFile config.json
~~~

The script retrieves the JSON-encoded configuration for the specified device and saves the configuration to the `config.json` file in the directory from which you are sending the command.

# Using the System Access Point Swagger UI

If you don't want to work on a terminal, you can also use the Swagger endpoint integrated with the System Access Point. To grab the device information from there go to `http://<SYSAP IP OR HOSTNAME>/swagger/fhapi` in a browser of your choice, replacing the `<SYSAP IP OR HOSTNAME>` with the hostname or IP address for your System Access Point. You'll see a site like this:

![image](https://user-images.githubusercontent.com/44918997/210070216-1f7f33be-6540-4725-9249-cd06310268b7.png)

You'll need to provide your credentials before you can send request. To do so, click the `Authorize` button marked by a red arrow in the image above. In the popup that opens, add the username and password that you are using to connect to the System Access Point with the plugin. Of course, you can also use any other local API user with sufficient privileges. When you're done, click `Authorize` and then `Close`.

<img width="536" alt="image" src="https://user-images.githubusercontent.com/44918997/210070437-6ad46341-4b58-4408-a3b9-cbf5f21afb28.png">

After that, you can start sending requests. To get a device configuration, select the **Get device** endpoint. It's a `GET` request with the route pattern `/api/rest/device/{sysap}/{device}`. When you have found the correct method, expand the section and click the `Try it out` button. 

![image](https://user-images.githubusercontent.com/44918997/210071105-40466377-5279-49a6-bc90-2f145e74bded.png)

Then you can modify the parameters and trigger the request by pressing the `Execute` button. Here, you'll need to specify the device identifier for the device you want to look up. Please note that the SysAP UUID is always the empty GUID `00000000-0000-0000-0000-000000000000` in the local, non-cloud use case, so you should not modify it. 

![image](https://user-images.githubusercontent.com/44918997/210071405-c7236c42-b80e-481e-9515-c6b0477bf72e.png)

When the request is completed, you can see the response in the **Responses** section below. You can click the `Download` button in the lower right to download the JSON file containing the configuration for the requested device.

![image](https://user-images.githubusercontent.com/44918997/210072015-9a6b14f9-30ec-4f61-9133-05cd7af6de1a.png)


<hr>

Made with ❤️ by [Philip Gerke](https://github.com/pgerke)