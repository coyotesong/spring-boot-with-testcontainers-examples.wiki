# Database TestContainers

These are the relational databases officially supported by
[Test Containers](https://testcontainers.com/modules/?category=relational-database&language=java).

## Docker Containers

| Name                                                            | Default Image Name                         | Guest OS               | Latest Version                                                     |
|-----------------------------------------------------------------|--------------------------------------------|------------------------|--------------------------------------------------------------------|
| [ClickHouse](https://testcontainers.com/modules/clickhouse/)    | yandex/clickhouse-server:18.10.3           | Ubuntu 20.04 or Alpine | [24.6.2.17](https://hub.docker.com/r/clickhouse/clickhouse-server) |
| [Cockroach DB](https://testcontainers.com/modules/cockroachdb/) | cockroachdb/cockroach:v22.2.3              | RHEL 9.4               | [v23.2.8](https://hub.docker.com/r/cockroachdb/cockroach)          |
| [DB2](https://testcontainers.com/modules/db2/)                  | ibmcom/db2:11.5.0.0a                       | RHEL 8.6               | [11.5.8.0](https://hub.docker.com/r/ibmcom/db2)                    |
| [MariaDB](https://testcontainers.com/modules/mariadb/)          | mariadb:10.5.5                             | Ubuntu 24.04           | [11.4.2](https://hub.docker.com/_/mariadb)                         |
| [MySQL](https://testcontainers.com/modules/mysql/)              | mysql:5.7.34                               | Oracle Linux 9.4       | [9.0.0](https://hub.docker.com/_/mysql)                            |
| [OceanBase CE](https://testcontainers.com/modules/oceanbase/)   | oceanbase/oceanbase-ce:4.2.2               |                        | [4.3.0](https://hub.docker.com/r/oceanbase/oceanbase-ce)           |
| [Oracle Free](https://testcontainers.com/modules/oracle-free/)  | gvenzl/oracle-free:23.4-slim-faststart     | Oracle Linux           | [23.4](https://hub.docker.com/r/gvenzl/oracle-free)                |
| [Oracle XE](https://testcontainers.com/modules/oracle-xe/)      | gvenzl/oracle-xe:21-slim-faststart         | Oracle Linux 8.9       | [21.1.3](https://hub.docker.com/r/gvenzl/oracle-xe)                |
| [PostGIS](https://testcontainers.com/modules/postgis/)          | postgis/postgis:12-3.0                     | Debian or Alpine       | [16-3.4]( https://hub.docker.com/r/postgis/postgis)                |
| [PostgreSQL](https://testcontainers.com/modules/postgresql/)    | postgres:16-alpine                         | Debian or Alpine       | [16.3](https://hub.docker.com/_/postgres)                          |
| [QuestDB](https://testcontainers.com/modules/questdb/)          | questdb/questdb:6.5.3                      | ?                      | [8.0.3](https://hub.docker.com/r/questdb/questdb)                  |
| [SQL Server](https://testcontainers.com/modules/mssql/)         | mcr.microsoft.com/mssql/server:2022-latest | Ubuntu 20.04           | [2202-latest](https://hub.docker.com/r/microsoft/mssql-server)     |
| [TiDB](https://testcontainers.com/modules/tidb/)                | pingcap/tidb:v6.1.0                        | Rocky Linux 9.4        | [v8.2.0](https://hub.docker.com/r/pingcap/tidb)                    |
| [Timescale](https://testcontainers.com/modules/timescale/)      | timescale/timescaledb:2.1.0-pg11           | ?                      | [2.15.3](https://hub.docker.com/r/timescale/timescaledb)           |
| [Trino](https://testcontainers.com/modules/trino/)              | trinodb/trino:352                          | RHEL 9.4               | [452](https://hub.docker.com/r/trinodb/trino)                      |
| [YugabyteDB](https://testcontainers.com/modules/yugabytedb/)    | yugabytedb/yugabyte:2.14.4.0-b26           | AlmaLinux 8.10         | [2.20.5.0](https://hub.docker.com/r/yugabytedb/yugabyte)           |

## Notes

- [Db2 Community Edition for Docker](https://www.ibm.com/docs/en/db2/11.5?topic=deployments-db2-community-edition-docker)
- [DB2](https://testcontainers.com/modules/db2/) is moving from hub.docker.com/r/ibmcom/db2 to icr.io/db2_community/db2.
- These are not official Oracle images - you can download the official ones at [https://github.com/oracle/docker-images](https://github.com/oracle/docker-images).
  you need to build your own images.
- [Presto](https://testcontainers.com/modules/presto/) has been superceded by Trino
- [Synthesized Test Data Kit (TDK)](https://testcontainers.com/modules/synthesized/) is a tool designed
  for database masking and generation of other databases. This looks interesting but is outside of
  the current scope.

### Relational Databases

| Name        | Description                                                                                                                                                      |
|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| DB2         | IBM Db2 is a family of data management products, including database servers.                                                                                     |
| MariaDB     | MariaDB is a community-developed, commercially supported fork of the MySQL relational database management system.                                                |
| MySQL       | MySQL is an open-source relational database management system.                                                                                                   |
| Oracle Free | Oracle Database Free is a free edition of the world’s leading database specifically designed for anybody to develop, learn, and run on Oracle Database for free. |
| Oracle-XE   | Oracle Database Express Edition is a free, smaller-footprint edition of Oracle Database.                                                                         |
| PostGIS     | PostGIS extends the capabilities of the PostgreSQL relational database by adding support for storing, indexing, and querying geospatial data.                    |
| PostreSQL   | PostgreSQL, also known as Postgres, is a free and open-source relational database management system emphasizing extensibility and SQL compliance.                |
| SQL Server  | Microsoft SQL Server is a relational database management system.                                                                                                 |

### Cloud/Distributed Relational Databases

| Name        | Description                                                                                                                                                                                                                                       |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Clickhouse  | ClickHouse is an open-source database management system for analytical processing that allows users to generate reports using SQL queries in real-time.                                                                                           |
| CockRoachDB | CockroachDB is an open-source, cloud-native, resilient, distributed SQL database.                                                                                                                                                                 |
| OceanBase   | OceanBase is an open source unlimited scalable distributed database for data-intensive transactional and real-time operational analytics workloads, with ultra-fast performance that has once achieved world records in the TPC-C benchmark test. |
| TiDB        | TiDB is an open-source NewSQL database that supports Hybrid Transactional and Analytical Processing workloads. It is MySQL compatible and can provide horizontal scalability, strong consistency, and high availability.                          |
| Trino       | Trino is an open-source distributed SQL query engine designed to query large data sets distributed over one or more heterogeneous data sources.                                                                                                   |
| YugabyteDB  | YugabyteDB is a high-performance transactional distributed SQL database for cloud-native applications.                                                                                                                                            |

### Timeseries Databases

| Name      | Description                                                                                                                                                                                                                                                                   |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| InfluxDB  | InfluxDB is an open-source time series database for storage and retrieval of time series data in fields such as operations monitoring, application metrics, Internet of Things sensor data, and real-time analytics.                                                          |
| QuestDB   | QuestDB is an open-source time-series database for high throughput ingestion and fast SQL queries with operational simplicity. It supports schema-agnostic ingestion using the InfluxDB line protocol, PostgreSQL wire protocol, and a REST API for bulk imports and exports. |
| Timescale | An open-source time-series SQL database optimized for fast ingest and complex queries. Packaged as a PostgreSQL extension.                                                                                                                                                    |

## Server Details

| Name         | Server                    | Driver                                     | Username        |
|--------------|---------------------------|--------------------------------------------|-----------------|
| ClickHouse   | ClickHouse 21.3.20.1      | clickhouse-jdbc 0.3.2                      | default         |
| Cockroach DB | PostgreSQL 13.0           | PostgreSQL JDBC Driver 42.7.3              | root            |
| DB2          | DB2/LINUX SQL110580       | IBM... 4.25.13                             | db2inst1        |
| InfluxDB     | ~failing~                 |                                            |                 |
| MariaDB      | MariaDB 11.4.2            | MariaDB Connector/J 3.3.3                  | test            |
| MySQL        | MySQL 9.0.0               | MySQL Connector/J 8.3.0                    | test@172.17.0.1 |
| OceanBase CE | ~failing~                 |                                            |                 |
| Oracle Free  | Oracle Database ??        | Oracle JDBC Driver 21.9.0                  | TEST            |
| Oracle XE    | Oracle Database 21c (XE)  | Oracle JDBC Driver 21.9.0                  | TEST            |
| PostgreSQL   | PostgreSQL 16.3           | PostgreSQL JDBC Driver 42.7.3              | test            |
| QuestDB      | PostgreSQL 11.3           | PostgreSQL JDBC Driver42.7.3               | admin           |
| SQL Server   | MSSQL 16.00.4065          | MSSQL JDBC Driver 12.6 for SQL Server 12.6 | sa              |
| TiDB         | MySQL 8.0.11-TiDB-v8.2.0  | MySQL Connector/J 8.3.0                    | root@172.17.0.1 |
| Timescale    |                           | PostgreSQL JDBC Driver                     | test            |
| Trino        | Trino 452                 | Trino JDBC Driver 452                      | test            |
| YugabyteDB   | PostgreSQL 11.2           | PostgreSQL JDBC Driver 42.3.5-yb-6         | yugabyte        |
