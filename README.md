# Team Plutonex landing page

The prospecting landing page for Team Plutonex. It lives at **/join** (for example `theplutonexteam.com/join`).

## Files

- `join/index.html`: the landing page
- `join/video/plutonex-intro.mp4`: the intro video, with `poster.jpg` as its cover image
- `join/results/`: put the results video here when it's ready
- `netlify.toml`: Netlify settings (sends the homepage to `/join/` until the main website exists)

## Deploy on Netlify

1. In Netlify: **Add new site → Import an existing project → GitHub**, then pick this repo.
2. Leave the build command **empty** and set the publish directory to **`.`** (netlify.toml already sets this).
3. Click **Deploy**. The page will be live at `your-site.netlify.app/join`.
4. To use your own domain: **Domain management → Add a domain** and follow Netlify's steps (on Namecheap, add the DNS records Netlify shows you).

## Settings inside join/index.html

Near the bottom of the file:

- `WA_LINK`: the WhatsApp link every button opens
- `WA_NUMBER`: optional; if set, each button opens WhatsApp with its own pre-typed message
- `GA_ID`: optional Google Analytics Measurement ID (looks like `G-ABC123XYZ`) to track visits and button clicks
