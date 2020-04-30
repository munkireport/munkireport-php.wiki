Archiving clients is available in MunkiReport 5.4.0 and above.

Archiving a machine is currently limited to the client tab page. A button is available that will archive or unarchive a machine. A Status item was also added to the Summary tab that will show `"In use"` or `"Archived"`.

![Archive Tab View](https://raw.githubusercontent.com/wiki/munkireport/munkireport-php/assets/pics/archive1.png)

Archiving a machine will change the status of the `archive_status` column in the `reportdata` table. Once a machine checks in again, the status will automatically change to `"In use"`. 

## Filtering

By default, archived machines are hidden from view. Users must select the filter and choose `"Show archived"` to view the archived machines along with unarchived. To view _only_ archived machines, choose `"Only show archived"`.

![Archive Filter](https://raw.githubusercontent.com/wiki/munkireport/munkireport-php/assets/pics/archive2.png)

## API archiving endpoints

There are two archiving endpoints that MunkiReport uses internally:

### Update status

You need to send a `POST` request to
`/manager/update_status/[serial_number]`
with a parameter `status` and a value of `1` to archive and `0` to unarchive

### Bulk update status

You need to send a `POST` request to 
`/manager/bulk_update_status`
with a parameter `days` and a value which is the number of days that the clients have to be inactive to get archived. The minimum number of days is 1.

## Auto-archiving

Currently there is not a built in way to automatically archive machines. An admin can use an [event schedule](https://dev.mysql.com/doc/refman/5.7/en/event-scheduler.html) in MySQL or a cronjob. The example scripts archive machines that have not checked in for 30 days. 

Example MySQL script:

```sql
update reportdata set archive_status = 1
where timestamp < UNIX_TIMESTAMP(DATE_SUB(NOW(), INTERVAL 30 DAY));
```

Example SQLite script:

```sql
update reportdata set archive_status = 1
where timestamp < strftime('%s','now','-30 days')
```

Save as `archive_machines.sql` and then call as a cron job with: (untested)

```sh
mysql -uusername -ppassword < /path/to/archive_machines.sql
```

Example using Event Schedule in MySQL: (untested)

```sql
SET GLOBAL event_scheduler = ON;

CREATE EVENT archive_machines
ON SCHEDULE EVERY 1 DAY
STARTS '2020-04-30 00:00:00'
DO
update reportdata set archive_status = 1 where timestamp < UNIX_TIMESTAMP(DATE_SUB(NOW(), INTERVAL 30 DAY));
```
