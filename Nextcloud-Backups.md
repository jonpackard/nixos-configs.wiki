Reference: https://docs.nextcloud.com/server/latest/admin_manual/maintenance/backup.html

```
sudo nextcloud-occ maintenance:mode --on
sudo -u nextcloud pg_dump nextcloud -f /storage/nextcloud/backup/nextcloud-sql-`date +"%Y-%m-%d"`.bak
sudo rsync -Aavx /storage/nextcloud/ /exthdd/nextcloud-backup/nextcloud-backup-`date +"%Y-%m-%d"`/
sudo nextcloud-occ maintenance:mode --off
```
