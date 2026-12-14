# 🏠 House Wishlist

A list of everything you need for a new home, room by room, with budget, photos and links.
See a product online, click the icon in your browser, and it lands in the list with its name, price and room already filled in (Gemini works them out).

Built with Google Sheets, a small Apps Script web app and a Chrome extension.

- **Free:** Google Sheets, Apps Script and Gemini's free tier are all you need.
- **Private:** everyone has their own copy on their own Google Drive. The Gemini key stays in the script's settings, not in the sheet.
- **For two:** share the sheet with your partner as Editor and you both use the same list.

## Get started

| | |
|---|---|
| 1. Create your list | [Make a copy of the sheet ↗](https://docs.google.com/spreadsheets/d/1nNgXQRwBtEuTrC0G84SEBZ5U2WfVK6_cUf2_ficSf08/copy) (the app is copied along with it) |
| 2. Free Gemini key | [Google AI Studio ↗](https://aistudio.google.com/apikey) |
| 3. Chrome extension | [Download the zip ↗](https://github.com/nickchinaski/house-wishlist/archive/refs/heads/main.zip) (same as *Code → Download ZIP* above) |
| Full guide | [Open the guide ↗](https://nickchinaski.github.io/house-wishlist/) |

You need a Google account and Chrome on a computer. It takes about 15 minutes, once.
Do the setup on a **computer**: on a phone Google can't copy the sheet and shows "Sorry, unable to open the file at this time".

### Setup, step by step

1. **Copy the list.** Open the link above and click **Make a copy**. The copy is called "Copy of House Wishlist" and you will always find it in your Google Drive.
   - *"Sorry, unable to open the file at this time"?* It happens on a phone, or when Chrome is signed in to several Google accounts. Use a computer and, if needed, open the template [from this link](https://docs.google.com/spreadsheets/d/1nNgXQRwBtEuTrC0G84SEBZ5U2WfVK6_cUf2_ficSf08/edit?usp=sharing) and choose **File → Make a copy**. With several accounts: open the link in an incognito window and sign in with your personal account only.
2. **Set up the list.** In your copy press **F5** (reload). The **🏠 House Wishlist** menu appears at the top.
   - Click **🏠 House Wishlist → 1. Set up the list**.
   - Google asks for permission: **Continue** → choose your account → **Advanced** → **Go to House Wishlist (unsafe)** → **Allow**. "Unsafe" only means Google has not reviewed the script: it runs in your account and only touches your sheet.
   - Run **1. Set up the list** again: the **Items**, **Settings** and **Summary** tabs appear, with 90 things already filled in.
3. **Get the free Gemini key.** Open [Google AI Studio](https://aistudio.google.com/apikey) → **Create API key** → copy it.
   - In the sheet: **🏠 House Wishlist → 2. Set Gemini API key** → paste → OK.
   - Check it with **🏠 House Wishlist → Test Gemini**: it must say **Gemini works**.
4. **Publish the app.** In the sheet: *Extensions → Apps Script*, then top right *Deploy → New deployment → ⚙ (next to "Select type") → Web app*.
   - *Execute as:* User accessing the web app · *Who has access:* Anyone with Google account.
   - Click **Deploy** and copy the **Web app URL**, the one ending in **`/exec`**. That is the link to your list: bookmark it, on your phone too.
   - If the app stays on "Loading" at first, wait a minute and reload: Google takes a moment to publish it.
5. **Install the Chrome extension.** Download the zip and extract it (right-click → **Extract All**).
   - Windows: double-click **`INSTALL House Wishlist.bat`** and follow the 3 steps that appear (turn on "Developer mode", drag the folder into Chrome, pin the 🏠 icon).
   - Mac, or if the double-click does nothing: open `chrome://extensions`, turn on *Developer mode* and drag the `casa-extension` folder into the page.
   - The first time you click the 🏠 icon it asks for the link to your list: paste the URL ending in `/exec`.
6. **If two of you use it.** In the sheet: **Share** → the other person's email → **Editor**. Send them the `/exec` link and the extension zip. They don't need a Gemini key of their own: yours is used.

The same guide as a web page, with buttons to copy the links: [nickchinaski.github.io/house-wishlist](https://nickchinaski.github.io/house-wishlist/) (source in [`docs/index.html`](docs/index.html)).

### For the lazy: let an AI do it
If you use an assistant that can control the browser (for example Claude with the Chrome extension), paste it the text in
[`Prompt for AI assistant.txt`](Prompt%20for%20AI%20assistant.txt). It does steps 1–4 and stops whenever your own clicks are needed
(Google permissions and the API key stay with you).

## Quick answers

- **Does it cost anything?** No. Google Sheets, Apps Script and Gemini's free tier are enough. No subscription.
- **Who can see my list?** Only you and the people you add to the sheet as Editor. Every copy is separate: your list lives on your Google Drive.
- **Which currency are prices in?** Euros by default. From the ⚙ gear at the top of the app you can pick another one ($, £, ₩, ¥ and more); conversion uses the day's Google Finance rates. The starting estimates are rough: replace them with real prices.
- **A shop can't be read (empty price).** Some shops block automatic reading. Use the extension's 🏠 icon while you are on the product page: it reads the page from your own browser, so it works there too.
- **Photos don't show in the Google Sheet.** A yellow "Allow access" bar appears at the top of the sheet: click it once. The app shows the photos either way.
- **"Gemini's free limit is reached".** You sent many requests in a row: wait a minute and try again.

## What's in here

| Folder / file | What it does |
|---|---|
| `apps-script/Code.gs` | The "server": reads and writes the sheet, asks Gemini for name/price/room, receives products from the extension. |
| `apps-script/Index.html` | The web app: list by room, priority, status, photos, budget, currencies (Google Finance rates). |
| `casa-extension/` | Chrome extension (Manifest V3): reads the product page from your browser and saves it to your list. |
| `INSTALL House Wishlist.bat` + `Install House Wishlist.html` | Guided install of the extension on Windows. |
| `docs/index.html` | The step-by-step guide as a web page. |

### Notes
- Prices are stored in Korean won (₩) and shown in the currency chosen from the ⚙ gear in the app (euros by default).
- Some shops block automatic reading: in that case use the extension, which reads the page from your browser.
- Apps Script strips everything after `//` in the JavaScript of HTML pages: if you edit `Index.html`, don't use `//` inside a regex or a template string.
- After changing the code: *Deploy → Manage deployments → ✏️ → New version*. The URL stays the same.

## License
MIT, see [LICENSE](LICENSE).
