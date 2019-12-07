## Overview
Access restrictions for App Service have existed a while and supports scenarios where you want to limit traffic to a web app or scm instance to specific IP ranges or subnet using service endpoints.
An upcoming changes, currently in preview, is the ability to refine these access restrictions with checks for X-Forwarded-Host and X-Forwarded-For HTTP Headers. [X-Forwarded-Host](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Forwarded-Host) (XFH) header is used for identify the original host requested by the client. [X-Forwarded-For](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Forwarded-For) (XFF) is used to identify the original client IP and possible proxy IPs visited between the client and the web app backend.

> This feature is currently in preview. You are welcome to use the feature and provide feedback to madsd<at>microsoft<dot>com.

## Behavior
When added, XFH and/or XFF is checked in addition to the IP or service endpoint restriction. If multiple XFF or XFHs are specified, only one of them will need to match.

## Use cases
The additional XFF and XFH validation is helpful when the web app is protected behind a reverse proxy or content accelerator such as Azure Front Door (AFD). AFD traffic will originate from a specific IP range, but this IP range is shared between all AFD instances and thereby also multiple customers. Without XFH validation a customer would not be able to isolate traffic to their particular AFD instance, but only the AFD service in general.
To support integration with AFD, we also added a special Service Tag called AFD. This can be specified in the ipAddress field to represent the official AFD IP ranges (both IPv4 and IPv4). 

## Usage

### Simple test
Setup an Azure App Service web app [webapp-name]. Verify you can access the site using either a browser or curl
`curl https://[webapp-name].azurewebsites.net`

Adding access restrictions, as they are today, can be done using REST, ARM, portal, CLI and PowerShell, but for the sake of the next step, we will use REST.


To add an access restriction with XFF