## Overview
Access restrictions for App Service have existed for a while and supports scenarios where you want to limit traffic to a web app or scm instance to a specific IP range or subnet using service endpoints.
An upcoming changes, currently in preview, is the ability to refine these access restrictions with checks for X-Forwarded-Host and X-Forwarded-For HTTP Headers. [X-Forwarded-Host](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Forwarded-Host) (XFH) header is used for identify the original host requested by the client. [X-Forwarded-For](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Forwarded-For) (XFF) is used to identify the original client IP and possible proxy IPs visited between the client and the web app backend.

> This feature is currently in preview. You are welcome to use the feature and provide feedback to madsd\<at\>microsoft\<dot\>com.

## Behavior
When added, XFH and/or XFF is checked in addition to the IP or service endpoint restriction. If multiple XFF or XFHs are specified, only one of them will need to match. If both XFF and XFH is specified, both will have to have at least one matching entry.

## Use cases
The additional XFF and XFH validation is helpful when the web app is protected behind a reverse proxy or content accelerator such as Azure Front Door (AFD). AFD traffic will originate from a specific IP range, but this IP range is shared between all AFD instances and thereby also multiple customers. Without XFH validation a customer would not be able to isolate traffic to their particular AFD instance, but only the AFD service in general.
To support integration with AFD specifically, we also added a special Service Tag called AFD. This can be specified in the ipAddress field to represent the official AFD IP ranges (both IPv4 and IPv6). 

## Usage

### Test setup
Setup an Azure App Service web app [webapp-name]. Verify you can access the site using either a browser or curl
```
curl https://[webapp-name].azurewebsites.net
```

Adding access restrictions, as they are today, can be done using REST, ARM, portal, CLI and PowerShell. In the portal, you can find the access restriction settings under Networking:

![Access restriction UX](images/access-restriction-ux.png "Access restriction UX")

In access restrictions you can add and remove individual restrictions as well as manage scm site restrictions and inheritance to scm site.

![Add restriction UX](images/add-restriction-ux.png "Add restriction UX")


### Debugging
It can be useful to see what values are actually sent to the web app. Using Kudo, you can add a .cshtml files, that can output relevant info. Create a file called default.cshtml and add the following content:

```c-sharp
@using System.Web.Configuration

<h3>Debug information</h3>
<ul>
    <li><strong>Request Url</strong><span>: @Request.Url</span></li>
    <li><strong>X-Forwarded-For</strong><span>: @Request.Headers["X-Forwarded-For"]</span></li>
    <li><strong>X-Forwarded-Host</strong><span>: @Request.Headers["X-Forwarded-Host"]</span></li>
    <li><strong>Remote IP</strong><span>: @Request.ServerVariables["REMOTE_ADDR"]</span></li>
</ul>
```

* Open the Kudu console at https://[webapp-name].scm.azurewebsites.net and go to Debug console > CMD
* Browse to site > wwwroot and drag the default.cshtml to the folder.

You should now see an output like this:

![Debug output](images/debug-output.png "Debug output")

### Simple test with REST
Portal support for the new functionality is still pending, so you will need to use the REST apis to continue. To call REST you need to have ARMClient.exe installed. Follow [this guide](https://github.com/projectkudu/ARMClient), if you do not have it installed already.

Test ARMClient.exe by getting the config section of the web site. If you are calling ARMClient.exe for the first time, you need to authenticate using ARMClient.exe login or ARMClient.exe azlogin. You can find Subscription ID and Resource group name in Azure portal in the Overview section of the web app. Site is your webapp-name (without .azurewebsites.net).

```
ARMClient.exe GET "/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Web/sites/{site}/config/web?api-version=2018-11-01-privatepreview
```

Adding access restrictions uses the PATCH verb and need a payload in the form of a .json file. Create an clear.json file with an empty [ipSecurityRestriction](https://docs.microsoft.com/en-us/rest/api/appservice/webapps/updateconfiguration#ipsecurityrestriction) property:

```json
{
  "properties": {
    "ipSecurityRestrictions": [
    ]
  }
}
```

Call ARMClient.exe with the payload (if you are calling from PowerShell, remember to back tick the @ sign).

```
ARMClient.exe PATCH "/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Web/sites/{site}/config/web?api-version=2018-11-01-privatepreview @empty.json
```

You should still be able to access the site.

### Random IP test
Add a random IP range restriction to verify you can block traffic - e.g. 10.20.30.40/32 in a file called random-ip.json and apply it using another call with ARMClient.exe

```json
{
  "properties": {
    "ipSecurityRestrictions": [
      {
        "action": "Allow",
        "ipAddress": "10.20.30.40/32",
        "priority": 200
      }
    ]
  }
}
```
```
ARMClient.exe PATCH "/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.Web/sites/{site}/config/web?api-version=2018-11-01-privatepreview @random-ip.json
```
You should now receive a 403 error.
### My IP test
Create another file named my-ip.json containing your current IP instead of the random IP and apply it to the web app. If you added the debug page, you should find your IP in the Remote IP value when accessing the [webapp-name].azurewebsites.net directly. You can also find your current IP here: [https://whatismyipaddress.com/](https://whatismyipaddress.com/)

Verify that you again have access to the site.

### My IP extended tests
Let's add an XFH header validation. Create another json file named contoso-xfh.json expanding on the example with your current IP address.

```json
{
  "properties": {
    "ipSecurityRestrictions": [
      {
        "action": "Allow",
        "ipAddress": "[Your current IP]",
        "priority": 200,
        "xForwardedHosts": [
          "www.contoso.com"
        ]
      }
    ]
  }
}
```
Apply this, and you can try to access the site again. You should receive a 403 error again. Now, using curl you can simulate sending the XFH header and should be able to access the site again.
```
curl -H 'X-Forwarded-Host: www.contoso.com' https://[webapp-name].azurewebsites.net
```
Play around with different configurations. To test XFF, the property is called xForwardedFors.

### Azure Front Door test
Now lets setup the access restriction for traffic coming from AFD. First setup an AFD instance called [afd-name] and configure the traffic to point to your web app. Here is a guide to [setup Azure Front Door with App Service](https://docs.microsoft.com/en-us/azure/frontdoor/quickstart-create-front-door). Clear the previous access restrictions by applying the empty.json payload. Test that you can access the site from the Front Door address.

Create a payload file named afd.json with this content, and apply it using ARMClient.exe
```json
{
  "properties": {
    "ipSecurityRestrictions": [
      {
        "action": "Allow",
        "ipAddress": "AFD",
        "priority": 200,
        "xForwardedHosts": [
          "[afd-name].azurefd.net"
        ]
      }
    ]
  }
}
```
You should now still be able to access the site through Azure Front Door, but you cannot access the site directly on the [webapp-name].azurewebsites.net address.

### Azure Front Door extended tests
To test that it actually locks down the site to the particular AFD instance, you can create another AFD instance and verify, that you cannot access the web app from this instance.
Azure Front Door will also send the client IP as XFF. You can further test the capabilities by adding the XFF in addition to XFH. You can now only access the site through Azure Front Door from your machine.
> Note: Your XFF client IP may be an IPv6 address depending on the network your client is connected to. 

```json
{
  "properties": {
    "ipSecurityRestrictions": [
      {
        "action": "Allow",
        "ipAddress": "AFD",
        "priority": 200,
        "xForwardedHosts": [
          "[afd-name].azurefd.net"
        ],
        "xForwardedFors": [
          "[your current IP]"
        ]
      }
    ]
  }
}
```
That's it. Happy acl'ing.