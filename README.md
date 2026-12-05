# Siddharth Arya Welfare Foundation — Website starter

Built with **Next.js + React + TypeScript**. The site is responsive and uses the supplied foundation emblem, the green/gold/white brand palette, and the Instagram profile supplied in the conversation.

## Run locally

1. Install Node.js 20 or newer.
2. Extract this folder and open a terminal in it.
3. Run:

   ```bash
   npm install
   npm run dev
   ```

4. Open http://localhost:3000

To create a production build:

```bash
npm run build
npm start
```

## Before publishing — important

- Replace the illustrative stock photos in `app/page.tsx` with the Foundation's own approved activity photos.
- Add the official phone number, email, postal address and working WhatsApp number in the footer.
- Add verified impact numbers only after the Foundation confirms them. The current design deliberately avoids invented statistics.
- Connect a real donation provider / bank details only after the Foundation supplies verified payment information. The current Donate link is an enquiry section, not a payment gateway.
- The uploaded emblem contains the earlier spelling “SUDHARTIYA” in its circular artwork. The website text uses the confirmed name “SIDDHARTH ARYA WELFARE FOUNDATION”; replace `public/ngo-logo.png` with the corrected final logo artwork before launch.
- Update `metadataBase` in `app/layout.tsx` to the final domain after purchasing it.

## Main files

- `app/page.tsx` — page sections and content
- `app/globals.css` — responsive styling and theme
- `public/ngo-logo.png` — supplied logo with black background made transparent
