## Introduction

Before upgrade, it's recommended to make a snapshot or backup your Canopsis with this: [Howto Backup](/capensis/canopsis/wiki/Backup)

## Upgrade Ubik

With `root` on your system:
```
pip install --upgrade git+http://github.com/socketubs/ubik.git@0.1

rm /opt/canopsis/bin/ubik
ln -s $(which ubik) /opt/canopsis/bin/ubik
```

## Stop Canopsis
Please login on Canopsis environment `su - canopsis`
```
hypcontrol stop
```

## Upgrade Python and Python-libs

Please login on Canopsis environment `su - canopsis`
```
ubik update
ubik upgrade python python-libs
```

## Upgrade Canopsis

Please login on Canopsis environment `su - canopsis`
```
ubik update
ubik upgrade
```

## Start Canopsis
Please login on Canopsis environment `su - canopsis`
```
hypcontrol start
```