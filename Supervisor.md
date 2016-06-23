# Supervisor configuration

```
[program:grimreaper]
command=grimreaper -verbose vvv -stdout
autostart=true
autorestart=true
startretries=10
user=fcgi
directory=/var/wwww/fcgi/
stdout_logfile=/var/log/grimreaper.log
stdout_logfile_maxbytes=50MB
stdout_logfile_backups=10
```