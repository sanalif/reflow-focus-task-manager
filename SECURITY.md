# Security notes

This is an educational prototype. Do not use real personal data or production credentials while evaluating it.

Firebase client API keys identify a project and are not automatically server secrets. The project owner must review API/application restrictions, Firestore Security Rules, and App Check in the Firebase console. This documentation does not certify those settings. See https://firebase.google.com/docs/projects/api-keys.

Tasks currently reside in process-wide memory and are not isolated by user ID. Do not use this prototype for sensitive tasks or shared-account scenarios until data isolation and logout cleanup are implemented and tested.

Never publish tokens, passwords, service-account keys, or personal contacts in issues or documentation. No production compromise or credential rotation is claimed by these notes.
