# Instalação do Mongodb no Servidor Ubuntu

```
sudo apt-get update && sudo apt-get upgrade
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
sudo apt-get update && sudo apt-get upgrade
service mongod status
```

Ver se o mongo está ouvindo na parta 27017

```
sudo netstat -tnlp
```
Ediar o arquivo mongod.conf para permitir conexões externas
```
sudo vim /etc/mongod.conf
```
# mongod.conf
```
# for documentation of all options, see:
#   http://docs.mongodb.org/manual/reference/configuration-options/

# Where and how to store data.
storage:
  dbPath: /var/lib/mongodb
  journal:
    enabled: true
#  engine:
#  mmapv1:
#  wiredTiger:

# where to write logging data.
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

# network interfaces
net:
  port: 27017
  bindIp: 0.0.0.0


#processManagement:

#security:

#operationProfiling:

#replication:

#sharding:

## Enterprise-Only Options:

#auditLog:

#snmp:

```
