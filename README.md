# Other Half

The couples party card game, live at **otherhalf.party**.

- `index.html` is the whole game (one page). It talks to the `cardgame` section of the Let's Together Supabase project through `cg_*` functions.
- Hosted on Cloudflare Pages; every push to `main` deploys.
- Daily question drops run from the `cardgame-drop` edge function in Supabase.
