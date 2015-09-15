# Getting started with Blockstore-client

**NOTE:** This article is a stub.  It will be expanded upon soon.

The blockstore-client package contains a Python client library and command-line tool for interacting with Blockstore.  The command-line tool is a thin wrapper around the library.

## Installing

The blockstore-client package is built and installed with the standard `distutils` framework.  The commands to do so are:

```
$ python ./setup.py build 
$ sudo python ./setup.py install
```

## Using blockstore-cli

By default, the `blockstore-cli` tool will be installed to `/usr/local/bin`.  Please see the [Getting Started with Blockstore](https://github.com/blockstack/blockstore/wiki/Usage) document on how to use it to interact with Blockstore.

# Client API

The client library is the "rich" API endpoint for Blockstore.  It provides the unified interface to Blockstore's RPC server, Blockstore's DHT, and the 3rd party name profile storage providers of the user's choice.

## A Simple Name Resolver

```
from blockstore import config, client, drivers
import sys
import json

# ---------------------------
# Begin boilerplate
# ---------------------------

# load configuration 
conf = client.get_config()
if conf is None:
   print "Failed to load config"
   sys.exit(1)

# find storage drivers
storage_drivers = conf['storage_drivers']

if storage_drivers is None:
   print "No storage driver(s) defined in the config file.  Please set 'storage=' to a comma-separated list of %s" % ", ".join(drivers.DRIVERS))
   sys.exit(1)

# load and register each storage driver
for storage_driver in storage_drivers.split(","):
    storage_impl = client.load_storage( storage_driver )
    if storage_impl is None:
       print "Failed to load storage driver '%s'" % (storage_driver)
       sys.exit(1)

    rc = client.register_storage( storage_impl )
    if not rc:
       print "Failed to initialize storage driver '%s'" % (storage_driver))
       sys.exit(1)

# connect to blockstored
proxy = client.session(conf['blockstored_server'], conf['blockstored_port'])

# ---------------------------
# End boilerplate
# ---------------------------

# look up a name and print it out
name_rec = proxy.get_name_record( sys.argv[1] )
print json.dumps( name_rec, indent=4 )
sys.exit(0)
```

## Storage Drivers 

## API Reference
