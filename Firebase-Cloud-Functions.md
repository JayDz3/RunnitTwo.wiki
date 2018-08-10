```
let functions = require('firebase-functions');
let admin = require('firebase-admin');
admin.initializeApp();
const settings = {timestampsInSnapshots: true};
admin.firestore().settings(settings);

exports.sendNotification = functions.firestore
   .document(`Orgs/{orgId}/Channels/{channelId}/ActiveUsers/{userId}`)
   .onCreate((snap, context) => {
     const id = context.params.userId;
     const payLoad = {
      data: {
       title: 'Runners please',
       body: context.params.channelId
      }
     };
     return admin.firestore().collection('Users').doc(id).get()
     .then(userValue => admin.messaging().sendToDevice(userValue.data()._instanceId, payLoad))
     .catch(err => console.log('error', err.message));
   });
```