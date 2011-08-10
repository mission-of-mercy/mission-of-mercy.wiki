## Nginx

- Copy SSL certificate and key into `/home/deploy/mom/shared/ssl`
- Uncomment and update SSL certificate and key lines in `/etc/nginx/conf/nginx.conf`
- Update server name to match SSL certificates in `nginx.conf`
- Restart nginx: `sudo /etc/init.d/nginx restart`

## Dexis / Backup server

- Create a windows (SAMBA) share that will house the Dexis database and be utilized as a backup for the MoM database.
- Mount that share on the MoM server by running the following command: `mount -t cifs //192.168.1.150/share /xsrv -o dir_mode=0777,file_mode=0777,rw`, replacing `192.168.1.150/share` with the path to the SAMBA share.

## MoM Software

- Get an updated copy of procedures.csv and copy into `/home/deploy/mom/current`
- Run `rake procedures:import RAILS_ENV=production` on the server in `/home/deploy/mom/current`
- Change administrator and general account passwords via the web application.
- Add procedures and pre-meds via the web application [Must be logged in as an administrator]

## Restoring from Backup

1. Copy the latest .backup file to the new server.
2. Run the following command, replacing `/somepath/somedb.backup` with the correct path/file name
    
```bash
pg_restore --host=localhost --dbname=mom-production --username=root /path/to/somedb.backup
```
*Note: The root password for postgres can be found in `/home/deploy/mom/shared/database.yml`*