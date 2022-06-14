Below is a list of known issues related to the Mobile UI Calling Library 1.0.0-beta.1 release. These issues are actively being tracked and worked on. Please refrain from generating an issue on this repo for issues already identified.

* Call loses microphone input after an interruption during the call
* The remote participant's video views are stuck in a call, when there is new participant joining with video on
* The video stream can't always be shown in a SwiftUI View
* The user's audio session selection would be overridden to default audio configuration 
* Join call occasionally takes a long time and would eventually fail.
* Call loses connection when a participant with a very long display name joined
* SDK crashes if invalid Teams meeting link is entered
* Call screen UI flashes to video off briefly when joining a call with video on
* The screen-sharing view wouldn't be displayed in some scenarios after switching into landscape mode
* Screen-share is a little bit blurry
* Screen-share may be slow to appear when a new participant joins call while screen-share is on
* UI/UX could be blocked if there is no/slow network when joining/in a call
* SDK crashes if input DisplayName is extremely long
* Simulator randomly crash when there a new participant is joining with video on
* SDK randomly crashes when the participants with video stream are leaving in a call
* Incorrect local muting status when user is muted in a Teams meeting
* Call is failing to connect randomly
* Call would block the thread if the network is poor, when joining the call
* User will remain in group call when App crash/force quit if in on-hold state
* The camera will be disabled and show white when using split-screen on the iPad.