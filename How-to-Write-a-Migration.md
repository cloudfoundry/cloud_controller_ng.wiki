## Why?
Everything that is written for Cloud Controller needs to work for postgres and mysql. 


## Migration Style Guide

### Name all constraints
For uniqueness validations: http://sequel.jeremyevans.net/rdoc/files/doc/schema_modification_rdoc.html#label-Column+options
For foreign keys: http://sequel.jeremyevans.net/rdoc/files/doc/schema_modification_rdoc.html#label-Column+options

If you don't, mysql and postgres will default to different constraint names, this makes it more difficult to edit the constraints in the future. 


### Don't use postgres only features 
Sorry.