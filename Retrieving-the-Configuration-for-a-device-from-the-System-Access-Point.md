# Retrieving the Configuration for a device from the System Access Point

## The Terminal Way

The quickest way to get the configuration for a device is to retrieve it with a HTTP Request to the System Access Point.

### Using cURL

cURL is a very common tool for creating HTTP request that's available on macOS, almost any Linux distribution and even included in PowerShell Core.

In the script below, please replace `<SYSAP IP OR HOSTNAME>`, `<DEVICE ID>`, `<LOCAL API USER ID>` and `<PASSWORD>` with the values for your environment.

~~~shell
curl -X GET \
  http://<SYSAP IP OR HOSTNAME>/fhapi/v1/api/rest/device/00000000-0000-0000-0000-000000000000/<DEVICE ID> \
  -H 'accept: application/json' \
  --user '<LOCAL API USER ID>:<PASSWORD>' > config.json
~~~

The script retrieves the JSON-encoded configuration for the specified device and saves the configuration to the `config.json` file in the directory from which you are sending the command.

### Using wget

Coming soon!

### Using Invoke-WebRequest

Coming soon!

## Using the System Access Point Swagger UI

Coming Soon