CREATE ROLE root superuser;
ALTER ROLE root WITH LOGIN;

psql -h localhost -U postgres
psql -h localhost -U django

```
django=# \du
                                   List of roles
 Role name |                         Attributes                         | Member of
-----------+------------------------------------------------------------+-----------
 django    | Superuser                                                  | {}
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
 root      | Superuser                                                  | {}
```
