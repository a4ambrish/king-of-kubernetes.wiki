# 1. Customize port and data directory locations edit as per your requirement
### file name is learn-sql.yml
```
# Save the output of this file and use kubectl create -f to import
# it into Kubernetes.
#
# Created with podman-4.4.1
apiVersion: v1
kind: Pod
metadata:
  annotations:
    bind-mount-options: /hostname/temp-pg-data/pgadmin-data:Z,U
    bind-mount-options: /hostname/temp-pg-data/postres-data-2/data/volume:Z,U
    bind-mount-options: /hostname/temp-pg-data/postres-data-3/data/volume:Z,U
    bind-mount-options: /hostname/temp-pg-data/postres-data/data/volume:Z,U
  creationTimestamp: "2023-08-30T11:39:55Z"
  labels:
    app: learn-sql
  name: learn-sql
spec:
  containers:
  - env:
    - name: PGADMIN_DEFAULT_PASSWORD
      value: postgres
    - name: PGADMIN_DEFAULT_EMAIL
      value: pgadin@org.me
    image: docker.io/dpage/pgadmin4:latest
    name: pgadmin12
    ports:
    - containerPort: 80
      hostPort: 9876
    resources: {}
    securityContext: {}
    volumeMounts:
    - mountPath: /var/lib/pgadmin
      name: home-ambrish-pgadmin-data-host-0
  - args:
    - postgres
    
    env:
    - name: POSTGRES_USER
      value: pr0pm
    - name: POSTGRES_PASSWORD
      value: pr0pm
    - name: PGPORT
      value: "5432"      
    image: docker.io/library/postgres:latest
    name: db
    resources: {}
    volumeMounts:
    - mountPath: /var/lib/postgresql/data
      name: home-ambrish-postres-data-data-volume-host-0
  - args:
    - postgres
    
    env:
    - name: POSTGRES_PASSWORD
      value: pr0pm
    - name: POSTGRES_USER
      value: pr0pm
    - name: PGPORT
      value: "5433"
    image: docker.io/library/postgres:latest
    name: db-2
    resources: {}
    volumeMounts:
    - mountPath: /var/lib/postgresql/data
      name: home-ambrish-postres-data-2-data-volume-host-0
  - args:
    - postgres
    
    
    env:
    - name: PGPORT
      value: "5434"
    - name: POSTGRES_PASSWORD
      value: pr0pm
    - name: POSTGRES_USER
      value: pr0pm
    image: docker.io/library/postgres:latest
    name: db-3
    resources: {}
    volumeMounts:
    - mountPath: /var/lib/postgresql/data
      name: home-ambrish-postres-data-3-data-volume-host-0
  hostname: learn-sql
  restartPolicy: Never
  volumes:
  - hostPath:
      path: /hostname/temp-pg-data/pgadmin-data
      type: DirectoryOrCreate
    name: home-ambrish-pgadmin-data-host-0
  - hostPath:
      path: /hostname/temp-pg-data/postres-data-2/data/volume
      type: DirectoryOrCreate
    name: home-ambrish-postres-data-2-data-volume-host-0
  - hostPath:
      path: /hostname/temp-pg-data/postres-data-3/data/volume
      type: DirectoryOrCreate
    name: home-ambrish-postres-data-3-data-volume-host-0
  - hostPath:
      path: /hostname/temp-pg-data/postres-data/data/volume
      type: DirectoryOrCreate
    name: home-ambrish-postres-data-data-volume-host-0


status: {}


```

# 2. apply to be deployed in kubernetes ( Assuming you have a working minikube environment )

```
kubectl apply -f learn-sql.yml
```


# if you are getting permission issue 
### then you have to change the file permission in minikube ( you can access minikube terminal using command)
```
minikube ssh
```

### change to root using sudo -i

### change file access  for the pgAdmin related directories

```
chmod 777 -R /hostname/temp-pg-data/pgadmin-data/
```
