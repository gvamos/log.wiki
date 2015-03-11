Adventures in Ignorance

2/23/15
Scala test framework setup:

Scalafun with Mockito

---------------------------------
3/11/15
Require.js
"https://www.youtube.com/watch?v=vWGuaZOTR4U"
---------------------------------
Basics
* define([dependencies?],factory);
* use rjs  optimization to put identifiers into defines.
* what does require(...) do? (cause a load?? may not be needed.)

Configuration:
* baseUrl tells RequireJS where to find your modules





----------------------------
2/18/15
Http security

* Login posts userid and password (uname=foo, pw=bar)
** Request URL:http://localhost:10180/member/foundation/memberlogin.do
** Return header contains "AuthenticationToken:80601531-fde0-4a93-b169-e6e4f75e849f"
* following requests;
** Set-Cookie:AuthenticationToken=80601531-fde0-4a93-b169-e6e4f75e849f; path=/; expires=Thu, 19-Feb-2015 00:21:31 GMT

Configuration:
* Add to resin.busexp.template: <system-property security.api.url="@@@security.api.url@@@" />
* Add to globals.101.json:

    "apisecurity":{
    	"api":{
    		"url":"http://mn101.wl.cj.com:10120/api/security",
    	}    	
  	},
--------------------------------------------------------
11/03/14
How to git revert a pushed change (As best as I can tell)
* Get "master" to current "origin"
* git log
* Revert bad commit ("git revert 4f2d...ba")
* commit -am ...
* git status 
* git log
* git push

10/13/14
Arduino eclipse environment discoveries:
* Make sure JAVA_HOME and PATH go to JDK7
* Window preferences:  Make Eclipse point to hardware and library files in Arduino project
* Turn on toolbar using Windows->toolbar

This is still inadequate.  When I try to run the app, I get the message "Connecting to programmer: .avrdude: butterfly_recv(): programmer is not responding"

7/03/14

How to recover from a git derail.
* git status 
* git tag -a v1.2 -m 'version 1.2' 9fceb02
* git reflog // Get a list of short hashes to your actions
* reset --hard 5ddcfd4 // Go back to past state
* git status // Below I am not clear, but this is Josh's event sequence.
* git branch
* git checkout master
* git reflog
* git status
* git log
* git stash list
* git pull --rebase

6/27/14

Finding why some data is missing from a page.
* Opened intranet for advertiser cjusa, clicked on "manage apps"
* Activated chrome inspector with right click, Set breakpoint, reloaded page with right click.
* Message traffic showed REST calls.  Pasted lister call (below) into browser:
* "https://mn101.wl.cj.com:10543/intranet/advertiser/1113122/apps.json?date=1403894821645"
* Noted JSON data missing "surferMatchingStrategy"
* _Learned: apps.json returns list without our stuff!_
* So where is apps.json controller/data generator?

This gets difficult.  Here are more facts:
* "https://mn101.wl.cj.com:10543/intranet/getadvertiserdetail.do?cid=1113122" (App main page)
* "https://mn101.wl.cj.com:10543/intranet/advertiser/1113122/apps.json?date=1403894821645" ???

I tried to search:
* Josh thinks it is a submodule of intranet that intranet_web depends on.  
* Suggested search for the regular expression RequestMapping.*advertiser.*apps.  No luck.  Something is wrong with the search string.
* Keiran pointed me to  cj/account/apps/AppTrackingConfigurationController.java:91 
* The line is here!
*    @RequestMapping(value = "/advertiser/{cid}/apps", method = RequestMethod.GET, headers = {"Accept=application/json"})
* Josh had me restart the tracking internal api server, now it works.

Lessons:
* IntelliJ regexp search requires pushing regexp button!
* To deploy "tracking internal api server", Taxi is not enough.
** Log into Jenkins with Windows credentials
** Go to list "all"
** Search for tracking-internal-api-server
** Build it with "parameters" of 101 

6/27/14
Git games:
* How to check if someone else broke you in rebase: (git stash, mci-notests, mci, -> git stash pop)

6/17/14
Clean restart on IntelliJ:
* Open unrelated project.
* File->Invalidate caches
* In project repository, do an mvn clean (but without install)
* In IntelliJ, open project as new from POM.

This should do a pretty good cleaning.

6/13/14

Continued: Kies upgrade a Samsung Galaxy S Froyo 2.2 -> Gingerbread 2.3 phone (Circa 2010?)


6/12/14

Kies upgrade a Samsung Galaxy S Froyo 2.2 -> Gingerbread 2.3 phone (Circa 2010?)
   - Actual model: [Samsung i897 Captivate]
   - According to http://www.gsmarena.com/samsung_i897_captivate-3408.php, can upgrade to v2.3
   - Battery compartment:  GI897 >AL<#1(V2) KnA08AW

S: Use Samsung Kies at http://en.wikipedia.org/wiki/Samsung_Kies
G: So what is that?
S: An upgrade tool.  Probably uses Windows.  Try it on the telecon machine.

So I looked at the Samsung site.  They wanted 100MB of USB storage. WTF?  No USB master on this phone.  Otherwise, the procedure seems to be sort of like this:

0. Uninstall all Samsung software or drivers.
1. Install Kies Mini on computer.  (Followed by auto-upgrade)
2. Restart computer.
2. Attach phone to computer
2. Wait for "installing device driver software" and "device ready to use".
2. Unplug device from computer.
2. Open Kies Mini.
2. Connect device to computer using USB cable.
2. Click on phone upgrade.
3. Agree to everything.
3. Press "upgrade"
3. Wait for phone to reboot to Android idle screen before detaching phone.

That should do it, but it did not. I tried with Kies Mini, Kies Light, and Kies, on real (64 bit) windows, VMWare images of 32 bit windows, but nothing worked, nor did it fail on two machines exactly the same way.  The internet contains a lot of discussions on how to make it work, many solutions are proposed, and none seem to work reliably.

========================================================================================
6/12/14

So how do we get the Google Play Store to enforce CJ SDK app requirements?


S. Can we make sure Play Store and Google Play Services (GPS) work on a target mobile platform?
G: I tried this:
  1.  Apps cannot be downloaded without a Play Store.
  2.  Play store cannot function without GPS.
  3.  If GPS is not adequate for AAID, our app forces an upgrade.

S: Can we get the Play Store to enforce the correct level of GPS?
G: Need to try the following, and perhaps not even desirable.

  1. "uses-library" for com.google.android.gms.ads.identifier.AdvertisingIdClient required="true"


G: Other candidates:
  1. Meta Data for "com.google.android.gms.version" is descriptive, not prescriptive.
  2. http://developer.android.com/google/play-services/setup.html recommends checking in onResume().
  3. <uses-feature/> (Does not seem to have a handle).
  4. <uses-configuration/> (Does not seem to have a handle)
  5. <uses-library/> does not support "version", but may be worth trying.  
         com.google.android.gms.ads.identifier.AdvertisingIdClient
  6. <uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES" />

I added "uses-library" for advertisingIdClient to the manifest.  Everything worked, except that the Google Play Store did not check the requirement.  I think it does check for hardware, but even with an obsolete "Google Play Services" on my tablet, the Play store allowed the download without indicating any potential problem.