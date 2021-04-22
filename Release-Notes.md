Video explaining what it is and how it works.  https://youtu.be/wyMdxuxK__U
**2.0.0.36**

<li>
Under the Stint Analyzer Configuration Screen you can now select on the graph to display lap times every x laps.  The default is 1
</li>
<li>
Also Under the Stint Analyzer Configuration Screen you can now hide the fastest laptime from the grid
</li>
<li>
Fixed a issue with clicking the Clear button while the Sim is not running causes an error. Thanks Devin
</li>
<li>
Added the ability to delete a Discord Attachment from the Documents/StintAnalyzer Folder after it is sent to Discord. When sending an attachment to Discord there is
a checkbox that says Delete After Posting to Discord. It will remember if you selected it for the next time you send.  If you click No to send it to Discord it will not 
delete the attachment.  
</li>


<h2>Version 2.0.0.35</h2>
<ul>
<li><b>New Feature - Compare 2 Setups</b><br> 
<a href="https://youtu.be/7-5PiIHM2Oc"><h3>Click to watch a YouTube Video explaining</h3></a><br>
You can now compare 2 setups. This will only work for your own stints<br>
In the <b>app.ini</b> file, you must have the following flag set to on which it is by default.<br>
[Misc]<br>
irsdkLogSetup=1    ; Log the current setup to telemetry
<br><br>
Next you will need to set SA to log your setup.  You can click Options and <b>Save Setup in Stint Data.</b>  <br>
Load a setup in the car, turn a timed lap (meaning the lap shows on the grid).  Click the checkbox beside the Stint and click the Compare 2 Setups Button This will bring up a new 
screen that will allow you to see the setup.  You can compare 2 different stints and see the changes in the setup. Any differences will be highlighted in red.<br> 
<img style="width: auto; height: auto; border:1px solid black;" src="https://cdn.discordapp.com/attachments/740205036084396044/829855119788998676/unknown.png"/>
</li>
<li>Fixed the Discord Attachment still trying to send if you hit cancel
</li>
<li>Fixed a bug in the sorting of Bucket 8.  
</li>
<li>Fixed an issue with importing laps from another session if that driver was not in this session</li>
<li>Found a possible issue with after hitting the clear button, drivers might not get re-loaded.  If you hit clear it will try to reload all the drivers in the current session
before continuing.</li>
</ul>


**2.0.0.33**
Sorry for all the quick updates, I really hope this is the last one for a bit

* Changed the graph to toggle whether to show the lap times on the graph or not, this makes the graph not as busy with a lot of stints listed.  Also added the setup name if known to the graph legend. This will only be populated on new data.  Opening a old SA Session will not display it.


**2.0.0.32**
Ok, sorry for having such a quick update but found a couple of bugs and a small enhancement I wanted to make.  

* Added a couple of Links under the help menu. There is now a link Stint Analyzer Facebook Page, you can take a survey, and also contact support. Hopefully this will help in communication.
* Found a bug with the highlighting the 4th bucket on the fast lap average and fixed it.
* Found a bug with highlighting the current stint when sorted by a different column
* Added Text-To-Speech to say "That's your fastest lap" for the session. This is only for your laps, not if someone else puts up a faster lap
* Added Text-To-Speech to say "Fastest x Lap Average" when you run your fastest bucket average for the session. If it's your first lap it will just say "x Lap Average".

**2.0.0.31**

This might be the last update for a bit unless someone uncovers a bug that needs addressing.  I feel like it's at a pretty descent place at the moment and with this update I feel like this might check off a couple of requests that have been made.  

Also would you mind taking a small survey about Stint Analyzer by clicking on the link?  
## **https://forms.gle/NxTcACqEeYLrYSnK9**

Lastly you can follow Stint Analyzer on Facebook 
## **https://www.facebook.com/groups/2825547117719286**

