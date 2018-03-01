1. `bosh ssh` onto the database instance
1. `sudo su`
1. `bosh manifest` and locate the `ccdb` password
1. `/var/vcap/packages/mariadb/bin/mysql -ucloud_controller -p"PASSWORD" -P 3306 -h sql-db.service.cf.internal cloud_controller`
