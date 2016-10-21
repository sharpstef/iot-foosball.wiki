## Overview
This foosball table started out as something equivalent to a teaming project as we brought five people together in Austin, TX to retrofit an existing table with the sensors needed to track goals.  Version 2 of the code in this GitHub repo is a complete revamp and rethinking of that project to improve it's demo quality and appearance.  Feel free to let us know what you add to the app.  This is a very basic example of using Node-RED to work with an MQTT broker and a noSQL database.  

## Why Node-RED?
This table was conceived as a demo and nothing is more appealing than a visual interface.  So while there are plenty of wires and flows that could have been improved in raw code, this particular app is meant to visually guide a user through the logic as well.  Node-RED is a great wire framing platform and available on a variety of operating systems.  

**BEFORE YOU GET STARTED**: Node-RED and it's subflows are somewhat fickle on if they want to deploy correctly.  If you find you have issues then create the three services required and import the code manually. Check every single Cloudant node and that includes subflows. This may also mean recreating all of the Cloudant nodes or using an external Cloudant source for each. When in doubt, it's probably a problem with the Cloudant credentials. 

[![Deploy to Bluemix] (https://bluemix.net/deploy/button.png)](https://bluemix.net/deploy?repository=https://github.com/slkaczma/iot-foosball)

## Technologies
* [Watson IoT Foundation](https://developer.ibm.com/iotfoundation/)
* [Cloudant noSQL](https://cloudant.com/)
* [Node-RED](http://nodered.org/)
* [Express/Node.js](http://expressjs.com/)
* [Passport OAuth](http://passportjs.org/)
* [Twitter](https://apps.twitter.com/)

### Hardware: Suggested Parts and Tips for Fitting Your Foosball Table

#### The Basics
* Two Sets of Break Beam Sensors (Adafruit currently has the best option out there): [https://www.adafruit.com/products/2168](Adafruit)
* A Raspberry Pi 3 Kit (You need the memory card, a mountable case, a power supply, and the Pi): [CanaKit Raspberry Pi 3](http://www.amazon.com/CanaKit-Raspberry-Complete-Starter-Kit/dp/B01C6Q2GSY?ie=UTF8&psc=1&redirect=true&ref_=ox_sc_act_title_1&smid=A30ZYR2W3VAJ0A)
* An arcade push button (We purchased ours from Fry's): [http://www.amazon.com/Arcade-Buttons-Multicade-Choice-Colors/dp/B016ZSCOJU/ref=sr_1_3?ie=UTF8&qid=1458770680&sr=8-3&keywords=arcade+push+button+blue](http://www.amazon.com/Arcade-Buttons-Multicade-Choice-Colors/dp/B016ZSCOJU/ref=sr_1_3?ie=UTF8&qid=1458770680&sr=8-3&keywords=arcade+push+button+blue)

#### Wiring
Now for the wiring particulars we have a few suggested routes, but do what works best with your skill set.

You either can splice wires with female headers or solder headers onto the wires: [Female Headers](http://www.amazon.com/TOOGOO-Female-Solderless-Flexible-Breadboard/dp/B00HUH9GOC/ref=sr_1_1?ie=UTF8&qid=1458770795&sr=8-1&keywords=female+to+female+wires).  We went the splicing route.

You can use some cat 5/4 pair cable (ethernet cable) to splice the wires and make a common ground and power otherwise you'll need a lot of single strand copper wire.  We used four pair cable and kept a common ground and power with a separate data for each goal.  Total wiring is 5 ground, 4 power, and 3 data between the two sensors and the button.

If you're familiar with wiring then skip the soldering and buy some heat shrink wire [butts](http://www.elecdirect.com/butt-splice-heat-shrink-terminals-crimp-shrink-12-10ga-25pk?gclid=CjwKEAjww9O3BRDp1tq0jIP023YSJAB0-j1S1JUElzwio4ogohwFYLGEh8nma9iw-keqoVBC6fMOsRoC2vXw_wcB). You can also twist the wires to splice then and apply electrical tape.  Or skip straight to soldering and stop reading these instructions. 

#### The Table
Tables differ vastly across geography.  Our table is a [Tornado Cyclone II](http://www.foosballsoccer.com/cyclone-ii.html).  You can use whatever table you like with the caveat that you need a large enough return chute to place the sensors where the ball will both hit and not cause a large amount of sensor damage. 

#### Watson
The application has several canned taunts as players work through the game.  This audio plays through Firefox or Chrome.  If you want the players to hear the audio then you will need a speaker for your laptop or other web enabled device.

#### Tips for Installing
* Breadboard the sensors and button before you start installing.
* Set the python code on the Pi to autostart at boot so you can install it and leave it.
* If this is going to be used at a conference or other large event where lots of big cellphones are going to be clogging the air then secure a wired connection. 
* Install the break beam sensors towards the floor of the chute and slightly back from the goal to ensure the ball crosses. 

### Cloudant and Starter Documents
The app uses an instance of Cloudant running in [IBM Bluemix](https://console.ng.bluemix.net/catalog/).  The application also makes use of the Cloudant nodes so if you choose to deviate from Cloudant then you will need to recode the database sections. 

After deploying the application confirm that the players, games, and nodered databases exist.  Confirm that two documents exist in the games database with _ids of totalGames and 1. 

Example Game Document: 
```
{
  "_id": "1",
  "_rev": "1-d6afc36ecfefdbb4af0b53211c1501ff",
  "userTeamOne": "Anonymous",
  "idTeamOne": null,
  "userTeamOnePhoto": null,
  "userTeamTwo": "Incognito",
  "idTeamTwo": null,
  "userTeamTwoPhoto": null,
  "goalsTeamOne": 4,
  "goalsTeamTwo": 5,
  "startTime": "Fri Mar 11 2016 17:27:35 GMT+0000 (UTC)",
  "endTime": "Fri Mar 11 2016 17:32:40 GMT+0000 (UTC)",
  "lastBall": "2016-03-11T17:32:38.912Z",
  "currentBall": "2016-03-11T17:32:40.534Z",
  "gameActive": false
}
```

Example Player Document: 
```
{
  "_id": "3061923715",
  "_rev": "43-49357dbbf375e47cf1e1cd7826a377d5",
  "handle": "Heres__Ollie",
  "name": "Oliver Rodriguez",
  "photo": "https://pbs.twimg.com/profile_images/573244648291885057/qXxCD2am.jpeg",
  "gamesWon": 2,
  "gamesLost": 0,
  "pointsFor": 10,
  "pointsAgainst": 6,
  "lastPlayed": "Fri Mar 11 2016 21:12:41 GMT+0000 (UTC)",
  "lastGame": "33"
}
```

### Express Server and Node-RED
The Express server handles a minimal amount of processing to keep all of the app logic in Node-RED.  Therefore very few changes have to be made to the code to get it running for you.

#### server.js
Create an app with Twitter using **http://yourapproute.com/login/twitter/return** as the callback URL, replacing yourapproute.com with the URL for the root site of your application.  After you have the consumer key and token update **passport.use** and **client.post** in server.js.

```javascript
// Update the credentials with the information from your Twitter app 
passport.use(new Strategy({
    consumerKey: "TWITTER CONSUMER KEY",   //CHANGE ME
    consumerSecret: "TWITTER CONSUMER SECRET",  //CHANGE ME
    callbackURL: "http://yourwebsite.com/login/twitter/return" //CHANGE ME
  },
  function(token, tokenSecret, player, cb) {
    
	// Grab the Twitter photo and strip out the minimizer  
    var photo = player.photos[0].value;
    photo = photo.replace("_normal", ""); 
    console.log(photo);
  	
  	// Let Node-RED know there has been a successful login and send the profile data for further processing
  	var args = {
	   data: {id:player.id,handle:player.username,name:player.displayName,photo:photo,chosenTeam:team},
	   headers: { "Content-Type": "application/json" }
	};
	   
	client.post("**http://yourwebsite.com/player**", args, function (data, response) {  //CHANGE ME
		//console.log(data);
		//console.log(response);
	});
  	
    return cb(null, player);
}));
```
#### defaults/flow.json
Upon deploy the app should create the flow for the foosball table, but if it doesn't, navigate to defaults/flow.json and import the JSON into Node-RED.

#### Update Twitter Nodes
Navigate to the /red directory in a web browser and open the one light blue Twitter Out node to add your chosen Twitter account as the user.

#### Verify the Cloudant Nodes
There are several Cloudant Nodes in flows and subflows.  They should automatically pick up the Cloudant service for your app, but make sure to open a few to confirm. 

#### Watson IoT Foundation
The app deploys an instance of the IoT Foundation service.  You will need to run the following python code on your device and make sure it connects.  Update the blue Data from Table node with the correct credentials for your device and the service. 

#### Watson Text to Speech
Open the Watson Talks subflow and verify the credentials in the green Text to Speech node.  If no credentials are present then you will need to look up the credentials for your service.

You can access the Watson socket audio at /watson to hear taunts as players battle it out. 

### Raspberry Pi Configuration
This code is very similar to Version 1 but uses breakbeam sensors instead of avoidance sensors. [Vance Morris](https://github.com/vmorris) kindly consulted on the configuration of the Pi as well as modifications for his original code. We love you Vance!

#### table.py

You need the ibmiotf libraries and the RPI.GPIO libraries
```
sudo apt-get install python-dev python-rpi.gpio
```
```
pip install ibmiotf 
```

table.py must reside in /home/pi/my_table for the service file to work
```
sudo mkdir /home/pi/my_table
```

Update the credentials in table.py with your device credentials for the Watson IoT Foundation:
```python
# setup IoT Foundation information
# replace with your credentials
org = "ORG"
type = "table"
id = "ID"
method="token"
token="AUTH-TOKEN"  
```

#### pytable.service
To start the python code when the Raspberry Pi starts, add the pytable.service file to /lib/systemd/system 

Update permissions for the file:
```
sudo chmod 644 /lib/systemd/system/pytable.service
```

Configure systemd:
```
sudo systemctl daemon-reload
sudo systemctl enable pytable.service
```

Reboot:
```
sudo reboot
```

Confirm:
```
sudo systemctl status pytable.sevice
```

### User Interface
The only update to the user interface is for the colors assigned to each team.  Figure out the color for team 1 and team 2 and update public/assets/js/game.js with the correct labels. 

```javascript
// You will need to know which sensor maps to which team color.
var team1 = 'Yellow'; //TODO Change to match your Team One color
var team2 = 'Black'; //TODO Change to match your Team Two color
```

### Authors and Contributors
Version two of this code is the collaboration of [Stefania Kaczmarczyk](https://github.com/slkaczma) and [Oliver Rodriguez](https://github.com/odrodrig) for SXSW 2016. 