# Delivery Proof app page (Firebase Hosting)

The `firebase` folder holds the small page staff open on their phones. It loads the app from Google Apps Script, so app updates only need a New version deploy in Apps Script.

Upload once from the `firebase` folder:

    npx firebase-tools deploy --only hosting --project <firebase project id>
