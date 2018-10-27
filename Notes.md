Commands run to backup and restore postgres database from inside a container:

To perform backup:

Assuming 7bbb4f529760 is the id of the source postgres container:

```bash
docker exec -t 7bbb4f529760 pg_dump homelabdevops -U postgres --encoding=UTF8 -f /tmp/homelabdevops.sql
docker cp 7bbb4f529760:/tmp/homelabdevops.sql homelabdevops.sql
scp ./homelabdevops.sql  shade@haasinfra.blingtowers.com:/tmp/homelabdevops.sql
```

ssh onto linux machine

Assuming 54619389d1cd is the id of the target postgres container:
```bash
docker exec -i 54619389d1cd psql -U postgres -c "CREATE DATABASE homelabdevops;"
cat ./homelabdevops.sql | docker exec -i 54619389d1cd psql -U postgres -d homelabdevops
```