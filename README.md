# Concoction Creator V5

A GitHub Pages-ready workshop activity with a 25-part bottle, six bottle designs, five stoppers, labels, notes, team submission and facilitator results gallery.

## Quick test without any setup
Open `index.html` in a browser and choose **solo mode**. All bottle creation and JSON export features work offline. The online workshop and facilitator features require Supabase.

## Enable separate workshops and submissions
1. Create a project at https://supabase.com/ (review your organisation's information-governance rules before using a third-party service).
2. In Supabase **SQL Editor**, paste and run `supabase-setup.sql` once. This creates the tables and RPC functions.
3. From **Project Settings > API**, copy your **Project URL** and **publishable/anon key** into `config.js`. Never use a `service_role` or other secret key in browser code.
4. Upload `index.html`, `style.css`, `app.js`, and `config.js` to the **root** of your GitHub Pages repository (or unzip locally and upload the files). Keep `supabase-setup.sql` and this README for your records.
5. In GitHub, enable **Settings > Pages > Deploy from a branch** and select the root folder of your publishing branch.
6. Open the site, select **Facilitator**, create a workshop, and save the private facilitator key somewhere secure. Share only the six-character workshop code with teams.
7. Teams enter the code, complete their concoction and click **Finish & submit**. The facilitator selects **Refresh results** to see completed bottles and export the submissions as JSON.

## Important operational notes
- GitHub Pages alone cannot collect submissions. Until Supabase is configured, use solo mode only.
- The **workshop code is a joining code**, not an access-control credential. Anyone who knows it can join and submit. The **private facilitator key** controls access to results. Do not share it with participants. It is not an individual user account; possession of the key grants access.
- The facilitator key is displayed after creation. Save it before closing the browser. It is not stored automatically.
- Workshop results are stored in your Supabase project, not GitHub. You are responsible for retention, deletion, appropriate consent and data protection. Ask participants not to enter personal or sensitive information in notes.
- There is no account sign-in, spam prevention, edit-after-submit, submission closing or deletion interface in this version. Do not use it as a high-security public survey without adding abuse controls, authentication and retention management.
- The six bottle designs are custom SVG illustrations, not external image assets. Stoppers use emoji and their appearance varies by device.
- For a full test, use two different browser windows: create a workshop as facilitator, join with its code as a team, submit and refresh the facilitator dashboard.
- To update an existing GitHub Pages project, **back up V4** first, then replace the published files with the four web files above.

## V5 visual and workflow refinement
- The Create stage now contains the brainstorming notes before ingredient entry.
- The bottle is plain during Create; stoppers appear during Personalise and labels when naming.
- Six bottle shapes, nine glass-look stopper motifs and seven decorative label themes.
- The main export is now a PNG image, with JSON still available for data backup.
- If you ran an older setup SQL, re-run the updated `supabase-setup.sql` so the new stopper and label choices are accepted.
