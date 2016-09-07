## Why?
Everything that is written for Cloud Controller needs to work for postgres and mysql. 


<br><br><br>
## Risks in our Migrations

### Migrations are not wrapped in transactions

If anything goes wrong, they will not rollback. [Here is an example](https://github.com/cloudfoundry/cloud_controller_ng/blob/master/db/migrations/20160802210551_add_salt_and_encrypt_buildpack.rb) of where that could be difficult to fix if the migration blew up in middle of everything

### 20160802210551_add_salt_and_encrypt_buildpack.rb

This migration adds encryption and is not backwards compatible. 


<br><br><br>
## Migration Style Guide

### Name all constraints

If you don't, mysql and postgres will default to different constraint names, this makes it more difficult to edit the constraints in the future. 

- [Example](https://github.com/cloudfoundry/cloud_controller_ng/blob/master/db/migrations/20160817214144_space_isolation_segment_association.rb)
- [Docs for uniqueness validations](http://sequel.jeremyevans.net/rdoc/files/doc/schema_modification_rdoc.html#label-Column+options)
- [Docs for foreign keys](http://sequel.jeremyevans.net/rdoc/files/doc/schema_modification_rdoc.html#label-Column+options)

### Uniquness constraints with null 

If you write a uniqueness constraint where any of the values can be `null`, remember that `null != null`.
For example the values `[1, 1, null]` and `[1, 1, null]` are unique. 


### Don't use postgres only features 
Sorry.