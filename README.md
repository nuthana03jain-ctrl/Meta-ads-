# ReMind — Meta ad check-in page

A single, self-contained landing page for MyStree's **ReMind** program, built to be
the click-through destination for a Meta (Instagram/Facebook) reel ad.

ReMind is a **cognitive wellness program for women** (sharper memory, better focus, a
calmer mind). When someone taps the ad, they land **straight on the assessment** — no
intro/home page to slow them down:

1. **About you** — collects **name, phone number (+91), city**. The lead is saved the
   moment this step is submitted (see below), so drop-offs are still captured.
2. **Check-in** — the 5 cognitive questions, one at a time, with a progress bar.
3. **Thank-you** — a warm, *non-diagnostic* message, then a **Register for ReMind** button
   that sends them to <https://my-stree.com/remind/>.

A styled hero section (soft rose, serif headline, landscape illustration) is still in the
file and reachable via the logo, but the ad URL lands on the form.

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

Right now this is in **prototype mode**: submissions are logged to the browser console and
saved in `localStorage` under the key `remind_leads`, so nothing is lost while testing.
**They are not yet sent anywhere you can collect them.**

**Leads are captured in two stages** (so you still get a lead if someone drops off):

- As soon as **name + phone + city** are submitted → a `status: "partial"` lead is saved.
- After the **5 questions** are answered → the same lead (same `leadId`) is updated to
  `status: "completed"` with the answers.

To wire it to a real destination, edit the single `submitLead(lead)` function at the bottom
of `index.html` (it's clearly commented). It is called once per stage. Each `lead` looks like:

```json
{
  "leadId": "lead_1764790000000_ab3k9",
  "name": "Ananya Rao",
  "phone": "+919876543210",
  "city": "Bengaluru",
  "answers": { "q1": "Sometimes", "q2": "A little", "q3": "Rarely", "q4": "Usually", "q5": "Memory" },
  "status": "completed",
  "updatedAt": "2026-12-03T16:59:11.553Z",
  "source": "meta-ad-remind-checkin"
}
```

> For a partial lead, `answers` is `{}` and `status` is `"partial"`. Your endpoint can
> **upsert on `leadId`** so the partial and completed records are the same row.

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
