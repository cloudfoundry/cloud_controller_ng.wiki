## Why?
Everything that is written for Cloud Controller needs to work for postgres and mysql. 


## Migration Style Guide

### Name all constraints

If you don't, mysql and postgres will default to different constraint names, this makes it more difficult to edit the constraints in the future. 

- [Example](https://github.com/cloudfoundry/cloud_controller_ng/blob/master/db/migrations/20160817214144_space_isolation_segment_association.rb)
- [Docs for uniqueness validations](http://sequel.jeremyevans.net/rdoc/files/doc/schema_modification_rdoc.html#label-Column+options)
- [Docs for foreign keys](http://sequel.jeremyevans.net/rdoc/files/doc/schema_modification_rdoc.html#label-Column+options)


### Don't use postgres only features 
Sorry.