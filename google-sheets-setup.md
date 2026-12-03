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
function doPost(e) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName('Leads') || ss.insertSheet('Leads');
  var d = JSON.parse(e.postData.contents);
  var a = d.answers || {};

  var headers = ['Lead ID','Name','WhatsApp','City','Status','Score','Band',
                 'Q1','Q2','Q3','Q4','Q5 (improve)','Updated'];
  if (sheet.getLastRow() === 0) sheet.appendRow(headers);

  var row = [d.leadId, d.name, d.phone, d.city, d.status, d.score, d.band,
             a.q1 || '', a.q2 || '', a.q3 || '', a.q4 || '', a.q5 || '', new Date()];

  // Update the same person's row if it already exists (match on Lead ID), else add it.
  var foundRow = 0;
  if (sheet.getLastRow() > 1) {
    var ids = sheet.getRange(2, 1, sheet.getLastRow() - 1, 1).getValues();
    for (var i = 0; i < ids.length; i++) {
      if (ids[i][0] === d.leadId) { foundRow = i + 2; break; }
    }
  }
  if (foundRow) sheet.getRange(foundRow, 1, 1, row.length).setValues([row]);
  else sheet.appendRow(row);

  return ContentService
    .createTextOutput(JSON.stringify({ ok: true }))
    .setMimeType(ContentService.MimeType.JSON);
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

That's it — every completed (and partial) check-in will then appear as a row in your
**Leads** tab, with name, WhatsApp number, city, their Mind Score and answers.

---

### Note on updating later
If you ever change the Apps Script, use **Deploy → Manage deployments → ✏️ Edit →
Version: New version → Deploy** so the same `/exec` URL keeps working.
