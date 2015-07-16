This is an ongoing issue to track the test kitchen state across the mongodb cookbook.  As I get some time I will run these tests initially to get a view of where we stand. From there we can choose what tests to fix, enhance, remove etc...



| Instance | Driver | State | Comments |
| ------------ | -------- | ------- | ------- |
| default-ubuntu-1204 |	Vagrant	| Passing | one test, checks mongo started |
| default-ubuntu-1004 |	Vagrant	| Passing | one test, checks mongo started |
| default-debian-720  |	Vagrant	| Passing | one test, checks mongo started |
| default-centos-70	| Vagrant	| Passing | one test, checks mongo started |
| default-centos-65	| Vagrant	| Passing | one test, checks mongo started |
| default-centos-510 |	Vagrant	| Passing | one test, checks mongo started |
| default-mongodb-org-repo-ubuntu-1204 | Vagrant | Failing | [#49](https://github.com/chef-brigade/mongodb-cookbook/issues/49) |
| default-mongodb-org-repo-ubuntu-1004 | Vagrant | Failing | [#50](https://github.com/chef-brigade/mongodb-cookbook/issues/50) |
| default-mongodb-org-repo-debian-720 | Vagrant | Failing | [#51](https://github.com/chef-brigade/mongodb-cookbook/issues/51) |
| default-mongodb-org-repo-centos-70 | Vagrant | Converging | No Tests |
| default-mongodb-org-repo-centos-65 | Vagrant | Converging | No Tests |
| default-mongodb-org-repo-centos-510 | Vagrant | Converging | No Tests |
| replicaset-ubuntu-1204 | Vagrant | Failing | [#52](https://github.com/chef-brigade/mongodb-cookbook/issues/52)  |
| replicaset-debian-720 | Vagrant | Failing | [#53](https://github.com/chef-brigade/mongodb-cookbook/issues/53) Two tests: start mongo, replica set up(failing) |
| replicaset-centos-70 | Vagrant | Failing | [#54](https://github.com/chef-brigade/mongodb-cookbook/issues/54) |
| replicaset-centos-65 | Vagrant | Failing | [#56](https://github.com/chef-brigade/mongodb-cookbook/issues/56) |
| replicaset-centos-510 | Vagrant | Not Executed |  |
| configserver-ubuntu-1204 | Vagrant | Failing | [#57](https://github.com/chef-brigade/mongodb-cookbook/issues/57) |
| configserver-ubuntu-1004 | Vagrant | Failing | [#58](https://github.com/chef-brigade/mongodb-cookbook/issues/58) |
| configserver-debian-720 | Vagrant | Passing | 1 test, start config server |
| configserver-centos-70 | Vagrant | Passing | 1 test, start config server |
| configserver-centos-65 | Vagrant | Failing | [#59](https://github.com/chef-brigade/mongodb-cookbook/issues/59) Converge Hangs |
| configserver-centos-510 |Vagrant | Passing | 1 test, start config server |
| mongos-ubuntu-1204 | Vagrant | Failing | [#60](https://github.com/chef-brigade/mongodb-cookbook/issues/60) |
| mongos-ubuntu-1004 | Vagrant | Failing | [#61](https://github.com/chef-brigade/mongodb-cookbook/issues/61) |
| mongos-debian-720 | Vagrant | Failing | [#62](https://github.com/chef-brigade/mongodb-cookbook/issues/62) |
| mongos-centos-70 | Vagrant | Failing | [#63](https://github.com/chef-brigade/mongodb-cookbook/issues/63) |
| mongos-centos-65 | Vagrant | Failing | [#64](https://github.com/chef-brigade/mongodb-cookbook/issues/64) |
| mongos-centos-510 | Vagrant | Failing | [#65](https://github.com/chef-brigade/mongodb-cookbook/issues/65) |
| mms-monitoring-agent-ubuntu-1204 | Vagrant | Failing | [#66](https://github.com/chef-brigade/mongodb-cookbook/issues/66) |
| mms-monitoring-agent-centos-70 | Vagrant | Failing | [#66](https://github.com/chef-brigade/mongodb-cookbook/issues/67) 2 tests, 1 failure starts mms monitoring agent, 1 pass sets sslRequireValidServerCertificates to false |
| mms-monitoring-agent-centos-65 | Vagrant | Passing | 2 tests passing - starts mms monitoring agent, sets sslRequireValidServerCertificates to false |
| mms-backup-agent-ubuntu-1204 | Vagrant | Failing | [#69](https://github.com/chef-brigade/mongodb-cookbook/issues/69) |
| mms-backup-agent-centos-70 | Vagrant | Failing | [#68](https://github.com/chef-brigade/mongodb-cookbook/issues/68) 2 tests, 1 failure starts mms backup agent, 1 pass sets sslRequireValidServerCertificates to false |
| mms-backup-agent-centos-65 | Vagrant | Passing | Two tests: starts mms backup agent, sets sslRequireValidServerCertificates to false |
| user-management-ubuntu-1204 | Vagrant | Failing | [#48](https://github.com/chef-brigade/mongodb-cookbook/issues/48)  |
| user-management-debian-720 | Vagrant | Failing | [#47](https://github.com/chef-brigade/mongodb-cookbook/issues/47)  |
| user-management-centos-70 | Vagrant | Passing | Three tests: Start mongo, require authentication, create user |
| user-management-centos-65 | Vagrant | Passing | Three tests: Start mongo, require authentication, create user |
| user-management-centos-510 | Vagrant | Passing | Three tests: Start mongo, require authentication, create user |
