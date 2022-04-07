Below is a list of known issues related to the Mobile UI Library AzureCommunicationUI_1.0.0-beta.2 release. These issues are actively being tracked and worked on. Please refrain from generating an issue on this repo for issues already identified.

* Call screen UI flashes to video off briefly when joining a call with video on
* SDK crashes if invalid Teams meeting link is entered
* Local video stream could be 180 degrees rotated after UIDevice Orientation value has been changed to Portrait mode
* UI/UX could be blocked if there is no/slow network when joining/in a call
* SDK crashes if input DisplayName is extremely long
* Simulator randomly crash when there a new participant is joining with video on
* SDK randomly crashes when user is being removed from the Teams' meeting
* DisplayName shows as [External] when the user re-joins a teams meeting
* SDK randomly crashes when the participants with video stream are leaving in a call
* Incorrect local muting status when user is muted in a Teams meeting
* Screen-share is a little bit blurry
* Screen-share may be slow to appear when a new participant joins call while screen-share is on
* Call is failing to connect randomly
* The screen-sharing view wouldn't be displayed in some scenarios after switching into landscape mode
