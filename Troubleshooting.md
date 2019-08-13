## Enable debug mode

To get Munkireport to be more verbose about errors, add the following line to `.env`

```sh
DEBUG=TRUE
```

## Blank listings page

After an upgrade some/all listings pages are empty. This could be caused by an upgrade to the datatables javascript framework. Clear local storage to fix the caching issue.

Open a [javascript console](http://www.wickedlysmart.com/hfjsconsole/) in your browser and type:

```
localStorage.clear()
```

Another option is to hold ⇧ (Shift) and click reload.

## Cannot write to Sqlite DB

After install and running the migrate script, the DB connection is still throwing write-errors.

Check in the munkireport interface that the database is writeable (Admin/Show System Status)
If it is showing as connectable but not writeable, confirm that the user running the webserver, has write-access to the file. 
If write-access is currently set for the user, check if SELinux is turned on and alerting for the www service accessing the db.sqlite file.
If the issue is SELinux, either disable it altogether, to confirm functionality, or add rules to allow the service to access the db file. 