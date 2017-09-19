## Mail Tracking Unit
This unit consists of Modular Scripts that exercises the tracking functionality of the mailBus. It is responsible for keeping track of all mails sent by the mailBus. It also monitors the mails that have been opened and not opened by the recipient. 

### Modules Explained
* TrafficCaptureInterface _[returnImage.php]_
* ValidRecieverProcessing _[BackEnds/entryFilters/recieverEntry.py]_
* InvalidRecieverProcessing _[BackEnds/entryFilters/suspiciousEntry.py]_
