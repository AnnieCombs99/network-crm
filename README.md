# Network CRM

A private personal-network CRM. The app is a single static page; all contact
data lives in a private Supabase project, gated behind a login. Nothing in this
repository contains contact information.

## Use it
Open the hosted page, sign in, and your contacts load from the cloud. Every
edit auto-saves and syncs across devices.

## Sharing with a partner
Both people sign in with the **same Supabase login** to see and edit the same
live data. Share the URL and the login credentials privately — never commit
them here.

## Tech
- Single-file HTML/CSS/JS front end (`index.html`)
- [Supabase](https://supabase.com) for auth + storage (one JSON record per user)
- Hosted as a static page (e.g. GitHub Pages)
