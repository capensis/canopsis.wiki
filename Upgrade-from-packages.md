## Introduction

Before upgrade, it's recommended to make a snapshot or backup your Canopsis with this: [Howto Backup](/capensis/canopsis/wiki/Backup)

## Upgrade Ubik

With `root` on your system:
```
pip -v install --upgrade git+http://github.com/socketubs/ubik.git@0.1

rm /opt/canopsis/bin/ubik
ln -s $(which ubik) /opt/canopsis/bin/ubik
```

## Upgrade Python and Python-libs

## Upgrade Canopsis