When any PR get merged into fabric8-tenant-jenkins repository following course of action get executed through the automated release process

1) Release a new version of fabric8-tenant-jenkins : [jenkins job](https://jenkins.cd.test.fabric8.io/job/fabric8-services/job/fabric8-tenant-jenkins/job/master/) 
2) Update the fabirc8-tenant with new fabric8-tenant-jenkins version : [jenkins job](https://jenkins.cd.test.fabric8.io/job/fabric8-services/job/fabric8-tenant/job/master/)
3) Update the fabric8-jenkins-platform with a new version of fabric8-tenant and release artifacts to maven central : [jenkins job](https://jenkins.cd.test.fabric8.io/job/fabric8-jenkins/job/fabric8-jenkins-platform/job/master/)