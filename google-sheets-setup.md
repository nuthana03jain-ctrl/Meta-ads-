# Send ReMind leads to Google Sheets (2-minute setup)

This connects the check-in page (name, WhatsApp number, city — plus score/answers)
to a Google Sheet you own. One clean row per person; it updates from "partial" to
"completed" automatically.

## Step 1 — Make the Sheet
1. Go to <https://sheets.google.com> and create a **new blank spreadsheet**.
2. Name it anything, e.g. **ReMind Leads**.

## Step 2 — Add the script
1. In that sheet: **Extensions → Apps Script**.
2. Delete whatever code is there and **paste this exactly**:

```javascript
function out(obj) {
  return ContentService.createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}

// Keep only digits and drop a leading 91 country code (so numbers store as 10 digits).
function cleanPhone(p) {
  var digits = String(p || '').replace(/\D/g, '');   // strip +, spaces, dashes
  if (digits.length === 12 && digits.indexOf('91') === 0) digits = digits.slice(2);
  return digits;
}

function doPost(e) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName('Leads') || ss.insertSheet('Leads');

  var headers = ['Lead ID','Name','WhatsApp','City','Status','Score',
                 'Joined Community','Clicked Know More',
                 'Joined Community At','Know More Clicked At'];
  if (sheet.getLastRow() === 0) sheet.appendRow(headers);
  // Make sure the click-tracking headers exist (for sheets made before this update)
  if (sheet.getRange(1, 7).getValue()  === '') sheet.getRange(1, 7).setValue('Joined Community');
  if (sheet.getRange(1, 8).getValue()  === '') sheet.getRange(1, 8).setValue('Clicked Know More');
  if (sheet.getRange(1, 9).getValue()  === '') sheet.getRange(1, 9).setValue('Joined Community At');
  if (sheet.getRange(1, 10).getValue() === '') sheet.getRange(1, 10).setValue('Know More Clicked At');

  if (!e || !e.postData || !e.postData.contents) return out({ ok:false, error:'no data' });

  var d = JSON.parse(e.postData.contents);
  if (!d.leadId) return out({ ok:false, error:'no leadId' });

  // Find this person's row (match on Lead ID).
  var foundRow = 0;
  if (sheet.getLastRow() > 1) {
    var ids = sheet.getRange(2, 1, sheet.getLastRow() - 1, 1).getValues();
    for (var i = 0; i < ids.length; i++) {
      if (ids[i][0] === d.leadId) { foundRow = i + 2; break; }
    }
  }

  // A button click (WhatsApp community / Know More) — mark "Clicked" + a timestamp.
  if (d.action) {
    var statusCol = d.action === 'joined_community' ? 7
                  : d.action === 'know_more'       ? 8 : 0;
    var timeCol   = d.action === 'joined_community' ? 9
                  : d.action === 'know_more'       ? 10 : 0;
    if (statusCol) {
      if (!foundRow) { sheet.appendRow([d.leadId,'','','','','','No click','No click','','']); foundRow = sheet.getLastRow(); }
      sheet.getRange(foundRow, statusCol).setValue('Clicked');
      sheet.getRange(foundRow, timeCol).setValue(new Date());
    }
    return out({ ok:true });
  }

  // A normal lead — write columns 1-6.
  var row = [d.leadId, d.name, cleanPhone(d.phone), d.city, d.status, d.score];
  if (foundRow) sheet.getRange(foundRow, 1, 1, row.length).setValues([row]);
  else { sheet.appendRow(row); foundRow = sheet.getLastRow(); }

  // Default the two click columns to "No click" (unless already "Clicked").
  if (sheet.getRange(foundRow, 7).getValue() !== 'Clicked') sheet.getRange(foundRow, 7).setValue('No click');
  if (sheet.getRange(foundRow, 8).getValue() !== 'Clicked') sheet.getRange(foundRow, 8).setValue('No click');

  return out({ ok:true });
}

function doGet() {
  return out({ ok:true, message:'ReMind endpoint is live' });
}
```

3. Click the **Save** icon (💾).

## Step 3 — Deploy it as a Web App
1. Top-right: **Deploy → New deployment**.
2. Click the gear ⚙️ next to "Select type" → choose **Web app**.
3. Set:
   - **Description:** ReMind leads (anything)
   - **Execute as:** *Me*
   - **Who has access:** **Anyone**   ← important
4. Click **Deploy**. Approve/allow the permissions when Google asks
   (choose your account → *Advanced* → *Go to project (unsafe)* → *Allow* — this is
   normal for your own script).
5. Copy the **Web app URL**. It looks like:
   `https://script.google.com/macros/s/AKfy...../exec`

## Step 4 — Give me that URL
Paste that `/exec` URL back to me and I'll drop it into the page. (Or, if you prefer to
do it yourself: open `index.html`, find `const SHEETS_ENDPOINT = '';` near the bottom,
and put the URL between the quotes.)

That's it — every completed check-in appears as a row in your **Leads** tab with:
**Lead ID · Name · WhatsApp · City · Status · Score · Joined Community · Clicked Know More ·
Joined Community At · Know More Clicked At**.

Columns **G/H** read **"Clicked"** or **"No click"** (easy to filter/COUNTIF), and columns
**I/J** record the exact date-and-time of each click. Both are set the moment that person
taps **Join Community** (the WhatsApp button) or **Know More**.
Note: this records the *click*. The true WhatsApp-group size is the member count shown
inside the group itself, and confirmed ReMind registrations are counted on my-stree.com.

---

### Note on updating later
If you ever change the Apps Script, use **Deploy → Manage deployments → ✏️ Edit →
Version: New version → Deploy** so the same `/exec` URL keeps working.
