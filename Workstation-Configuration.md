Mission of Mercy is designed and tested to work in [Firefox](firefox.com) with a few minor modifications.

## Printer Setup (Check In only)

In the address bar type about:config then enter

**Suppress Print Dialog**

- Right click in the white space and select New > Boolean
- Create a new string called `print.always_print_silent` and set it to `True`

**Margins (string values)**

*NOTE: The following values may need to be tweaked*

```
print.print_margin_left: 0
print.print_margin_right: 0
print.print_margin_top: -0.5
```

**Header Information**

```
print.print_footerleft: "" 
print.print_headerleft: ""
```

## Form Security

Turn off password / form history:

> Edit > Preferences > Privacy > Use Custom Settings > Don’t remember anything!

## SSL Certificates

Most installs are either offline or use a self signed SSL certificate. Because of that Firefox will display a warning when the page is viewed. To add an exception:

> Edit > Preferences > Advanced > Encryption > View Certificates > Servers (Tab) > Add Exception ...

Add the IP or DNS address of the server in the box, then click "Get Certificate" and "Confirm Security Exception"

## Digital X-Ray Workstations 

### Using Shick CDR

For CDR Integration to work you have to disable all tabs in Firefox. First go to:

> Edit > Preferences > Tabs

Then uncheck all the options.

### Using Dexis

_NOTE_: These instructions need to be cleaned up

1. Install Dexis classic integrator. 
  - When installing pick the file interface option.
2. If the integrator is running down in the taskbar, right click and exit it.
3. Go to `C:\Dexis` and delete `integra.ini`
4. Download [this integra.ini](https://raw.github.com/gist/3033341/894088ea3a9d8a26e5c13b96852e6a19e3998ce4/integra.ini) into `C:\Dexis`
5. Edit the file to reflect the correct path to the pass to dexis files: `"path= X:\passtodex#.dat"`. This path will be the one mapped to the MoM Linux Server.
  - Don't forget to coordinate the # to match the workstation X-Ray login number. It is possible to accidently setup two systems to the same number. You won’t get any errors but it won’t be fun.
6. Reboot system or re-launch Dexis integrator and test it by exporting a patient in the MoM software.
 
The integrator will stay active with the last patients info until it is overwritten from the MoM application. So even if the MoM application is closed and you click on the integrator it will open to the last patient’s info.
 
 