Activity log


Hawaii contacts
* 8/19/14: Lifeguard: Tyson Piercesfift t.pierceswift@gmail.com
* 8/17/14: Park ranger: Kaio: ckraven1075@gmail.com
* 8/17/14: English tourists from Manchester: Adam burke and Kate Scott: kjscott22@me.com, 07921 140731 


Todo:
* Add core logging:
** log name field added to config
** log manager is singleton class
** disable action unless log name is known
** Each text display should echo to log
** Each connection and configuration action should echo to log
** Each log write should flush 
** Each log write preceded by a marker string


Log

* 08/31/14: 2 hours: UI cleanup, Windows test.
* 08/30/14: 4 hours: Edit, save, and play scripts.
* 08/26/14: 2 hours: Code "View" and "Run" saved files selected by file roller
* 08/25/14: 3 hours: Create I/O logic for managing script files
* 08/24/14: 3 hours: Demonstrate "Internal Storage" is actually "External Storage"
* 08/11/14: 3 hours: Demo at Syntilla.  Requests:  Scripts in file system ("external storage"), Grid script display.
* 08/10/14: 4 hours: Added script viewer (partial editor functionality) and tested demo on Windows
* 08/09/14: 6 hours: Fixed script player, added manual script load in place of automatic downloader.
* 08/01/14: 4 hours (no charge) try to restore script play.  No luck.
* 08/01/14: 6 hours: Moved config functionality to main page.  
* 07/26/14: 4 hours: Flow layout UI objects work.  
* 07/20/14: 6 hours: User interface refactor: Add flow layout.  Coded, but crashes. 
* 07/19/14: 4 hours: User interface state management: Make it easier to resume a session
* 07/13/14: 4 hours: Partial demo.  See below.
------------------------------------------------------
* 07/12/14: 6 hours: Analyzing why web fetch failed at demo.  Rebuilding with new tool chain.
* 07/09/14: 2 hours: Partial demo.  See below.

Presentation  with M. Fister, 7/9/14:
- Android build from windows failed web connectivity.  Seems like a tool chain issue.
- Other comm capabilities demonstrated.

Todo:
* Retest comm on linux to reestablish baseline.
* Guarantee data model directory tree.
* Test Server synch should synch to internal files.
* Repackage command switches into flow layout.
* Add script file spinner and test script runner as second line in below command switches.
* Demonstrate separate tserv s

CJ Events:
* 07/09/14: Morning engineering discussion.  Tasked with scheduling robokata.  When asking for snap poll of most convenient time, Stu suggests releasing Android voting app for the vote.  This would add a critical path dependency.  I just replied the "votes are in" and we chose Tuesday and Thursday, 8:45AM.  

Log:

* 07/07/14: 3 hours: Rebuild on Windows and prepare demo
* 07/06/14: 8 hours: tserv serves scripts by URL.  ETP selects scripts for upload.
* 07/05/14: 4 hours: Refactored tserv separating constants from config. Added config and logs to billboard
* 07/04/14: 4 hours: Added billboard to tserv
* 06/29/14: 4 hours: Spinner link to web site works, needs further integration.  Url's need to be complete.
* 06/28/14: 8 hours: Get spinner UI updated by web page call to test support site
* 06/22/14: 8 hours: Persistent settings extracted to config page
* 06/21/14: 4 hours: Start extracting configuration page for persistent settings
* 06/16/14: 1 hour.  Requirement discussion (phone) and capture with M. Fister. (Details below.)       
* 06/15/14: 3 hours: web server (tserv) now works from command line
* 06/14/14: 7 hours: replicate Arduino IDE state on Windows (Device driver issues)
* 06/09/14: 2 hours: Data format discussions at Syntilla:  Agreed that CSV will be adequate for
            near term requirements, as long as CSV is broken into sections. 
