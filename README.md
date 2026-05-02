The app runs silently in the background on the user's phone
The accelerometer continuously monitors motion patterns
If a fall is detected (sudden impact + freefall pattern):
  An alarm sounds on the user's device
  The user's location is sent to Firebase
  All nearby users within 500 meters receive a push notification

The app remains active until manually uninstalled, also having the option to deactivate the fall detection in the app
