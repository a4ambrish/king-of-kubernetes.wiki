
# 1 Create POD

```
podman pod create --name postgresql-pod -p 9876:80 -p 15432:5432 -p 15433:5433 -p 15434:5434
```

# 2 Run Container for PGAdmin 
```
podman run --pod=postgresql-pod -e 'PGADMIN_DEFAULT_EMAIL=pgadmin@org.me' -e 'PGADMIN_DEFAULT_PASSWORD=pgadmin' --name pgadmin12 -d dpage/pgadmin4 
```
 ### You may be asked to select repository
![postgres-cluster-1](https://github.com/a4ambrish/king-of-kubernetes/assets/16659736/eafa776f-4331-4858-9064-b6a1b8818293)

# 3 Run Container for PostgreSQL Instance - 1
 ### **create directory at your desired location and change accordingly into below command**

```
podman run --pod=postgresql-pod -v /home/ambrish/postgres-cluster-on-minikube/postgres-data-1:/var/lib/postgresql/data:Z -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -e PGPORT=5432 --name db -d postgres
```


# 2 Run Container for PostgreSQL Instance - 2

```
podman run --pod=postgresql-pod -v /home/ambrish/postgres-cluster-on-minikube/postgres-data-2:/var/lib/postgresql/data:Z -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -e PGPORT=5433 --name db2 -d postgres
```

# 4 Run Container for PostgreSQL Instance - 3

```
podman run --pod=postgresql-pod -v /home/ambrish/postgres-cluster-on-minikube/postgres-data-3:/var/lib/postgresql/data:Z -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -e PGPORT=5434 --name db3 -d postgres
```
# 5 Open PGAdmin on browser at http://localhost:9876
![pgadmin-home](https://github.com/a4ambrish/king-of-kubernetes/assets/16659736/20e9604a-7a69-4031-83a5-fb3849a5112c)

# 6 Add Server 
![postgres-registration](https://github.com/a4ambrish/king-of-kubernetes/assets/16659736/43111158-aaad-480d-a5f7-0bf9d9562203)

# 7 After adding all 3 servers 
![postgres-server-added](https://github.com/a4ambrish/king-of-kubernetes/assets/16659736/1a09dda0-1a32-4ee8-8a4a-35dd202836ba)

# 8 Verify ports are accessible from the host machine using command netstat -tunlp
![image](https://github.com/a4ambrish/king-of-kubernetes/assets/16659736/66b49739-7305-475a-a0a5-b36589803d48)

# 9 Verify directory structure of each postgres instance 


```
├── postgres-data-1
│   ├── base
│   ├── global
│   ├── pg_commit_ts
│   ├── pg_dynshmem
│   ├── pg_hba.conf
│   ├── pg_ident.conf
│   ├── pg_logical
│   ├── pg_multixact
│   ├── pg_notify
│   ├── pg_replslot
│   ├── pg_serial
│   ├── pg_snapshots
│   ├── pg_stat
│   ├── pg_stat_tmp
│   ├── pg_subtrans
│   ├── pg_tblspc
│   ├── pg_twophase
│   ├── PG_VERSION
│   ├── pg_wal
│   ├── pg_xact
│   ├── postgresql.auto.conf
│   ├── postgresql.conf
│   ├── postmaster.opts
│   └── postmaster.pid
├── postgres-data-2
│   ├── base
│   ├── global
│   ├── pg_commit_ts
│   ├── pg_dynshmem
│   ├── pg_hba.conf
│   ├── pg_ident.conf
│   ├── pg_logical
│   ├── pg_multixact
│   ├── pg_notify
│   ├── pg_replslot
│   ├── pg_serial
│   ├── pg_snapshots
│   ├── pg_stat
│   ├── pg_stat_tmp
│   ├── pg_subtrans
│   ├── pg_tblspc
│   ├── pg_twophase
│   ├── PG_VERSION
│   ├── pg_wal
│   ├── pg_xact
│   ├── postgresql.auto.conf
│   ├── postgresql.conf
│   ├── postmaster.opts
│   └── postmaster.pid
├── postgres-data-3
│   ├── base
│   ├── global
│   ├── pg_commit_ts
│   ├── pg_dynshmem
│   ├── pg_hba.conf
│   ├── pg_ident.conf
│   ├── pg_logical
│   ├── pg_multixact
│   ├── pg_notify
│   ├── pg_replslot
│   ├── pg_serial
│   ├── pg_snapshots
│   ├── pg_stat
│   ├── pg_stat_tmp
│   ├── pg_subtrans
│   ├── pg_tblspc
│   ├── pg_twophase
│   ├── PG_VERSION
│   ├── pg_wal
│   ├── pg_xact
│   ├── postgresql.auto.conf
│   ├── postgresql.conf
│   ├── postmaster.opts
│   └── postmaster.pid
└── treeoutput.txt

```