* 06/08/14: 2 hours: Teensy development works on Windows
* 06/08/14: 6 hours, no charge: Trying to remove malware from windows.  
            (Where Microsoft Anti Malware, AVG, and Lavasoft failed, Malwarebytes worked. Thanks to MF)
* 06/05/14: 4 hours: Install Java, Android ADT, Arduino, nodeJS

Requirement discussion with M. Fister, 6/16/14:
- Add ability to load and play commands from spreadsheet
- Derived: Modify format:  Default separator to comma
- Derived: Save csv command files in Android directory
- Derived: Capture command files from web sites (Maybe with version info)


Other cleanup:
- Change direct command format to key and value fields.  All else done by button.
- Add history scrolling

Prospective features:
- Save previous BT target ID
- Electronic data sheet (EDS)(command and argument formats and constraints)
- Command roller (using EDS)
- Session record management (Session record history file)

Other TODO:  Election and Voter rollers for Votron, with added "ballot" activity 








+++++++++++++++++++++++++++++++++++++++++++++++
6/01/14: Requirements:

Here are the requirements for the small Android tool/project that I mentioned Friday:

Android App for Bluetooth development on the ARM side

Android side:
* Text display and edit box for moving data (text, characters) to and from Android to my Bluetooth Dev board.
* The Android app shall have the following:

§  Connection controls:

* Connection
* Pairing
* If there is any data or status associated with these connections, it would be good to have a status display window.

§  Text Receive Box – display freeform characters sent from my Dev board to the Android.  This should happen a character at a time, which is as I send a character, you should capture it and throw it on the display.

§  Text Send Box – can be a simple edit box where characters can either be sent immediately (as they are being input from the screen keyboard) OR send after a CarriageReturn, whichever is easier.  I don’t care about formatting and cursor can wrap back to the beginning of the line and overwrite whatever is still there.


+++++++++++++++++++++++++++++++++++++++++++++++++++++++++


https://github.com/gvamos/log/wiki/References

* 6/01/14: 6 hours: Demo test script http server app(tserv) operational.  (Scripts )
*          Got ETP specs from Mike Fister 
* 5/31/04: 6 hours: Do Node.js hello world projects for test script server. Node adequate to task.
* 5/24/14: 2 hours: Look for minimal test script server configuration.  
* 5/23/14: 4 hours: Demonstrate BT connectivity and (incomplete) Teensy setup at Syntilla.  
* 5/21/14: 2 hours: Get BT prototype hardware for Mike Fister from All Electronics

* Android:  add jackson-core-asl, jackson-mapper-asl

==================================

TODO:  
* Attribute roller and value editor
* (Done)Change theme holo light to holo (default is dark)
* check out slider gizmo
* Add Arduino reglist device 
** (registers for pins, indirectly addressed?  maybe a union with struct?)
** use strtok s below:  can use multiple delimiters: ":\n"
* use atoi(s) or strtol("FA", NULL, 16);
* Add jackson-core-asl, jackson-mapper.asl, jackson-xc to Votron

<pre>
#include <string.h>
char sz[] = "Here; is some; sample;100;data;1.414;1020";
void setup(){
  char *p = sz;
  char *str;
  Serial.begin(9600);
  while ((str = strtok_r(p, ";", &p)) != NULL) // delimiter is the semicolon
    Serial.println(str);
}
</pre>



12 hours
* 5/18/14: 8 hours: Minimal register based ETP.  Minimal register based target.
* 5/17/14: 4 hours: Trying to fix drop down menu


12 hours
* 5/10/14: 4 hours. Display works.  We have a demo.
* 5/08/14: 4 hours. Struggling with display code.
* 5/07/04: 4 hours. BlueLink returns complete lines, but cannot display.  Votron displays correctly.

