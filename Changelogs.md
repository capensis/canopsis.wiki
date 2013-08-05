## Version `201307`
* Widget wizard refactoring with default and advanced mode
* Add thumbs for select widget
* Add perfdata cache (`Redis`) for store plain data and relieve `MongoDB`
* Compress plain perfdata on all the day
* Rebuild `consolidation` engine
* Tweak `tag` engine performance
* Add widget `Trends`
* Add widget `Progressbar`
* Use `MongoDB` aggregator instead map/reduce for `selector` engine
* Display `ETA` (Estimated Time of Arrival) in trend tooltip of `line_graph`
* Add avatar personalisation
* Many bugfixes

### Howto Update:
Before process, it's good thing to make a full backup or snapshot.
```
# with "root"
pip install --upgrade git+http://github.com/socketubs/ubik.git@0.1

# with "canopsis"
hypcontrol stop
ubik update
ubik install redis-conf
ubik upgrade
hypcontrol start
pyperfstore2 update
```

## Version `201303`
* All JavaScript core is minimized for better load time
* Rebuild reporting process and time format in webservice exchanges
* New engine `Consolidation`: Aggregate vertically (mean, sum ...) many metrics
* New engine `Topology` (beta): Add dependencies for state computing
* New main bar disposition
* Deal with webservices with your `auth_key`
* Create your own widget ([wiki](https://github.com/capensis/canopsis/wiki/Create-your-own-widgets))
* Add time navigation on widgets `Line graph`
* Add second Y-Axis on widgets `Line graph` when unit of metrics are different
* Add flags on line graph to symbolize events
* New wiki index page: [Index](https://github.com/capensis/canopsis/wiki)
* Now, we use [Transifex](https://www.transifex.com/) for collaborative translations, you can contribute [here](https://www.transifex.com/projects/p/canopsis/)
* Add debuging tools for javascript ui (capserjs)
* Many bugfixes
* Updated packages: `webcore`, `pyperfstore2`, `wkhtmltopdf-libs`, `canolibs`, `amqp2engines`, `canotools`, `celery-libs`, `webcore-libs`, `python-libs`, `mongodb-conf`