With ```send_event``` command you can send event (via webservice) to Canopsis.

## Authentication key

Firstly, you must get your ```Authentication key``` in web UI (```Build -> Accounts -> right-click -> Authentication key```)

## Get command

Two way, use directly in canopsis environment or download on github project [send_event](https://github.com/capensis/canopsis/blob/develop/sources/canotools/bin/send_event).

## Examples

Now you can use command:

    echo '{
      "connector_name": "vtom",
      "event_type": "log",
      "source_type": "resource",
      "component": "NOM_de_la_machine",
      "resource": "NOM_du_JOB",
      "state": 0,
      "output": "MESSAGE",
      "display_name": "DISPLAY_NAME"
    }
    ' | send_event -s <CANOPSIS>:8082 -a <AUTH_KEY>

**Note:** you can specify ```timestamp``` field for specify unix timestamp of event.