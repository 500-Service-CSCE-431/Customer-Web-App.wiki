# Backup & Recovery Playbook

## Scheduled / Manual Backups
Create a one-click backup of Heroku Postgres:
heroku pg:backups:capture -a customer-web-app
heroku pg:backups:download -a customer-web-app

## Restore from a Backup
To restore a previous backup:

1. List available backups:
   heroku pg:backups -a customer-web-app

2. Generate a temporary URL for the backup:
   heroku pg:backups:url b001 -a customer-web-app

3. Restore it (replace the URL below with your generated one):
   heroku pg:backups:restore 'https://xfrtu.s3.amazonaws.com/...dump' DATABASE_URL -a customer-web-app

*Note:* Backup URLs expire after 10 minutes. Generate a new one when needed.

## App Rollback (bad deploy)
heroku rollback -a customer-web-app-fa71930f523c

## Disaster Recovery Checklist
- App shows 500 → check `heroku logs --tail`
- DB migration failed → run migrations
- OAuth failure → verify GOOGLE_CLIENT_ID/SECRET in Config Vars
- Announcements → update `ANNOUNCEMENT_TEXT` to warn users