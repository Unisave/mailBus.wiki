## Mail Tracking Unit
This unit consists of Modular Scripts that exercises the tracking functionality of the mailBus. It is responsible for keeping track of all mails sent by the mailBus. It also monitors the mails that have been opened and not opened by the recipient. 

An additional security feature designed to work as a honeypot has also been coded into each level of the sanitisation and validation process for protection and monitoring for possible attacks

### Modules Explained
* TrafficCaptureInterface _[returnImage.php]_
* ValidRecieverProcessing _[BackEnds/entryFilters/recieverEntry.py]_
* InvalidRecieverProcessing _[BackEnds/entryFilters/suspiciousEntry.py]_

![](https://raw.githubusercontent.com/Unisave/mailBus/19489090aac7ef5af733475859d5a7f42397445e/wikiAssets/images/Mail%20Tracking%20Unit.jpg)