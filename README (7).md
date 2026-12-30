# Modernizing to PaaS and Securing Secrets on Google Cloud

A self-managed database VM is replaced with Cloud SQL, and the web server reads the database password from Secret Manager using its own service account.

```
Secret Manager (SqlAdminPassword)
        |  read by sa-web-01
    vm-web-01
        |  SSL connection
Cloud SQL for MySQL 8.4 (sqldb-app)
```

## Steps

1. Delete the database VM and its firewall rule.
2. Create the service account `sa-web-01` and attach it to `vm-web-01`.
3. Create a small Cloud SQL instance (`db-f1-micro`, single zone, SSL only), authorizing only the web server's IP.
4. Create the database `sqldb-app` and the user `sqladmin`.
5. Store the password in Secret Manager and grant `sa-web-01` the Secret Accessor role on that secret only.
6. Fetch the password on the VM and connect with the MySQL client.
7. Check CPU utilization, then delete everything.

## Screenshots

### Old database VM removed
![VM list](vm-instances.png)
### Service account attached
![Cloud Shell output](identity.png)
### Cloud SQL instance and CPU utilization
![Cloud SQL overview](cloud-sql.png)
### Database
![Databases page](database.png)
### Least-privilege access
![Secret permissions](secret-access.png)
### Connection test
The first login was denied, then succeeded after the password was fixed.
![Connection test](connection-test.png)

## What I learned

- The database password and the stored secret must match exactly.
- A server can fetch a password with its own identity, without saving it.

## Next time

Connect over a private IP instead of a public one.
