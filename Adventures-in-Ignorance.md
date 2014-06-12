Adventures in Ignorance

6/12/14

So how do we get the Google Play Store to enforce CJ SDK app requirements?

S. Can we make sure Play Store and Google Play Services (GPS) work on a target mobile platform?
G: I tried this:
  1.  Apps cannot be downloaded without a Play Store.
  2.  Play store cannot function without GPS.
  3.  If GPS is not adequate for AAID, our app forces an upgrade.

S: Can we get the Play Store to enforce the correct level of GPS?
G: Need to try the following, and perhaps not even desirable.
  1. <uses-library/> for com.google.android.gms.ads.identifier.AdvertisingIdClient required="true"

G: Other candidates:
  1. Meta Data for "com.google.android.gms.version" is descriptive, not prescriptive.
  2. http://developer.android.com/google/play-services/setup.html recommends checking in onResume().
  3. <uses-feature/> (Does not seem to have a handle).
  4. <uses-configuration/> (Does not seem to have a handle)
  5. <uses-library/> does not support "version", but may be worth trying.  
         com.google.android.gms.ads.identifier.AdvertisingIdClient
  6. <uses-permission android:name="com.google.android.providers.gsf.permission.READ_GSERVICES" />

