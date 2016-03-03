## Credentials

You can change most of the credentials before running the ``build-install.sh`` by
editing the file: ``sources/build-control/config.sh``.

### Web Interface

Host: ``http://localhost:8082/``

Accounts:

 - user: ``root``, password: ``root``
 - user: ``canopsis``, password: ``canopsis``

### RabbitMQ Interface

Host: ``http://localhost:15672/``

Account:

 - user: ``cpsrabbit``
 - password: ``canopsis``

### MongoDB Shell

Databases:

 - name: ``admin``, user: ``admin``, password: ``admin``
 - name: ``canopsis``, user: ``cpsmongo``, password: ``canopsis``

## Logs

Logs are stored in the folder ``~canopsis/var/log/``.

## Package managment

The ``build-install.sh`` register informations about installed components in:
``~canopsis/var/lib/pkgmgr/packages``.

## Configuration

Canopsis configuration is located in ``~canopsis/etc``.
