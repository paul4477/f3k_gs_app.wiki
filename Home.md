
# f3k_gs_app
## Web based timer and score processing for GliderScore

***
## Introduction
Having toyed with a web based timer for iPhone I decided it would be useful to have competition and flying slot information presented within the same set of pages. Then ideally add in time submission as well.

This project is my attempt to achieve that.

## Integration with GliderScore
### Flying Slot Info
GliderScore has the ability to output round, group and timer info via the serial port for integration with LED displays. I intitially took the approach of taking that data and using that as the basis for the data that could be viewed using this app. After getting hold of the code for GliderSocre I was able to produce a slightly modified version that output that data via HTTP requests to this app and eliminated the need for any serial cables and also freed up that capability to continue to be used to drive the LED display.
### Scoring
Since GliderScore already has an online scoring system I then intend to duplicate the server side of that interface and allow GliderScore to interact with this app in place of the aspx based gliderscore.com.
This firstly means that we can take this data and manipulate it through the browser based app and secondly removes an reliance on Internet connectivity at the flying field.

## Installation
It is expected that this will run on the same laptop that is running GliderScore.
Requires: 
* Modified GliderScoreDigitalTimer.exe
* MongoDB

Steps to install:
* Install node/npm
* git clone <this repo>
* npm i # from within cloned directory
* export NODE_ENV=dev # or production
* adjust config in config/dev.json or production.json
* npm start # or npm run dev

