## Context
The first version of the tool was developed during a data science hackathon (http://devpost.com/software/smartads)
The data files used were provided by the hackathon organizers.

## Basic architecture
* Database: stores the parsed and categorized data about mobile devices (latitude, longitude, timestamp, apps, mobility category)
* File parsing and loading: infra-structure to read, write, process, and test large data files
* Classifier: applies categorization rules for the mobility of the device user (home, at work, or commuting)
* Merger: joins the information about device location with the apps the user is potentially utilizing within an hour
* Controllers: query the database and format the data in JSON format to be visualize on a Google Map and on a D3.js TreeMap
* Web page: provides GUI to request data by date and presents the results on a Map and a TreeMap (check the Screenshot at the end of this page)

## Classification rules
* If coordinates of same device are not within a quarter of a mile radius, then categorize the device as moving
* If device is not moving and the data points correspond to business hours (from 8am to 5pm), we assume the device user is at work
* If device is not moving and the data points fell outside business hours (from 8am to 5pm), we assume the device user is at home

## Platform:
APIs adopted: 
* Google Maps API
* D3.js TreeMap

### Languages adopted:
Javascript, PHP, Ajax, MySql, and Java 

## Sample screenshot:
![Screenshot of tool](https://github.com/teekwak/allgrads-hackathon/blob/master/ScreenShot_AdSmart.jpg)
