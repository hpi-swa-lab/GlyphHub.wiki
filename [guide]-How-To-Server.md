First run:
```
sudo su pm2
```

Common commands:
```
pm2 restart frt_server
pm2 stop frt_server
pm2 start frt_server
pm2 logs [--lines 200]
```

# Updating
```
sudo su pm2
cd /srv/BP2016H1/
git pull
pm2 restart frt_server
```

# Backups
Backups are stored in `/srv/BP2016H1/backups`.

New backups will be created every day at midnight.