The canopsis broker module is natively present in shinken distribution. You nead at least shinken 1.2.2.

You only need to enable the broker module and at least configure the canopsis host address

Edit the ```etc/shinken-specific.cfg``` and add ```Canopsis``` to the list of enabled modules
<pre>
define broker {
  ...
  modules Livestatus, Simple-log, WebUI, Canopsis
  ...
}
</pre>

In the same file, search for the ```Canopsis``` module and at least set the host directive to canopsis host address
<pre>
define module{
       module_name          Canopsis
       module_type          canopsis
       host                 xxx.xxx.xxx.xxx
       port                 5672
       user                 guest
       password             guest
       virtual_host         canopsis
       exchange_name        canopsis.events
       identifier           shinken-1
       maxqueuelength       50000
       queue_dump_frequency 300
}
</pre>

The broker module allow dynamic connection loss and reconnect with canopsis amqp message bus without loss of events. You should consider to set ```maxqueuelength``` (the maximum number of events that should be kept in case of connection loss). 