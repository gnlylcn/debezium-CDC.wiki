# Welcome to the debezium-CDC wiki!

## Overview
The manual installation procedure is described.
## Installing Kafka
https://docs.confluent.io/platform/current/installation/installing_cp/rhel-centos.html

## Installing PostgreSQL

ps -ef |grep postgres

yum install -y epel-release

yum install centos-release-scl-rh

yum install postgresql14-devel

Core build utilities
yum update && yum install -f -y software-properties-common build-essential pkg-config git postgresql-server-dev-14

PostGIS dependency
yum install -f -y libproj-dev liblwgeom-dev

Protobuf-c dependency (requires a non-stable Debian repo)
add-apt-repository "deb http://ftp.debian.org/debian testing main contrib" && yum update
yum install -y libprotobuf-c-dev=1.2.1-1+b1

Once the wal2json plug-in has been installed, the database server should be configured.
git clone https://github.com/eulerto/wal2json.git
$ cd wal2json

Make sure your path includes the bin directory that contains the correct pg_config
$ PATH=/path/to/pg/bin:$PATH
$ USE_PGXS=1 make
$ USE_PGXS=1 make install

cd /var/lib/pgsql/11/data/

postgresql.conf , configuration file parameters settings
############ REPLICATION ##############

MODULES
shared_preload_libraries = 'wal2json'

REPLICATION
wal_level = logical
max_wal_senders = 4
max_replication_slots = 4

CREATE ROLE name REPLICATION LOGIN;

pg_hba.conf , configuration file parameters settings
############ REPLICATION ##############
local replication postgres trust
host replication postgres 127.0.0.1/32 trust
host replication postgres ::1/128 trust
## Configuring and Deploying Connectors
## Testing
## Resources




java --version

sudo yum install java-11-openjdk-devel

sudo yum install curl which

sudo rpm --import https://packages.confluent.io/rpm/7.0/archive.key

vi /etc/yum.repos.d/confluent.repo

[Confluent]

name=Confluent repository

baseurl=https://packages.confluent.io/rpm/7.0

gpgcheck=1

gpgkey=https://packages.confluent.io/rpm/7.0/archive.key
# # 
enabled=1

[Confluent-Clients]

name=Confluent Clients repository

baseurl=https://packages.confluent.io/clients/rpm/centos/$releasever/$basearch

gpgcheck=1

gpgkey=https://packages.confluent.io/clients/rpm/archive.key

enabled=1

sudo yum clean all && sudo yum install confluent-community-2.13

/usr/bin/connect-standalone



Installing PostgreSQL

4. #Configuring and Deploying Connectors
5. Testing
6. Resources