_Draft_

## Format
```
{
 actions: [ ],
 conditions: {
   time_conditions: [ ],
   event_conditions: [ ],
   metro_conditions: [ ]
 }
}
```

## actions

### Type: override
This action override value of an event
Ex:
```
{
  type: "override",
  field: <FIELD_NAME>,
  value: <VALUE_TO_OVERRIDE>
}
```

## time_conditions

### Type: time_interval
Ex:
```
{
  type: "time_interval",
  startTs: <TIMESTAMP>,
  stopTs: <TIMESTAMP>
}
```
`True` if `timestamp` >= `startTs` and `timestamp` <= `stopTs`

## event_conditions

## metro_condition