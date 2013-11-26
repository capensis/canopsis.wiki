The engine filter permits to users to choose which events have to be [[processed|engines]] by [[Canopsis]].

# Filter description

The engine applies filters which are composed of a priority, an action and a rule.

* The priority designates the filter application priority order.
* The action is DROP or PASS designates respectively if an event which matches with the rule will be deleted or [[processed|engines]] by [[Canopsis]].
* The rule parses event field values.

# Filter definition

## Menu

Definition of such filters is possible through the view filter accessible from the filter rules menu.

[[images/filter_menu.png]]

## View

The view filter permits to add/edit/duplicate/delete and define a default action for events which match with none filters.

[[images/filter_view.png]]

## Wizard

In filter editing mode (by pushing the add button or in double clicking on a filter) a wizard with two tabs permits to define a filter properties.

### Options

The tab "options" defines name, priority and action of a filter.

[[images/filter_options.png]]

### Rules

The tab "rule" defines how an event is chosen by the filter in edition.

[[images/filter_rule.png]]