* One of the most requested features was to allow for custom lap averages. This release will allow you to put up to 15 custom lap average buckets. If you make a bucket 0 it will not be shown. I set some custom values similar to what I have hardcoded now. But I can see that short tracks probably want to increase the lap count since you can run 10 laps pretty quickly. To change this click on Options and Stint Analyzer Configuration.
<br>

![](https://cdn.discordapp.com/attachments/740205036084396044/827930152331771914/unknown.png)


* Also along the same lines is a running average. This will be an average of the last x laps. This can be adjusted on the same screen as above. If you make it 0 the column will be hidden. The default value is 10
* Since you can now create your own custom lap averages I changed the Say Lap Averages and Say New Stint to use Text-To-Speech. So that it can be any value
* Added a button to remove selected stints. You can click the checkbox on the grid and click Remove Selected Stints and the Stints will be removed. If you do this by accident you can click on options and Restore All Stints.
* Added 2 new Discord Placeholders called {TEAM_NAME} and {FRIEND_TEAM_NAME}. If it is a team event {DRIVER_NAME} and {FRIEND_NAME} will be replaceed with Name - Team Name (ie: Ricky Thompson - Team Stint Analyzer)
* Some small tweaks to the overlay. Moved a few things around to hopefully make it a little easier to read. Once you are under 5 laps to needing to pit the font changes to red.


**2.0.0.30**
* Discord Messages weren't being reset correctly if you clicked the reset Discord Messages Button or on Initial Install.


**2.0.0.28**
I skipped around a little on the releases for this one just because I made some changes and testers found a few issues and I fixed them in another release.

Anyway onto the notes:
* Updated the PDF documentation to closer reflect the current state of the app.
* **PLEASE READ** This is very BETA but I added an overlay to show current stint information.  This comes defaulted to off.  If this causes you stutters or any performance issues please turn it off.  I debated even releasing it but it works well on my system but it's pretty recent system.  This isn't really meant for streaming or anything just wanted to give some basic information about your current stint.  The overlay should only show while you are in the car.  There are currently 2 options, Show Overlay and Make Overlay Transparent. Show Overlay toggles whether it is shown or not.  Make Overlay Transparent might not do what you think.  If the Make Overlay Transparent is not checked, this allows you to move the overlay around on the screen by clicking and dragging the window around. Once you have the position set you can then Make Overlay Transparent. Why is that important? This allows you to be able to click through the overlay if you need to. Also iRacing needs to be the focus window after you get everything set. This will only work in Window mode in iRacing and will not work in full screen mode like most overlays. The information on the overlay is Current Lap, Laps Remaining or Time, Last Pit Lap, Laps you have ran so far this stint and the current running average, Best Lap This Stint and Time, and Fuel Remaining.  I also attempt to show you the last fuel stop and the amount of fuel to take.  This is conservative values because I didn't want anyone to run out of gas due to some miscalculations.  There are other apps out there that are probably more accurate.  I use SimRacingApps and a widget I wrote called PitBoard available on the SRA Facebook Group and this is what it was kind of themed after.  

![](https://cdn.discordapp.com/attachments/740205036084396044/817491776490700870/unknown.png)

* New Discord placeholder {SOF} for Strength of field
* Reworked all the Discord placeholders. The capitalization/lower case were causing some users problems with spelling so I made everything capital letters and underscores between the words.


{AIR_TEMP} = Air Temperature
{CAR_NAME} = Name iRacing supplies for the car name
{CAR_NUMBER} = Your car number
{CAUTIONS} = Number of Cautions during the race
{CURRENT_LAP} = Current Lap the leader is on
{FINISH_POSITION} = Race Finish Position
{DRIVER_NAME} = Your iRacing Name
{INCIDENTS} = The number of incidents you have gotten so far if team event it will show both the team and driver
{LEADER} = Current leader
{LINK} = Race result link to the iRacing Website
{POLE_WINNER} = Pole Winner from Qualifying Session
{POLE_WINNER_LAP_TIME} = Pole Winners Lap Time from Qualifying Session if they qualify. If not, it will be -1
{POSITION} = Your current position
{QUALIFY_TIME} = Your Lap Time form Qualifying Session if you qualify. If not, it will be -1
{RACE_LENGTH} = Total Laps or time
{RACE_REMAINING} = Laps or time remaining
{RACE_WINNER} = Race Winner
{RELATIVE_HUMIDITY} = Relative Humidity
{SESSION_TYPE} = Session Type (practice, offline test, warmup qualifying, race)
{SIM_TIME} = Track Time of Day
{SKIES} = Partly Cloud, Mostly Cloudy, Clear, Overcast
{SOF} = Strength of Field for the session
{START_POSITION} = Start position from Qualifying
{TRACK_NAME} = Name of the Track
{TRACK_STATE} = Track State Usage
{TRACK_TEMP} = Track Temperature
{WIND_DIRECTION} = The wind direction N, NE, E, SE, S, SW, W, NW
{WIND_SPEED} = Wind Speed

**MultiClass**
{CLASS} = Class name
{CLASS_FINISH_POSITION} = Class Finish Position
{CLASS_LEADER} = Current Class Leader
{CLASS_POLE_WINNER} = Class Pole Winner
{CLASS_POLE_WINNER_LAP_TIME} = Class Pole Winner Laptime
{CLASS_POSITION} = Class Current Position
{CLASS_RACE_WINNER} = Class Race Winner
{CLASS_START_POSITION} = Class Start Position

**Friend**
{FRIEND_START_POSITION} = Friend Start Position
{FRIEND_QUALIFY_TIME} = Friend Qualifying Time
{FRIEND_CLASS_START_POSITION} = Friend Class Start Position
{FRIEND_CURRENT_POSITION} = Friend Current Position
{FRIEND_CLASS_CURRENT_POSITION} = Friend Class Current Position
{FRIEND_FINISH_POSITION} = Friend Finish Position
{FRIEND_CLASS_FINISH_POSITION} = Friend Class Finish Position
{FRIEND_NAME} = Friends Name
{FRIEND_CLASS} = Friends Class Name
{FRIEND_CAR_NAME} = Friends Car Name


**Version 2.0.0.26**
* More information added to the Stint Summary Screen.  Gave the user the ability to manually enter the Hot Tire Pressures to see the PSI build over the run.  This also shows the Cross Temp/PSI build use these how you see fit.
![](https://cdn.discordapp.com/attachments/740205036084396044/817204467199246346/unknown.png)
* Added Track State to the data screens
* Added {WEATHER} and {TRACK_STATE} to discord place holders


**Version 2.0.0.25**
* Tire Temp/Wear Comparison - this will show the tire wear/temp for several stints. The setup name is also on the grid to the right.
![](https://cdn.discordapp.com/attachments/740205036084396044/814624685424771082/unknown.png)

* Request from a VR User to have it say the Lap Average you are on. There are several wav files that you can replace in the programs installation folder. Under options you can select Say New Stint/Say New Lap Avg.  If these are selected the Beep sound will not place. Its defaulted to off

	SA_Beep.wav - is the sound made when a new lap average is posted
	SA_Beep2.wav - is the sound made when a new Stint is posted.
	LapXAvg.wav - Replace X with 3,5,7,10,15,20,25,30,35,45,50,75,100 is the spoken words X Lap Average
	NewStint.wav - will say Starting a new run

Wait what happened to 2.0.0.22 and 2.0.0.23?  I fixed a couple of small bugs in the previous releases and had a couple of users testing it, when a winter storm hit and we could not go anywhere, so I went on a coding binge. This release will combine all versions.  Also did a video of how to setup the Discord Integration.  **https://youtu.be/s0u4cSkZcPo**.  If you are having issues some of the common problems are answered on the FAQ page.  **https://github.com/stintanalyzer/stintanalyzer/wiki/FAQ**

**Version 2.0.0.24**
* Had an issue with the friends message where it kept adding Other Notables over and over again. Added a new Discord message called Discord Friend Heading and the default is Other notables: So if you customized any messages these might get reset
* Found an issue with Metric/Imperial Units of Measure. Let me know if there are some values showing up incorrectly.  
* Added weather information to the top of the main screen. Also the Air Temp/Skies is tracked per lap and is shown on the Stint Summary and when Exporting the data to CSV.

**Version 2.0.0.23**
* An attempt at Dark Mode, it's not perfect but a little lighter or darker on the eyes. Go to Options, Click Dark Mode.
![image](https://cdn.discordapp.com/attachments/740205036084396044/813789373890822154/unknown.png)
* Fixed an issue with a sound file not existing in the installation program.
* Fixed an issue with the checkbox on the grid not unselecting after a selection had been done. It should not toggle off after the action has been completed.
* **Big Update** thanks to my buddy Greg - you can now import laps from a previous session provided you have saved the session json. Another reason to use Options/Autosave. You can click File/Import Laps and it will open a File Browser Window. Normally these json files are stored in Documents/StintAnalzer. The file name is usually the track name and config, car, and a timestamp.json. Similar to this homestead_oval_stockcars fordmustang2019_2021-02-18 17.39.14.json. After you click File/Import Laps the browser will open asking which json file to open. You can then select the file and open. One thing to note, if the track is different than what you currently have open a warning message will be displayed. So if you are running laps at Bristol but try to open a Homestead file a warning message will display. Another note, if you try to import a stint to a driver that is currently running laps or SA thinks is running laps you will get a warning as well. If you try to import laps of a driver in your session this will stop their current stint while importing the new stint and create another stint.  For example if Driver A is on track doing laps and you try to import laps from another session from Driver A his stint will stop during the import and a new stint will be started after the import is completed.  I attempt to warn you of this but many variables come into play.  
**Video showing how it works: https://youtu.be/UZbggzYb-Dg**

**Version 2.0.0.22**
* If Show Only My Stint was selected the beep was not playing
* Maybe the pitting behind the start finish line bug is completely fixed now.  This one has been a thorn in my side.  If you pit behind the start finish line iRacing will count your outlap which really skews the averages.  This one was just hard because you don't know where you are relative to the start finish line. Hopefully this squashes this bug for good.  But I wouldn't bet on it.  

**Version 2.0.0.21**
* Added ability to remove a stint. To remove a stint right click on a line on the stint lap grid and click remove stint.  If you accidently removed the wrong one you can click options and select restore all stints.  
* On the stint compare screen added a grid break between the drivers to make it a little easier to read.
* Updated the website address on the Help menu

**Version 2.0.0.20**
* Found a bug with Discord messages in a team event.  

**Version 2.0.0.19**
* Added the ability to display/export lap times in hh:mm:ss.mmm. Although my data mind does not like this because it makes it hard to manipulate the time in Excel I can see the usefulness.  So I made two new options, one to display the time in minutes and one to export the time in minutes.  This can be changed from the options menu and set.  The Graph though I had to leave as seconds because the graph widget I'm using would not graph based on a time format.  So at least for now it's staying as seconds. In Excel you might want to do a custom format to see extra decimal positions. The Custom format would be mm:ss.000 

![image](https://user-images.githubusercontent.com/77160746/105073607-e4593d00-5a4c-11eb-90af-d583b3184e06.png)


* Fixed a bug with Graphs on Multiclass sessions.  It would not display a graph when multiclass.

* Add the ability to check GitHub when a new update is available.  A new button will display at the bottom when a new version is available. It would be advised to close the application before trying to install a new one.  

![image](https://user-images.githubusercontent.com/77160746/105073468-b8d65280-5a4c-11eb-8788-f62b84277d8b.png)

**Version 2.0.0.18**
* Hopefully finally fixed the bug if you are pitted behind the start finish line.  For those that don't know, if you pit before the start finish line when you cross the line iRacing starts timing the lap and really skews the lap averages.  So if you happen to get a pit stall before the start finish line I ignore the first lap time.  If under green though and you don't get out of the car it will continue counting.  But once you get out of the car it will stop counting that lap time.  It was a tricky bug to catch. 

Also if you are interested you can change the **core.ini** file to select which pit stall you get.  

**Version 2.0.0.17**

* Added options to play a sound at the start of a stint or when a new average has been calculated for the your car. This can be turned on and off from the options menu. You have the option of playing a sound at the start of a Stint and/or each time a new average has been calculated. The intent of this was to keep people from looking at the grid to see if a new average was calculated. This is turned off by default.

* Big update for Discord Messaging for Multi-class and Friends. Discord will now show your friends positions as the race goes on. I had to rework the Discord Setup Screen as well.

**NOTE: If you don't want any of these messages to be sent to your discord server you can blank them out and the message will not send.**

This is an attempt to giving more multi-class support in the discord messaging. Also a option which I wanted for a while to also put out friends that are in your race information with race updates and results. Several new discord placeholders were created for these options. Below is a complete list as of now:

{carName} = Name iRacing supplies for the car name
{carNumber} = Your car number
{cautions} = Number of Cautions during the race
{currentLap} = Current Lap the leader is on
{finishPosition} = Race Finish Position
{driverName} = Your iRacing Name
{incidents} = The number of incidents you have gotten so far if team event it will show both the team and driver
{link} = Race result link to the iRacing Website
{leader} = Current leader
{poleWinner} = Pole Winner from Qualifying Session
{poleWinnerLapTime} = Pole Winners Lap Time from Qualifying Session if they qualify.  If not, it will be -1
{position} = Your current position
{qualifyTime} = Your Lap Time form Qualifying Session if you qualify.  If not, it will be -1
{raceLength} = Laps or time
{raceRemaining} = Laps or time remaining
{raceWinner} = Race Winner
{sessionType} = Session Type (practice, offline test, warmup qualifying, race)
{startPosition} = Start position from Qualifying
{trackName} = Name of the Track  

These are based on the class you entered the race. Notice I found a bug in the SDK in AI races do not appear to populate the class name only the class id number.

MultiClass
{class} = Class name
{classFinishPosition}  = Class Finish Position
{classLeader} = Current Class Leader
{classPoleWinner} = Class Pole Winner
{classPoleWinnerLapTime} = Class Pole Winner Laptime
{classRaceWinner} = Class Race Winner
{classStartPosition} = Class Start Position  

These loop through all your friends and append to the end of the messages.
Friend
{friendStartPosition} = Friend Start Positioni
{friendQualifyTime} = Friend Qualifying Time
{friendClassStartPosition} = Friend Class Start Position
{friendCurrentPosition} = Friend Current Position
{friendClassCurrentPosition} = Friend Class Current Position
{friendFinishPosition} = Friend Finish Position
{friendClassFinishPosition} = Friend Class Finish Position
{friendName} = Friends Name
{friendClass} = Friends Class Name
{friendCar} = Friends Car Name


**Version 2.0.0.16**
* Added some support for multiclass races.  Color coded the car numbers to match iRacing and added the car class.  If you sort by car class it will sort by class first then driver second.
![image](https://cdn.discordapp.com/attachments/740205036084396044/797195918867824650/unknown.png)
* Changed the sorting when clicking on the Average Lap Buckets.  It will sort by the Bucket you click and then move to previous bucket if no time was in the bucket you selected. 
![image](https://user-images.githubusercontent.com/77160746/104061128-9ecf8100-51bd-11eb-9d4a-7f19dcc4582d.png)

**Version 2.0.0.15 - INITIAL PUBLIC RELEASE$**
* Cleaned up the green highlight of the current stint some.  It's still delayed but will keep the current stint highlight until a lap is recorded for a new stint
* Removed the Export All button as it was kind of redundant.  You can click the checkbox at the top of the header of the grid to Select All and then click export selected. 
* Fixed a issue that could cause a error message when going from one session to another.  

**Version 2.0.0.14**
* Fixed issue with Min/Max settings for the player car getting erased sometimes
* Highlight your current stint green to make it more visable.  This is a little delayed, as I off load this processing not to consume too much of the CPU while calculating averages and highlight columns. It doesn't work exactly the way I would like so might re-visit it at a later time.  For example as soon as the next stint starts the color gets removed and then added back. I would like for the color to stay there until a new row is inserted but might not be possible without some re-work.

**Version 2.0.0.13**
* Minor bug fix with sending a text message from Discord Setup Screen
* Fixed the Y axis of the line graph to show the value for each line.

**Version 2.0.0.12**
* Fixed issue with Take Screenshoot button on the compare 2 stints screen.
* Worked on improvements to the graph selections and zooming
* Made some improvements to the compare 2 stints screen to have total time and total time difference

**Version 2.0.0.11**
* Autosave will always save to Documents/StintAnalyzer if it exists. Otherwise it will go to your Documents folder.  If it does not exist then it will not autosave.  

**Version 2.0.0.10**
* Attempts to fix a hard error that could happen.

**Version 2.0.0.9**
* If was in a practice session before the real race session began SA wasn't resetting

**Version 2.0.0.8**
* Added option to not count caution laps under race conditions
* Adjusted when a stint is created.  Must either perform a pit service or get out of the car.  This was a pretty big change even though it 	might not seem like much.  
* Changed the Logo icon a bit, might not update automatically for those that already have it installed.  


**Version 2.0.0.7**
* Another attempt at fixing the bug where when pitted before the start finish line was sometimes counting the out lap
* Added ability to zoom using mouse wheel 
* Added ability to left click and drag across the graph to select the laps to view.  The graph will resize to show a more zoomed in view
* Added Reset View button in case someone doesn't have a scroll wheel and wants to set back to normal view

**Version 2.0.0.6**
* Fixed a issue with the compare not clearing the previous lap compares.  

**Version 2.0.0.5**
* Added option to only show my stints
* Added option to only show current stints
* Added option to only show current stints during a race
* Re-arranged the top menu bar to have options seperated from the File Menu
* Show the lap data in a grid on the summary screen.
* Fixed a issue with remote cars speed.  Since remote cars speed is calculated sometimes it would get a very high speed.  Tried to smooth this out some.
* Fixed a issue with remote cars showing fuel amounts.  iRacing doesn't provide this information for remote cars and it was pulling the players car fuel amount
* Fixed a issue that could cause the app to crash going from one session to another.

**Version 2.0.0.4**
* Hopefully fixed a issue with closing the graph screen.  Seems it was trying to close multiple times.  

**Version 2.0.0.3**
* Fixed missing icon

**Version 2.0.0.2**
* Added a new screen to show the changes that have been made by version on first start up
* Added your qualifying time as a discord message Placeholder called {qualifyTime}
* Fixed a issue if same driver name in same race (Should only happen in AI races) the grid will show them differently.
* Attempt to get last tire readings at the end of a race session since it does not return you to the pits if you just pull off the track.  Getting the tire temps is pretty tough because you don't know when they actually change. Maybe if we ever get to re-use tires they will put this in the session string somehow but that's another story.  
* Updated the Icon with the new SA logo
* Fixed some issues with the discord messages.  
* Auto updated the Discord messages with this new version since I can't seem to get Jeff to press the Reset Discord Messages to Default button
* Error occurs sometimes when trying to update tire data. Put some more error checking around this.  Tire Temps/Wear tries to update the    last row of the LapData after the tire information changes.  Since iRacing only updates after tires are changed it's tricky since cars can         reset to the pits many times before completing a lap.
* If Discord Bot Token or Bot Client Id is changed all fields become disabled on the Discord Setup Screen.  You must save the data first    before the app can reconnect to the Discord Server.
* Tried to fix a issue that could cause the program to hang on exit.
* Added a message when a file is uploaded to Discord to say who it is uploaded by.  The name comes from iRacing and I may need to add       a way to just populate the name when the application first starts.
* Reworked some of the Discord Messages to get the position after qualifying, and also the pole winners lap times. 