Set the following environmental variables (for live, must be set in the admin app):
- `NOTIFICATIONS_ON`:
  - "True" or "False" or any string value
  - Flag to toggle notifications on and off; by default, if absent or any value but "True" (case insensitive), notifications are toggled off
  - e.g. `export NOTIFICATIONS_ON=True`
- `PUBLISHING_NOTIFICATION_FROM_EMAIL`:
  - The email address within cigionline.org domain where notification emails are sent from.
- `SENDGRID_API_KEY`:
  - API key given by Sendgrid
- `SLACK_WEBHOOK_URL`:
  - Address specific to the Slack channel intended to receive notifications.
  - Webhooks are created via Slack app management
  - Currently different channels for live, and staging + local (testing channel)

Slack channel specified will be notified when a page is newly published.  
Add users to receive email notifications via "Publish Email Notification" in admin side panel; customize content/status/trigger types for each user.