A [consolidation](#consolidation) permits to generate a new metric in [aggregating](#aggregation) a set of metrics and in crushing aggregated values in one final metric.

An example of consolidation is drawn in the following figure.

[[images/consolidation.png]]

Four graphs are represented vertically, separated by an horizontal dotted line: "metric 1", "aggregation 1", "aggregation 2" and "consolidation". 

All graphs provide values where the abscissa axis is in time, and ordinate in the same arbitrary unit. 

The two intervals [t0; t1[ and [t1; t2[ are defined with the same duration and the last interval [t2; now] is less longer than previous ones.

Finally, there are [aggregation operations](#operation) between the "metric 1" and "aggregation 1" graphs and [consolidation operations](# aggregation and consolidation) between the both aggregations graphs and the consolidation graph.

Let's see how [aggregation](#aggregation) and [consolidation](#consolidation) works.

# Aggregation

## Description

An aggregation is a function which takes in parameter one metric, one aggregation [operation](#operation) and one aggregation interval.

The aggregation process starts to group metric values which are in the same aggregation interval (in the previous figure, the interval [t0; t1[ is composed of five values).

Then the aggregation [operation](#operation) is applied on each aggregation interval and it generates a new metric where values are positioned at the beginning of their aggregation interval (the result of values between t0 and t1 is at t0).

## Example

Let a metric related to a service [[sla]], you can get the average sla per day in selecting the aggregation operation mean and an aggregation interval of one day.

# Consolidation

## Description

A consolidation generates one metric per consolidation operation from at least one aggregation. While consolidation metric component and resource names are customizable, the metric name is the consolidation operation name.

The consolidation operation is applied for every aggregation values at the same position on the abscissa axis. It implies all aggregation must have the same aggregation interval.

## Example

Let five aggregations A1, A2, A3, A4 and A5 which are respectively mean per day of [[sla]] of all services of one server "S". You can get the general mean per day of S [[sla]] in applying the consolidation operation mean on all aggregations.

## Engine configuration

The engine consolidation is dedicated to calculate consolidations from Canopsis input events.

In order the parameterize such consolidations, let's go to the view consolidation from the consolidation menu.

[[images/consolidation_menu.png]]

The view consolidation allows you to edit/add/delete/search/import/export consolidations.

[[images/consolidation_view.png]]

In editing mode (after double clicking on an existing consolidation or in pushing the button "add"), a wizard with different tabs allows you to configure the consolidation.

The tab "options" permits to set consolidation, component and resource names of the metrics to generate.

[[images/consolidation_options.png]]

The tab "consolidation" defines the aggregation interval and the aggregation/consolidation operations.

[[images/consolidation_consolidation.png]]

Finally, the tab "filter" permits to select metrics to aggregate and to consolidate.

[[images/consolidation_filter.png]]

When you have set up your consolidation, the engine will calculate the consolidation and reveals you number of metrics which have been aggregated and the consolidation time processing.

# Aggregation/Consolidation Operations

Here are the list of available operations for aggregations and consolidations

## Aggregation only

### First 
Select the first value.
### Last
Select the last value.

## Aggregation and consolidation

### Min
Select the minimal value.
### Max
Select the maximal value.
### Mean
Select the mean value (sum(values) / count(values)).
### Delta
Select the delta value (max(values) - min(values))
### Sum
Select the sum value.