25 hours.
* 5/04/14: 9 hours: BlueLink.  Round trip communications (1 char) work, but no UI feedback yet.
* 5/03/14: 5 hours: BlueLink 
* 5/02/14: 5 hours: Start working on Android BlueLink to communicate to Teensy.
* 5/01/14: 4 hours: BLE not on 2012 Nexus.  Get round trip to work on Teensy 3.1 with Blueterm
* 4/28/14: 2 hours at home:  Arduino DUEs and Bluetooth low energy (BLE 2) Shields arrive. Assemble, test. 

Status 
* Sample programs available at https://codebender.cc/example/ble_shield/SimpleControls
* Arduino DUE is 3.3 volts.  BLE Shields work with both 5 and 3.3 volts. 
* Android 2012 does not have BLE hardware enabled.
* Bluetooth works fully between Teensy 3.1 and Blueterm (On Android)

==================================

16 hours.

* 4/27/14: 4 hours at home.  BT Blink control working with Teensy 3.1, but no back telemetry.
* 4/26/14: 2 hours at home.  Working BT with Arduino pro/micro.
* 4/24/14: 2 hours at home.  Found Arduino Due/Shield combination.  Ordered Friday.  
* 4/24/14: 3 hours at home.  Installed Blueterm.  Tried to integrate Tablet with phone.
* 4/21/14: 3 hours at Syntilla.  Demonstrated Eclipse/Android/Github integration 

Status:  Blueterm commands changing blink rate on Teensy 3.1, but no back telemetry.  

==================================
==================================

Syntilla: 12 hours

* 4/18/14: 2 hours home: Figured out how to create new project->android->from sources...
* 4/19/14: 3 hours home: Figured out how to remove and fork a github project
* 4/20/14: 7 hours home: Created MIT licensed BlueAndruino project:  Action menu and android scanner.  Retest cloning.

Status:  
BlueAndruino "white world" project created in github Palooka University.  This project contains no Syntilla specific code, so can be shown and get help from other people.

BlueAndruino has a main menu and a "Scan" function that identifies nearby Bluetooth devices in discovery mode.

Syntilla: 20 hours:  Tool chain integration eclipse/github

* 4/17/14: 3 hours at home.  Borrowed windows machine.  Managed to port Bluetooth discovery program.  Senses bluetooth nodes in advertising mode, but that's all it does for now.
* 4/16/14: 3 hours at home.  Investigating eclipse github problem.
* 4/14/14: 3 hours at Syntilla.  Installed Eclipse plugins, but cannot download project to Windows.
* 4/13/14: 4 hours at home.  Install plugins in Eclipse to match tutorials.  Demonstrate project download.
* 4/12/14: 3 Hours at home.  Egit tutorials.
* 4/09/14: 1 hour at home.  BluetoothETP works from BlueRaven.
* 4/08/14: 3 hours at Syntilla.  First Android setup, start github.

Scintilla: 9 hours: Communication message format studies.  Conclusion:  Turtle or JSON will work, What's easiest for mike to parse?  JSON is easier for Android/External, Turtle is easier for archiving.

* 4/05/14: 4 hours at home.  Research message formats (ttl, json, ini)
* 4/06/14: 5 hours at home.  Looking for C libraries for turtle and rdf.  
*          http://librdf.org/raptor/ (TURTLE)
*          http://drobilla.net/software/serd/ (TURTLE)
*          http://librdf.org/rasqal/  (TURTLE)
*          http://www.digip.org/jansson/ (JSON)
*          Prototyped python library to read messages and write code.  

Conclusion: Too few message types to support libraries or automation, but JSON in/Turtle out is easier for Android.



Solution:
Use new project -> Android project from existing code:  Point to cloned git repository.
This does not alter the repository content, but creates the concept of a new Eclipse android project 
in the "Eclipse Workspace".  This was not obvious.

Additionally, check Project->Properties->Android.  For some reason, the dependency on appcompat is broken.  Must be removed and added again.  This fixes a lot of problems.


4/3/14

TODO:

* install haskell platform
* cjpad.cj.com/haskell
* Find Maven tutorial
* Find GitHug tutorial
* Build study list