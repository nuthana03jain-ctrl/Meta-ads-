# ReMind — Meta ad check-in page

A single, self-contained landing page for MyStree's **ReMind** program, built to be
the click-through destination for a Meta (Instagram/Facebook) reel ad.

When someone taps the ad, they land here and go through a gentle flow:

1. **Hero** — matches the ReMind landing-page design (soft rose, serif headline, burgundy CTAs).
2. **About you** — collects **name, phone number (+91), city**.
3. **Check-in** — the 5 cognitive questions, one at a time, with a progress bar.
4. **Thank-you** — a warm, *non-diagnostic* message, then a **Register for ReMind** button
   that sends them to <https://my-stree.com/remind/>.

The check-in deliberately shows **no score or diagnosis** — in line with ReMind's safety rules
(puzzle/quiz performance is never a diagnosis, and there are no rankings or scores).

## Files

- `index.html` — the whole thing (HTML + CSS + JS, Google Fonts). No build step, no dependencies.

## Run / preview locally

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy

It's a static page — host it anywhere and point your Meta ad's destination URL at it:

- **Netlify / Vercel** — drag-and-drop the folder, or connect this repo.
- **GitHub Pages** — enable Pages on the repo.
- Any static host / S3 bucket.

## Where the leads go (important)

Right now this is in **prototype mode**: each completed submission is logged to the browser
console and saved in `localStorage` under the key `remind_leads`, so nothing is lost while testing.
**It is not yet sent anywhere you can collect it.**

To wire it to a real destination, edit the single `submitLead(lead)` function at the bottom
of `index.html` (it's clearly commented). Each `lead` looks like:

```json
{
  "name": "Ananya Rao",
  "phone": "+919876543210",
  "city": "Bengaluru",
  "answers": { "q1": "Sometimes", "q2": "A little", "q3": "Rarely", "q4": "Usually", "q5": "Memory" },
  "submittedAt": "2026-12-03T16:59:11.553Z",
  "source": "meta-ad-remind-checkin"
}
```

### Example: send to a Google Sheet (Apps Script)

1. Create a Google Sheet, then **Extensions → Apps Script** and paste a `doPost(e)` that appends
   `JSON.parse(e.postData.contents)` as a row.
2. **Deploy → New deployment → Web app**, access "Anyone", and copy the `/exec` URL.
3. Replace the body of `submitLead` with:

   ```js
   function submitLead(lead){
     return fetch('https://script.google.com/.../exec', {
       method: 'POST',
       body: JSON.stringify(lead)
     });
   }
   ```

The same pattern works for Formspree or any webhook — just change the URL.

## Customising

- **Questions** live in the `QUESTIONS` array near the top of the `<script>`.
- **Register link** is the `#register-btn` href and the nav links (`https://my-stree.com/remind/`).
- **Colours / fonts** are CSS variables at the top of the `<style>` block.
