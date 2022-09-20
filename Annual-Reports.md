## Adding pages to annual report timeline
1. Download an up-to-date copy of the production database from heroku and apply it to local db 
--or--
Update staging db with production db 
`heroku pg:backups:restore cigionline-production::b676 DATABASE_URL --app cigionline-staging`

2. Obtain page list from `/api/ar_timeline_pages/` from local or staging (whichever is updated)

3. Update the `nodes` variable in `nodes.js` in the annual report repo with the page list 