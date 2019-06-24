# Module Mapping
* Trying to map out which modules are meant to inherit other modules and be expanded on.

Visual diagram:

## Modules
* auth modules, Authentication for applications 
* beacon modules, the beacons system
* Cache Modules, minion data cache interface
* cloud modules, salt-cloud
* engine modules, long-running external system processes
* executors modules, modify how to call an execution module
* fileserver modules, backend access to fileservers (S3, Git, Subversion)
* grains modules, was general grains, now includes a lot of proxy-minion modules
* execution modules, bulk of action code is written and many other modules import
* netapi modules, bind to ports and start a service
* output modules, processes JSON to different formats
* pillar modules, pillars system
* proxy modules, proxy system for low level hardware
* queue modules, for queues to specific applications
* renderer modules, dynamic state manipulation
* returner modules, minion report back system from a job
* roster modules, salt-ssh dependency
* runner modules, masters side execution modules
* sdb modules, simple database commands modules
* serializer modules, similar to output modules?
* state modules, state wrapper of execution modules for application management
* thorium modules, thorium system
* master tops modules, top file stuff?
* wheel modules, manage master config file? (GPG)?

## Module Dependencies
* The engine module can access the execution and runner modules.
* 