For start Canopsis on boot you can use ```/opt/canopsis/etc/init.d/canopsis``` as init script.

Create symlink

    ln -s /opt/canopsis/etc/init.d/canopsis /etc/init.d/

## RHEL and CentOS

Add script to startup process

    chkconfig --add canopsis

Check configuration

    chkconfig | grep canopsis