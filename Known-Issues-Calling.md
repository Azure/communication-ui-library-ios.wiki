Below is a list of known issues related to the Mobile UI Calling Library 1.0.0 release. These issues are actively being tracked and worked on. Please refrain from generating an issue on this repo for issues already identified.

* Screen-share is a little bit blurry
* The calling SDK crashes when remote participant leaves the call with video in simulator periodically
* User will remain in group call for a short amount of time when App crashes/force quit
* The camera will be disabled and show white when using split-screen on the iPad
* Calling SDK memory usage leads to "Insufficient Memory" error 
* Reusing same token to re-join the previous call after force quit without internet would result in video rendering issue from remote participant's client side
* Switching camera some times results in flashing
* User running iOS 16 might notice the calling view not responding to orientation changes
* User running iOS 16 might experience an issue where the view being rotated to incorrect direction in landscape mode when opening the drawer
* When Siri is triggered, the call might not be put on hold on newer devices
