# St. Augustine · March 26–28, 2027

Trip website for the six of us: the itinerary, plus voting on activities. Votes sync live across phones through Firebase Firestore.

## Setup
1. Create a Firebase project and turn on **Firestore Database**.
2. Set the Firestore rules to allow reads and writes:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /{document=**} {
         allow read, write: if true;
       }
     }
   }
   ```
3. Project settings → Your apps → Web app → copy `firebaseConfig` into the **STEP 1** block of `index.html`.
4. Settings → Pages → Deploy from branch `main` / root.

Until the config is added, the site runs in demo mode, and votes are saved only on the phone they were made on.
