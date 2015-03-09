Etherboard log 3/9/15


3/9/15
Etherboard seems started by circa 2011.  


Structure:
* Exec "mvn exec:java -Dexec.mainClass=com.cj.nan.etherboard.EtherboardMain" 
* Data: path "target/data".  Example:  target/data/test0


Startup processing:
  EtherboardMain main starts 

* Main class: EtharboardMain (in "Etherboard.scala")
* Configuration: object Configuration ()
* Hosted at:  cjtools101 (log in and check json config file.)


Tooling:
* Backbone: (set up by Steve Witt)
* Jenkins: (To check logs, go to status and look for "latest test results" clipboard.  click "Console output")
* Jsoup: (xss abatement:  By me)
* qunit: (I must set up)
* Authentication and authorization: (Stu has these on paqman or others)
