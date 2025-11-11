# Deployment Guide (Heroku)

This guide covers deploying the WHIPS Centralized Event Calendar to Heroku.

## Prerequisites
- Heroku account with access to the target app
- Git and Heroku CLI installed
- Rails master key available

## Steps
1. Clone the repo:
git clone https://github.com/500-Service-CSCE-431/Customer-Web-App.git
cd Customer-Web-App

2. Set environment variables in **Heroku → Settings → Config Vars**:
- GOOGLE_CLIENT_ID
- GOOGLE_CLIENT_SECRET
- ANNOUNCEMENT_TEXT
- RAILS_MASTER_KEY

3. Push to Heroku:
git push heroku main
heroku run rails db:migrate -a customer-web-app-fa71930f523c

4. Verify:
- App loads: https://customer-web-app-fa71930f523c.herokuapp.com/
- Login works (Google OAuth)
- Events index renders

## Troubleshooting
- Build failed → `heroku logs --tail`
- DB missing → `heroku run rails db:migrate`
- Rollback → `heroku rollback -a customer-web-app-fa71930f523c`