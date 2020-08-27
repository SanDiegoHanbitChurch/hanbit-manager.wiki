How to set up development environment

1. Clone the repo - `git clone git@github.com:SanDiegoHanbitChurch/hanbit-manager.git`
2. Install dependencies - `cd hanbit-manager; npm install`
3. Get a copy of `.env.dev` from @sangyum and place it under the project folder
4. Request sdhanbit.org account from @sangyum and add the user as an administrator on the Dev site
5. Request the account to be added to firebase apps: https://console.firebase.google.com/u/0/project/hanbit-manager-dev/settings/iam
5. Login to firebase with newly-created account - `firebase login`

Start Dev Instance

* `npm run start`