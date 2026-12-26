# NFC Restaurant Menu

Tap the tag on the table, order from the phone's browser, and the ticket appears on the kitchen screen. No app to install.

![The kitchen display with three table orders, beside the menu on a customer's phone](images/preview.webp)

A team prototype from March and April 2025. I led the team.

## How it works

1. **Tap:** the NFC tag holds a web link, so the phone opens the menu in its browser.
2. **Order:** the customer enters the table number, picks items, and sees the bill and the average cooking time.
3. **Cook:** the order reaches the kitchen display straight away through Firestore. Staff move it from Pending to Cooking to Ready to Serve.
4. **Follow:** the customer's page shows the same status as it changes.

| Page | Address |
| --- | --- |
| Customer menu | `/` |
| Kitchen display | `/kitchen` |

## Built with

React 19, React Router, Firebase Firestore, NFC tags

## Run it

```bash
npm install
npm start
```

Put your own Firebase project's settings in `src/firebase/firebaseConfig.js`, with a Firestore database that has an `orders` collection. Then write the site's address to an NFC tag as a URL.

[Try the ordering flow on my portfolio](https://agilesh-portfolio.pages.dev/#work)
