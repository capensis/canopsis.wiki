## Configure authentication provider

Edit the file ``~canopsis/etc/webserver.conf``:

```ini
# ...

[auth]

providers=authkey,cas

# ...
```

Then restart the webserver with:

```
# su - canopsis
$ service webserver restart
```

## Configure web interface

1. In the menu ``Authentication Systems``, open the form ``Auth Systems``
2. Add a new authentication system, and select ``casconfig``
3. Reload the interface
4. Open the form ``Authentication Systems / CAS``
