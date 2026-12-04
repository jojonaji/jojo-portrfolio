# Jojo portfolio site (static, ready for Vercel)

Everything is in `index.html` (no build step). This branch tries a Kapture-style bento grid layout; the previous design is kept at `classic.html`. Fonts load from Google Fonts; the music pill loads YouTube's player.

## Deploy (pick one)
1. **Vercel CLI** (from this folder on your computer): `npx vercel --prod` and sign in when asked. Framework preset: Other. No build command, output directory `.`
2. **GitHub + Vercel**: push this folder to a new GitHub repo, then vercel.com/new, Import that repo, Framework: Other, Deploy.

## Things to edit later
- Music playlist: search `MUSIC_PLAYLIST` in index.html and paste the full YouTube Music share link (playlist must be Public or Unlisted).
- Case studies: search `const PROJ=[` and set each card's `href` (for example `work/ledger.html`). Empty href = the card does not navigate.
- Voice notes: search `VN_ENDPOINT` and paste the form-service endpoint.
