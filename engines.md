Canopsis process system events thanks to a set of engines.

[_TOC_]

## Description

There are two types of engines, asynchronous and synchronous.

A synchronous engine belongs to a chain of engines which consume events from [[queues|Glossary#Queue]].

An asynchronous engine is independent from an execution chain of engines and process only events stored in a database.

## Synchronous engines

### Architecture

Here is an architecture view of engines (designed with [CACOO](https://cacoo.com/)).

[[images/Engines_map.png|images/Engines_map.png]]

In this view, two chain of engines and flow of [[event|Event]], [[perfdata|Glossary#perfdata]] and Canopsis configuration are represented.

The event chain is the entry point for all poller/Canopsis events. Its goal is to consume events and transform them into perfdata.

Let's see roles for all engines.

### [[Cleaner]]

The Cleaner aims to clean events sent to Canopsis.

### [[Event filter]]

The filter aims to check if an event has to be destroyed or processed.

### [[Derogation]]

The derogation aims to transform event fields from a poller to Canopsis fields.

### [[Tag]]

The tag aims to fill the tag fields of events.

### [[Perfstore2]]

The perfstore2 aims to save perfdata in the random access database.

### [[Event store]]

The event store saves consumed events in the persistent database or send an alert corresponding to an inconsistent event.

### [[Alerts]]

The alerts cleaner aims to clean alerts.

### [[Alert counter]]

The alert counter count number of alerts by alert type.

### [[Topology]]

The topology check rules with input alerts.

### [[Selector]]

The selector calculates a worst state about input alerts.

## Asynchronous engines

### [[CollectDGW]]

### [[SLA]]

Calculate SLA of system services.

### [[Consolidation]]

Do consolidation/aggregation on perfdata.

### [[Perfstore2_rorate]]

Switch perfdata from the random access database to the persistent database.