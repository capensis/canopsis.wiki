## How to connect my Nagios/Icinga ?

See this [page](/capensis/canopsis-nagios)

***

## How to connect my Shinken ?

See this [page](/capensis/canopsis/wiki/Shinken)

***

## How to find BDD Size ?

Open shell with ```Canopsis``` user and type:

    cps_mongostat

you can also type:

    du -hcs var/lib/mongodb/*

***

## How to force ```perfdata``` rotation ?

    $ python
    import pyperfstore2
    manager = pyperfstore2.manager()
    manager.rotateAll()

***

## How to access to rabbitMQ UI ?

you could access to RabbitMQ UI with this url :

[http://IP_CANOPSIS_SERVER:55672](http://IP_CANOPSIS_SERVER:55672)

* login : guest
* mdp : guest

With that, you could see messages in AMQP queues.

***