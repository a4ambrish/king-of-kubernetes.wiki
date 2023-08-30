Run PostgreSQL + PGAdmin in pods using podman

```
podman pod create --name postgres-setup -p 9876:80
```

_This action will generate a pod within podman that accommodates our containers and oversees their operation. We have made port 9876 externally accessible from the pod, redirecting it to port 80, which we utilize for accessing the pgadmin User interface._


```
podman run --pod=postgres-setup \
-e 'PGADMIN_DEFAULT_EMAIL=test@test.com' \
-e 'PGADMIN_DEFAULT_PASSWORD=test@123' \
--name pgadmin12 \ 
-d dpage/pgadmin4  
```

_Please disregard the placeholder credentials provided. It's important to note that we had previously established the port 80 mapping during the pod creation process._


```

podman run --pod=postgres-setup \
-v ~/your/data/volume:/var/lib/postgresql/data:Z \
-e POSTGRES_PASSWORD=test@123 \
-e POSTGRES_USER=postgres \
--name db \
-d postgres

```

**create directory first where you want to store your data**



Please take note: To adjust the SELinux label in Fedora 33, remember to include :Z at the end. Failing to do so could result in permission errors. However, if your distribution does not adhere to SELinux by default, this step might not be necessary.

## Configure pgadmin to use postgres

Open your web browser and navigate to 0.0.0.0:9876. Utilize the same credentials you employed when setting up the pgadmin container in the preceding steps to log in. Upon logging in, you will be presented with a pgadmin home screen


Now click on the Add Server and put name of pod **db** in the database server ip and provide port of the database.

