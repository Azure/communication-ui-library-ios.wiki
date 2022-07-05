## IPA Size Breakdown

While App Store Connect provides the most accurate measurements of your app’s size, Xcode’s built-in reporting tools can create an app size report for you. It provides close estimates of your app’s download and installation sizes. 

### Create an App Size Report
1. Archive your app in Xcode.
1. Export your archived app as an Ad Hoc, Development, or Enterprise build.
1. In the sheet for setting the development distribution options, choose “All compatible device variants” for app thinning, and enable Rebuild from Bitcode.
1. Sign your app and export it to your Mac.

**This process creates a folder with your app’s artifacts**

* A universal IPA file for older devices. This single IPA file contains assets and binaries for all variants of your app.
* Thinned IPA files for each variant of your app. These files contain assets and binaries for only one variant.

The output folder for your exported app also contains the app size report, `App Thinning Size Report.txt`. This report lists the compressed and uncompressed sizes for each of your app’s IPA files. The uncompressed size is equivalent to the size of the installed app on the device, and the compressed size is the download size of your app.

**App and dependency size analysis**

| Dependencies  | On Device Size  | Compressed Download Size |
| --------- | ------------------- | --------- |
| Sample App |  4.5 Mb  | 1.5 Mb  |
| Sample App + Calling SDK | 46.3 Mb | 15.6 Mb | 
| Sample App + Fluent UI | 7.8 Mb | 2.3 Mb | 
| Sample App + Calling SDK + Fluent UI + Mobile UI Calling| 52.8 Mb | 17.0 MB |

Based on the above size breakdown, we can see that the main contributor to the overall app size is the Calling SDK.

## How to Reduce Application Size






















