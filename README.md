# YourToolBuddy — Free Online Tools

A static, responsive tools website starter. No build step or paid API is required.

## Included working tools
- Percentage calculator
- EMI calculator
- GST calculator
- Discount calculator
- BMI calculator (general information only)
- Age calculator
- Date difference calculator
- Tip calculator
- Word counter
- Character counter
- Case converter
- Remove duplicate lines
- Text reverser
- Lorem ipsum generator
- JSON formatter / minifier
- Password generator (Web Crypto API)
- URL encoder / decoder
- Image compressor
- Image resizer
- JPG / PNG converter

Image tools process files in the browser and do not upload them to a YourToolBuddy server.

## Run locally
Open `index.html` in a modern browser. For a local server, use VS Code Live Server or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Deploy free with Cloudflare Pages
1. Create a GitHub account and a new public repository named `yourtoolbuddy`.
2. Upload all files in this folder to the repository root.
3. Create a Cloudflare account and open Workers & Pages → Create → Pages → Connect to Git.
4. Select the `yourtoolbuddy` repository.
5. Framework preset: **None**. Build command: leave blank. Build output directory: `/` (or `.` if prompted).
6. Deploy. Cloudflare will provide a `*.pages.dev` address.
7. Replace `YOUR-DOMAIN.example` in `robots.txt` and `sitemap.xml` with your actual public site URL. Add your final canonical domain in `index.html` metadata when you buy one.

## Before public launch
- Confirm the brand name and check domain / trademark availability.
- Replace the placeholder contact details in `contact.html` and `privacy.html`.
- Review the privacy policy for your real analytics, advertising, hosting and contact-form setup; get appropriate legal review.
- Test every tool on mobile and desktop.
- Add a custom domain when budget permits.
- Add Google Search Console and analytics only after reviewing their privacy/consent implications.
- Do not add AdSense until the site has substantial original value, clear navigation, working tools and all required policy pages. Approval is not guaranteed.

## Notes
This is a functional starter project, not a guarantee of search rankings, AdSense approval, traffic or revenue. It intentionally does not include PDF merge/split, AI API calls, analytics or advertising scripts.
