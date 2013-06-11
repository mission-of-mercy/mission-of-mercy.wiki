These instructions are written to be used with our preconfigured VMWare server image. If you'd like to acquire a copy of the server to use for your clinic please contact [Jordan Byron](http://jordanbyron.com) for more details.

# Pre-Clinic Setup

Follow these steps to get your copy of the software up and running. Typically these steps should be done a month or two in advance of the clinic date.

## Nginx

The nginx server is setup to respond to requests at `missionofmercy.local`. We recommend either setting up a DNS server or adding `missionofmercy.local` to each workstation's `/etc/hosts` file.

Out of the box, nginx is setup to route all requests through SSL. We have created a self signed cert which can be used during the event. However if you'd like to use your own (which is recommended if you are exposing the server to the internet), follow these instructions:

- Copy SSL certificate and key into `/home/deploy/mom/shared/ssl`
- Update the SSL certificate and key lines in `/etc/nginx/conf/nginx.conf`
- Update server name to match SSL certificates in `nginx.conf`
- Restart nginx: `sudo /etc/init.d/nginx restart`

## Dexis / Backup server

- Create a windows (SAMBA) share that will house the Dexis database and be utilized as a backup for the MoM database.
- Edit the last line in `/etc/fstab` to use the correct IP address and username

```
//192.168.1.252/data /mnt/xserver cifs rw,uid=deploy,gid=deploy,username=administrator,password=XXX 0 0
```

## MoM Software

- Get an updated copy of [procedures.csv](https://github.com/mission-of-mercy/mission-of-mercy/blob/master/data/procedures.csv) and copy into `/home/deploy/mom/current`
- Run `cd /home/deploy/mom/current && rake procedures:import RAILS_ENV=production`
- Change administrator and general account passwords via the web application.
- Add prescriptions and pre-meds via the web application [Must be logged in as an administrator]

# Day of checklist

- Is the date / time on the server correct?
- __First day only__: Have you cleared the database? (Administrator > Maintenance > Reset Clinic DB)
- Have you confirmed the backups are running and good?

# Tips and Tricks

## Restoring from Backup

1. Copy the latest .backup file to the new server.
2. Run the following command, replacing `/path/to/somedb.backup` with the correct path/file name
    
```bash
pg_restore --dbname=mom-production /path/to/somedb.backup
```
*Note: The password for postgres can be found in `/home/deploy/mom/shared/database.yml`*