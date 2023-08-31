


```
podman pod create --name postgresql-pod -p 9876:80 -p 15432:5432 -p 15433:5433 -p 15434:5434
```


```
podman run --pod=postgresql-pod -e 'PGADMIN_DEFAULT_EMAIL=pgadmin@org.me' -e 'PGADMIN_DEFAULT_PASSWORD=pgadmin' --name pgadmin12 -d dpage/pgadmin4 
```

```
podman run --pod=postgresql-pod -v /home/ambrish/postgres-cluster-on-minikube/postgres-data-1:/var/lib/postgresql/data:Z -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -e PGPORT=5432 --name db -d postgres
```




```
podman run --pod=postgresql-pod -v /home/ambrish/postgres-cluster-on-minikube/postgres-data-2:/var/lib/postgresql/data:Z -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -e PGPORT=5433 --name db2 -d postgres
```



```
podman run --pod=postgresql-pod -v /home/ambrish/postgres-cluster-on-minikube/postgres-data-3:/var/lib/postgresql/data:Z -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres -e PGPORT=5434 --name db3 -d postgres
```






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
