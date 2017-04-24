First run:
```
sudo su pm2
```

Common commands:
```
pm2 frt_server restart
pm2 frt_server stop
pm2 frt_server start
pm2 logs [--lines 200]
```

# Updating
```
sudo su pm2
git pull
pm2 frt_server restart
```

# Backups
Backups are stored in `/srv/BP2016H1/backups`.

New backups will be created every day at midnight.