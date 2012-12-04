## Explain me the internal metrics

```cps_state```: Is status of component/ressource (states are multiplexed)

```cps_statechange```: (counter): Is metric counter of state change of component / resource. Today, metrics :
* cps_statechange_nok : counter of not ok state (incident counter)
* cps_statechange_0 : counter of ok state (Nagios/Icinga/Shinken OK Status)
* cps_statechange_1 : counter of warning state (Nagios/Icinga/Shinken WARNING Status)
* cps_statechange_2 : counter of critical state (Nagios/Icinga/Shinken CRITICAL Status)

***