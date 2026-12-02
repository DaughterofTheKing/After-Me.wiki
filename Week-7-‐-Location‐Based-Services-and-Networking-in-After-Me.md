This guide uses MIT App Inventor’s *Where’s My Car?* sample to explore an optional **Save a meeting point** feature for the Emergency Instructions section of After Me. A family could use this feature to agree on a place to meet and record a detail such as “Wait by the east entrance.”

## 1. Capture and save a location

Open the [Where’s My Car? tutorial](https://appinventor.mit.edu/explore/ai2/wheres-my-car) and import the sample `.aia` project into MIT App Inventor. Connect an Android device using MIT AI2 Companion and allow location access when prompted. Wait for coordinates to appear, then tap the button to remember the current location. For this exercise, treat the parking spot as a meeting point.

## 2. Check that the location persists

Close and reopen the sample without clearing its app data. Check whether the remembered coordinates are still displayed. The sample uses `TinyDB` to store the location on the device. In After Me, I would use Room to save the meeting point and its accompanying note so the user could read both offline.

## 3. Request directions

Tap the sample’s directions button. The sample uses `ActivityStarter` to pass the current and saved locations to Google Maps. The saved point is already on the device. The map app handles the directions and may need a connection to retrieve a route. In After Me, the address and entrance note would remain available even if the route could not load.

## 4. Plan and test the After Me feature

I would request location permission when the user taps **Use my location** and offer manual address entry. Before saving, the user could review the pin and adjust it if it points to the wrong entrance. If remote sharing is added, the user would preview the meeting point and choose which trusted contact receives it. The share would include the selected point and note.

| Test | Expected result |
| --- | --- |
| Deny location permission | The user can enter an address and note manually. |
| Save a point, go offline, and reopen After Me | The saved meeting point and note are available on the same device. |
| Review a pin that points to the wrong entrance | The user can correct it before saving. |
| Attempt a future share while offline | The app shows that the share has yet to be sent. |

## References

Android Developers. (2024, July 1). *Build location-aware apps*. https://developer.android.com/develop/sensors-and-location/location

MIT App Inventor. (n.d.). *Where’s my car?* https://appinventor.mit.edu/explore/ai2/wheres-my-car