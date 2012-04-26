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

## Shick CDR Setup (X-Ray stations only)

For CDR Integration to work you have to disable all tabs in Firefox. First go to:

> Edit > Preferences > Tabs

Then uncheck all the options.