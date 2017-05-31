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
```
You might need to update the requirements/reinstall:
```
pip3 install -r requirements.txt --user
python3 setup.py install --user
```

Finally, restart the server
`pm2 restart frt_server`

# Backups
Backups are stored in `/srv/BP2016H1/backups`.

New backups will be created every day at midnight.

There is a script for resetting/restoring the database to the state of a certain backup, run ` ./db-rollback <backup-file>` in `/srv/BP2016H1` as a normal user (not pm2!)  
In case you want to create backups before resetting, those are stored in `$HOME/emergency_backups`