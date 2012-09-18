## Hard Backup

<pre>
$ hypcontrol stop
$ exit
</pre>

(with *root* user)
<pre>
# cd /opt/
# tar cfz canopsis.tgz canopsis  --exclude=canopsis/var/lib/mongodb/journal
</pre>

## Hot backup

Canopsis have two backup tasks by default:
* Config
* Mongo

Default backups directory is ```~/var/backups```.

There is no backup history, a new backup will erase previous backup.

### BDD: Mongodb

Make a zip archive of ```mongodump```.

For launch task:

    runtask task_backup mongo

### Configuration files

Make a zip archive of ```~/etc/```.

For launch task:

    runtask task_backup config


## Restore backup

Canopsis can be easily restored with two commands.

***You must restore configuration before BDD.***

### Configuration

In order to restore your configuration file you have to use ```configrestore```tool.

Stop Canopsis in first.

    hypcontrol stop

Restore configurations

	cd ~/var/backups
    configrestore backup_config.zip

### BDD: Mongodb

Run Canopsis in first.

    hypcontrol start

You have to unzip archive and give it to mongorestore with ```--drop``` option.
Drop option will purge mongo before restore it. Without it, you will have duplicate entries.

    cd ~/var/backups

    unzip backup_mongodb.zip 
    Archive:  backup_mongodb.zip
      inflating: backup_mongodb/canopsis/perfdata.fs.chunks.bson  
      inflating: backup_mongodb/canopsis/perfdata.bson  
      inflating: backup_mongodb/canopsis/system.indexes.bson  
      inflating: backup_mongodb/canopsis/events_log.bson  
      inflating: backup_mongodb/canopsis/events.bson  
      inflating: backup_mongodb/canopsis/cache.bson  
      inflating: backup_mongodb/canopsis/object.bson  
    
    mongorestore --drop backup_mongodb

```Mongorestore``` will give you information about restored data.

And restart every services.

    hypcontrol restart