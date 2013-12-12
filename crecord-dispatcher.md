**Overview** 
This engine's purpose is to load and tell other engines to process crecords treatment accordingly to their types.

**glossary** 
* _crecords_ are database objects generated thanks to the Canopsis UI, which are engine treatment descriptors. They hold required information to make engines work properly.

**Asynchronous beat method** 

This method performs the following action as described below:

* This engine works on the beat method witch is called each `self.beat_interval` seconds. Each time this method is called, a database lock is performed on a single document identified by `{crecord_type : 'dispatcher_lock'}`. This lock aims to prevent optional other dispatcher instances to perform the same crecords selection action at the same moment.

* Once dispatcher engine gets database lock, it starts selecting crecords for following types `['selector', 'consolidation', 'topology', 'derogation']` (SLA engine is fed from selectors crecords witch are also targeted to _sla_ engine when necessary). Crecords selection from database is based on following rules : 
 * crecord_type is one of these `['selector', 'consolidation', 'topology', 'derogation']`
 * crecord is enabled 
 * One of the following is matched for any crecord:
 next_ready_time or last_dispatch_update property is not set: this means crecord has not been processed yet
 last_dispatch_update date is below now minus one minute: this prevents crecords lock cases
 The crecord is not yet loaded and next_ready_time is in the past: This means crecord is available again.

* When records are selected, they are updated with loaded property set to true and last_dispatch_update set to current time. Then database dispatcher lock document is set to false and becomes available for any other dispatcher operation

* On crecord load, the selected list is iterated and depending on their types, crecords are sent to internal amqp queues where respective engine will grab them in fifo style. When a crecrod selector is being sent, it is tested and when sla processing have to be performed, selector crecord is sent to sla queue. When an engine gets a new event to process, its internal descriptor makes engine do system operation accordingly and then, crecord is updated to set loaded status and next_ready_time to values false and current time + DISPATCHER_READY_TIME constant (defined in cengine super class)



This processing style 
