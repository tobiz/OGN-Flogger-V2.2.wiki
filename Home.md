Welcome to the OGN-Flogger-V2.2 wiki!

OGN-Flogger is a Python APRS/OGN program to log flight times, duration and maximum heights achieved.

# Functionality
## Screen Shots
### General
Once a change has been made to any of the fields in any tab click the green "Update" button to make the change, or the red "Cancel" button if the change is to not take effect.
To run the app click the "Run" menu item at the top of the screen and click "Start" or "Stop" as required.  Once "Run" has been clicked the app runs until sunset (really, dusk) when it stops logging data and starts its analysis process, this takes a few seconds depending on the power of the machine on which it is run.
To exit the app click the menu "File" item and click the "Quit" drop down button.


### APRS Setup Tab
This specified how the access the APRS server to receive the FLARM data and which FLARM base stations to receive the data from.

[[https://github.com/tobiz/OGN-Flogger-V2.2/blob/master/img/20190109_114157_Flogger_APRS_Setup.jpg]] 

### Airfield Data Tab
This specifies the home or base airfield from which glider launches data is to collected. If the airfield name is known then only this has to be input, the airfield details such as club name, latitude, longitude and altitude are retrieved from a database. FLARM Radius is the distance in km up to which FLARM signals are to be used.  Landout Radius is distance in metres from the airfield which is considered a landout.  Data retention is number of days which data is to be held; after this specified number of days it is deleted.  Horizon adjustment is determined by the height of the airfield above sea level and is used in the calculation for determining dusk; at which time it is assumed all flying will have stopped and the database of the days flight details can be processed.

[[https://github.com/tobiz/OGN-Flogger-V2.2/blob/master/img/20190109_114302_Flogger_Airfield_Data.jpg]] 

### Flight Config Tab

[[https://github.com/tobiz/OGN-Flogger-V2.2/blob/master/img/20190109_114407_Flogger_Flight_Config.jpg]] 


### Fleet List Tab
This specifies the gliders, tugs etc which are part of the club fleet and for which flight data is to be logged. Aircraft can be added and removed from the list using the "Add Aircraft to Fleet" box. Each aircraft must be given a unique number in a designated range: 0-99 for gliders; 100-199 for tugs; 200-299 for motor gliders; 300-399 for anything else, eg helicopters etc. This coding is just to enable the system to determine which are gliders and tugs.

Image TBS

### Advance Tab

[[https://github.com/tobiz/OGN-Flogger-V2.2/blob/master/img/20190109_114453_Flogger_Advanced.jpg]] 






# Installation


