Video explaining what it is and how it works.  https://youtu.be/wyMdxuxK__U
<br><br>
If you are having trouble please visit the FAQ Page.
[https://github.com/stintanalyzer/stintanalyzer/wiki/FAQ](https://github.com/stintanalyzer/stintanalyzer/wiki/FAQ)
<br><br>
<h2>2.2.1.30</h2>
No new features, just extending the expiring date to 07/01/2025.  I put an expire date on the app in case iRacing changes anything and breaks the app in the future.

Life has really gotten in the way of making any new enhancements to this app and I don't see that changing in the near future. 

<h2>2.2.1.29</h2>
I haven't been real active on iRacing in a while.  I've still been hanging around and keeping up with the activity just haven't raced in quiet some time. My interest in iRacing isn't what it used to be. I considered re-writing SA from scratch because I've learned so much on this journey and know there are a lot of things that could be improved and made more efficient but haven't really found the motivation to do that yet.  I haven't gotten a lot of bugs in the past few months so I hope everything is working well.  I don't know what if any changes will be needed for rain when it comes. I hope everyone has a Merry Christmas and Happy New Year! 
<ul>
<li>
Fixed a small bug if you clicked on the navigation bar you would get an error.  You could click continue and the app still worked but cleaned that up.
</li>
</ul>

<h2>2.2.1.28</h2>
<ul>
<li>
Fixed an issue with the Sim Time of Day being cut off on the main grid screen
</li>
<li>
Added the Sim Time of Day to the Race overlay
</li>
</ul>

<h2>2.2.1.27</h2>
<ul>
<li>
Fixed a bug when Right clicking on a single stint to send the graph to discord it was always picking up the first stint. This should now send the correct graph for the correct stint. Thanks Geoff
</li>
</ul>
<h2>2.2.1.26</h2>
<ul>
<li>
Added a new option under the Options menu to Ignore Sounds Options and Ignore Region Settings.  Basically, I had a user that SA was crashing when trying to load the sound device listing in the SA Config screen. In case this problem happens to anyone else this will bypass trying to load the sound devices and regions settings. I included region settings because both region and sound settings are not normal processes and I thought something could cause an issue in the future. You only need to select these new options if you are having a issue with SA crashing when going into the SA Config screen.  
</li>
</ul>
<h2>2.2.1.25</h2>
<ul>
<li>
This is an attempt to fix an issue when someone has invalid characters in their setup name, driver name, or team name and not allowing SA to function. If you have trouble with this version please let me know you can always go back to the previous version.
</li>
<li>
Fixed an issue with the tire temps being incorrect on the setup comparison screen
</li>
</ul>
<h2>2.2.1.24</h2>
<ul>
<li>
Minor bug fixes.
</li>
<li>
All previous versions were set to expire on 7/1/2023.  I have bumped this date up to 7/1/2024 in this version.  After 7/1/2023 all previous versions will no longer work.  This was to keep from supporting old versions of the software and to help protect against changes in technology like new OS versions and/or iRacing SDK changes.  
</li>
</ul>
<h2>2.2.1.23</h2>
<ul>
<li>
Fixed a issue that could cause the database file to not get created in some cases.  If you are having issues with SA closing after a switch from one session to another this might be the fix for you.  If you are still having issues please either contact me directly on iRacing or use the Help/Contact Support.
</li>
</ul>
<h2>2.2.1.22</h2>
<b>I recommend you first be on 2.2.1.21 before upgrading to 2.2.1.22. </b>
<br>
<br>
<b>What is in this version.</b>
<br>
<ul>
<li>
Moved most of the settings (100+) to be stored into an file now.  This file is located in Documents/StintAnalyzer/StintAnalyzer.saconfig.  I tried hard to make sure it copied the settings over from the old settings but there maybe an instance where that doesn't happen correctly.  This is mainly because the settings would sometimes become corrupt and users were having a hard time finding them. Also this will help with some things in the future as well.
</li>
<li>
The stint data is now being compressed. This will take up less space.  You can still open older stint data but if you send someone stint data from this version and they are on a older version they will not be able to open.  
</li>
<li>
Added the ability move the SA Database to a new folder.  Go to SA Configuration/Export.  New option to allow you to browse to a folder and attempt to move it to the new folder.  It will give you a message box saying this will take place immediately and then if it was successful or not.
</li>
<li> 
Can now add the Team and Car Name to the Grid.  This is under SA Configuration/Grid Options.  The team and car name if selected will be added to the far right.  If you wish to move it just take the column and drag it to the desired location.  The team name should only show up during a team event.  
</li>
<li>
Fixed a issue with the Auto send Graph to Discord where it would send the graph too often
</li>
</ul>
<h2>2.2.1.21</h2>
<ul>
<li>
Found a small bug in the auto send graph to discord function.  This has been corrected.
</li>
</ul>
<h2>2.2.1.20</h2>
I always try and help if you have issues with Stint Analyzer so reach out to me if you do.  Maybe sure and check out the FAQ if you are having trouble it has some common fixes.  <a href="https://github.com/stintanalyzer/stintanalyzer/wiki/FAQ">https://github.com/stintanalyzer/stintanalyzer/wiki/FAQ</a>
<br>
<br>
One common issue is the configuration files gets corrupted.  This tells you how to fix that.
<a href="https://github.com/stintanalyzer/stintanalyzer/wiki/FAQ#i-am-getting-an-error-similar-to-the-one-below-when-starting-stint-analyzer">https://github.com/stintanalyzer/stintanalyzer/wiki/FAQ#i-am-getting-an-error-similar-to-the-one-below-when-starting-stint-analyzer</a>
<br>
<br>

<ul>
<li>
Tweaked on fuel usage some more. Mostly around caution laps. I recommend you turn on Do Not Count Cautions as it skews the data, but I also tweaked the fuel usage during a caution to hopefully get it more accurate.  
</li>
<li>
New Feature: Ability to have a stint graph sent to discord at the end of a stint. Like the Auto Send Stint Summary, Auto Send Stint Graph will send a graph at the end of a stint. If you have ran multiple stints it will auto send all of your stints that you have ran on the graph. You can also right click on a stint and select Send Stint Graph to Discord. This will only send the single stint. To configure this go to Discord Settings. It uses the same settings as the Auto Send Stint Summary. You can choose Practice/Race/Both and the minimum number of laps.  It will go to the Stint Summary Channel.

![image](https://user-images.githubusercontent.com/77160746/218200262-1914d1e3-04d2-40e5-91d7-d29cd234ff02.png)

![image](https://user-images.githubusercontent.com/77160746/218202026-02d4ac3b-d707-492e-83f2-a374c0552dc2.png)

![image](https://user-images.githubusercontent.com/77160746/218204513-801708cc-f235-4f9e-90cf-5a4ab1ef6bf2.png)

</li>
</ul>
<h2>2.2.1.19</h2>
<ul>
<li>
HOT FIX - Found a issue if using Metric measurements that could cause the app to crash or not count your laps.  I apologize if this caused you issues. Thanks to Sam K for helping me find the issue.
</li>
</ul>
<h2>2.2.1.18</h2>
Video talking about the new features in 2.2.1.18.  
https://youtu.be/EgHa7bJCV2w

<ul>
<li>
Fixed a bug that caused SA to crash when doing heat races.
</li>
<li>
Added color coded drop down for multi-class
</li>
<li>
Added the ability to create threads in Discord
</li>
</ul>

<h2>2.2.1.17</h2>
Ok I had a 4x, and found a issue with the live timing and discord messages.  I really, really hate putting out quick releases like this and I hope to take a break for a bit on updates.  
<ul>
<li>
Fixed a issue with live timings and discord messages not being correct.
</li>
</ul>
<h2>2.2.1.16</h2>
I hate to put out quick releases like this but found some bugs that could affect things so feel like they need to be fixed as quick as possible.
<ul>
<li>
Fixed some bugs around live timing that could occur.
</li>
<li>
Added 2 new options for the race overlay.  You can display the Speed and RPM on the overlay.  It's optional and can be turned on in SA Config/Overlay Options.  
</li>
</ul>
<h2>2.2.1.15</h2>
<ul>
<li>
Fixed a bug around Class Positions not updating correctly.
</li>
</ul>

<h2>2.2.1.14</h2>

**MERRY CHRISTMAS AND HAPPY NEW YEAR!**
<ul>
<li>
Ability to select a specific class in a multi-class session.

![image](https://user-images.githubusercontent.com/77160746/209228016-b2b9fd08-9bc8-433f-aa11-0b41d9f58bcc.png)

</li>
<li>
Bug fix for Exporting to Excel that would not allow you to copy/paste the data to another workbook.
</li>
<li>
Bug fix to try and capture errors when converting lap times from seconds to minutes.
</li>
<li>
Added scroll bars to the stint summary screen to help those with smaller displays than 1920x1080.
</li>
<li>
Various bug fixes
</li>
<li>
I have an option for some live timing to the grid/overlay while in a race.  The Gap to the Leader and Gap to Driver Ahead is now calculated.  This will not match iRacing F3 screen exactly.  iRacing does not provide live gap information so therefore it has to be calculated.  iRacing also doesn't provide information about the other cars speeds only the distance and time so to calculate the gap this is all calculated on the fly.  This is why most apps have trouble showing true F3 relatives.  Some are better than others and I make no claims that mine is better than any other app out there.  I've tweaked it to about as accurate as I can get it so if you feel this isn't accurate enough please use the regular timing that the app currently does as this data is provided straight from iRacing.

To turn it on go to SA Configuration/Grid Options. 

![image](https://user-images.githubusercontent.com/77160746/209227957-28c9964f-8eae-45c2-bc40-ebed07c8a9c8.png)


</li>
</ul>
<h2>2.2.1.13</h2>
<ul>
<li>
Fixed an error with clicking the header checkbox sometimes getting a error.  
</li>
</ul>
<h2>2.2.1.12</h2>
<ul>
<li>
Maybe a fix for the setup name sometimes showing INVALID LOADTYPE.  
</li>
<li>
Added a prompt to ask before closing the app.  This can be turned on in SA Configurations/Misc Options/User Interface.  This will ask you if you are sure you want to close SA before closing the app to keep you from accidently closing it.

![image](https://user-images.githubusercontent.com/77160746/198845976-a63a9c7d-9863-467e-a5cb-2273a77d729f.png)

![image](https://user-images.githubusercontent.com/77160746/198845994-1ccdbf83-2774-4614-80f8-ac722188a8ca.png)

</li>
</ul>

<h2>Version 2.2.1.11</h2>
<ul>
<li>
Fixed a sorting issue with the grid.
</li>
</ul>

<h2>Version 2.2.1.10</h2>
<ul>
<li>
Adjustments to fuel mileage.  New options under Options/SA Config/Overlay tab to add additional laps for fuel so you can cover those GWC. Please remember these values are used as reference only.  A lot of variables can come into play that can affect fuel mileage.  Always use your own judgement and risk vs reward when setting fuel.  Please let me know if you see any serious issues.  Timed races can be greatly affected by the leader.  If the leader speeds up the remaining laps can be affected.  If you lose the draft your fuel numbers will be affected.  So always error on the side of caution.  
</li>
<li>
Record the telemetry marker as a session event called a bookmark.  In iRacing you can map a button or keyboard mapping to Mark Event in Telemetry.  If you use this mapping it will record an entry in session events so you can review later and jump to it in the replay.
</li>
<li>
New Discord placeholder {TRACK_CONFIG_NAME} - to display the configuration
</li>
<li> 
Brute force the stoppage of duplicate Discord Message being sent.  
</li>
<li>
Added the ability to Export/Import Discord settings to a json file.  This does not save the messages but save the setup to allow you to easily switch between one discord server to another.  This is more useful to me as I test multiple servers and was having to key all the information in.  From the Discord Setup screen you can click File Import/Export to Import/Export the settings.  I am not looking to post to multiple Discord servers at once at this time or in the future.  
</li>
</ul>

<h2>Version 2.2.1.9</h2>
<ul>
<li>
Fixed a issue that I noticed in a hosted session where when the session moved from practice to qualify to warm-up to race that the grid did not clear correctly.
</li>
</ul>

<h2>Version 2.2.1.8</h2>
From now on the setup program will just be named StintAnalyzer_Setup.exe.  This is to make it easier to whitelist the program from your virus scanners.  Also hopefully this will help whitelist it was other virus scanning software. 
<ul>
<li>
Fixed an issue where if you ran the same exact lap time twice in a row it might not record that lap.
</li>
<li>
Although I've been working on better fuel calculations I wasn't really comfortable in releasing that quiet yet.  I did add options to add additional fuel for timed races and fixed length races that will go in this release.  It's under SA Configurations and the Overlay tab.  This amount will be added to the overlay to give you extra fuel.  I believe right now my fuel calcs are pretty conservative.  I released a beta version to a few people and got mixed results so need more time to work on it.  But I wanted to get the above bug fixed.  I hope to start logging more information in the lap data that will help me show how to calculate the fuel usage more accurately in a future release.
</li>
</ul>
<h2>Version 2.2.1.7</h2>
<ul>
<li>
Minor bug fixes
</li>
<li>
New Discord Message Feature: Send a Stint Summary Discord Message at the end of each Stint in either a Practice or Race or Both.  This option is off by default.  In the Discord Setup Screen you can turn this feature on by click Auto Send Stint Summary.  You can select to only send during a Practice session or Race session or Both.  Also you can select the Minimum Number of Laps before a message is sent.  The minimum number of laps must be greater than 0.  I recommend at least the number of your first Bucket.  There is a new Discord message called Stint Summary Message.  This can be customized and will handle some special Stint Summary Placeholders listed below and in the documentation.  

![image](https://user-images.githubusercontent.com/77160746/190839801-8206fccf-17e4-4e3c-bde6-be676d3a0b72.png)

This is what the default message looks like and can be customized.
![image](https://user-images.githubusercontent.com/77160746/190839737-1fad2c2c-242e-4434-8e92-b918312c6f70.png)

You can also right click on a stint and manually upload it to discord if setup.  This will not check to see what type of session it is or the minimum number of laps.  

![image](https://user-images.githubusercontent.com/77160746/190839856-c0c077fe-1395-4784-93af-a8862f746dc0.png)

To keep the message formatted correctly use the Discord Mark-up for Formatted Text which is the grave accent symbol next to the 1 key on most keyboards (see screen shot below).  Place 3 ``` symbols at the beginning and end of your message.  This will help keep things spaced correctly and neat.  Remember if you do not want something sent like tire data just edit the message and remove it. 

![image](https://user-images.githubusercontent.com/77160746/190840427-d7491c31-6a3c-48e6-80f1-eccaa2787255.png)

![image](https://user-images.githubusercontent.com/77160746/190840260-82aa17bd-9d56-4f91-8905-649a02bc4bdf.png)

![image](https://user-images.githubusercontent.com/77160746/190840346-1adea55f-b1a1-4a32-8b28-8cfb60974a16.png)


<b>Stint Summary Only Discord Placeholders</b>
{BUCKET#}  = Replace # with the Bucket Number you want   to send.  This will only work on the   string summary message.  Example   {BUCKET1} will show your lap average in bucket 1 {BUCKET2} will show your lap   average in {BUCKET2}.  The placeholder   will replaced with the heading of Bucket1 and the average lap time.  For example it would look like the   following:  3-Lap Avg    31.502.     There are 15 Buckets
{STINT}   = Stint Number
{STINT_FASTEST_LAP}   = Fastest Lap Number of the Stint
{STINT_FASTEST_LAPTIME}   = Fastest Lap Time for the Stint
{STINT_LAPS}   = Total number of laps for this stint
{STINT_SLOWEST_LAP}   = Slowest Lap Number of the Stint
{STINT_SLOWEST_LAPTIME}   = Slowest Lap Time for the Stint
{STINT_TIRE_DATA}   = Listing of the tire temps/wear (temps on top wear on bottom)
{STINT_TOTAL_TIME}   = Total Time of the Stint
</li>
</ul>
<h2>Version 2.2.1.6</h2>
<ul>
<li>
<h2><b>Important Discord Change</font></b></h2>
<br>
Discord made a change and now requires the Server Id along with the Client Id and Token.  On the Discord Setup Screen I added a new field called Server Id.  Your Bot may still be working but this change needs to be made.  

![image](https://user-images.githubusercontent.com/77160746/190282902-ac480d5c-32bd-45fb-aa92-5525a1973a3d.png)

To get this Server Id first you need developer mode for your Discord User Profile enabled.

To enable developer mode for your Discord User Profile click on the Gear Icon next to your name at the bottom left.
![image](https://user-images.githubusercontent.com/77160746/190282296-91dbe7f9-f5bb-4093-8699-8e98c70ee7c6.png)

Go to Advanced, and Turn On Developer Mode
![image](https://user-images.githubusercontent.com/77160746/190282436-7b4ec724-8638-4c4c-8b81-28a402fbb3f7.png)

Go back to the Discord Server and at the top left right click on the Server Name and a modal will open and let you copy the Server Id.  This will need to be pasted into the Discord Setup. 
![image](https://user-images.githubusercontent.com/77160746/190282780-067b1a8a-2385-4f1f-9209-9eaf9208460c.png)
</li>
</ul>
<h2>Version 2.2.1.5</h2>
<ul>
<li>
Added support for the new Porsche Misson.R Electric car.  The remaining fuel/battery should be calculated correctly now.  
</li>
<li>
Minor bug fixes around importing stints.  
</li>
</ul>
<h2>Version 2.2.1.4</h2>
<ul>
<li>
Added the ability to import a stint from the database.  Not sure why I missed this when I implemented saving the sessions to a database.  Click File/Import Stints from Database will open the Sessions window and allow you to select a previous session and then double click that session and it will bring up a list of stints.  Also renamed the Import Laps to Import Stints from Stint File.  The Stint File would be either the .json file or .stint file in Documents/StintAnalyzer.  The functionality is the same just seemed like Import Stints made more sense.  


![image](https://user-images.githubusercontent.com/77160746/188687313-40a02936-e6fe-44f5-825d-16eda7abfe74.png)
</li>
<li>
Made some improvements to saving stints.  Trying not to save empty stints if no laps have been turned.
</li>
</ul>
<h2>Version 2.2.1.3</h2>
<ul>
<li>
New Feature - Live Stint Comparison Overlay - This gives you the ability to set a stint as an active comparison stint.  The video below explains it.  But right click on a stint and go to Compare Stint / Set Compare Stint.  On the Overlay Options make sure and say Show Compare Overlay, Adjust it to where you want it and then lock it in.  This is covered in the video.  You can move the overlay around by dragging it.  Remember you can put it anywhere doesn't have to go over iRacing if you have 4 monitors for example you can move it to the 4th and run Full Screen Mode.  Start running laps and it will compare each lap you are running to the Compare Stint.  Once you have completed the same number of laps as the compare stint the comparison overlay will stop updating.  Also if someone is currently running you can compare to them while they are running as well.  You can even compare to someone that is running that has less laps than you but not sure how helpful that would be.  Please just watch the video and subscribe if you want more to see more videos and maybe some updated videos in the future. This feature was suggested by Damiano de Gennaro
<br>
<h3><a href="https://youtu.be/7iGbS6n7LUg">https://youtu.be/7iGbS6n7LUg</a></h3>
</li>
<li>
Moved a lot of the options from the Options Menu to the Stint Analyzer Configuration Screen.  I've been wanting to do this for a while and now most options have moved to the SA Configuration Screen just because it will help in the future.  
<br><br><b>The options that have moved.</b>
<br><br>
<ul>
<li>
Do Not Count Caution Laps - moved to the Grid Options Tab under Race Mode
</li>
<li>
Show Lap Times in Minutes - moved to the Grid Options Tab under Grid Display Options
</li>
<li>
Auto Export Session - moved to the Export Options Tab under Export Options
</li>
<li>
Export Lap Times in Minutes - moved to the Export Options Tab under Export Options
</li>
<li>
Speak New Stint - moved to the Sound Options Tab under Sounds Options
</li>
<li>
Speak New Lap Average - moved to the Sound Options Tab under Sounds Options
</li>
<li>
Speak Lap Average Time - same place just different order
</li>
<li>
Play Sound on New Stint - moved to the Sound Options Tab under Sounds Options
</li>
<li>
Play Sound on New Average - moved to the Sound Options Tab under Sounds Options
</li>
</li>
</ul>
</ul>
<h2>Version 2.2.1.2</h2>
<ul>
<li>
Added the Car Name and Car Class to the export stint option so that multi-class could slice and dice the information in excel/csv formats.
</li>
</ul>
<h2>Version 2.2.1.1</h2>
<ul>
<li>
Added the ability to save a .STO (iRacing setup file) with each stint.  Watch the video for explanation. <a href="https://youtu.be/KEyIJyM378E">https://youtu.be/KEyIJyM378E</a>
<br>
</li>
<li>
Minor bug fixes
</li>
</ul>
<h2>Version 2.2.1.0</h2>
<ul>
<li>
Added an option under Stint Analyzer Configuration/Grid Options there is now an option to highlight other drivers current stints. The default is off on this.  
  
![image](https://user-images.githubusercontent.com/77160746/181925256-6436ed98-6aaf-456b-80c0-a94d9b3d9619.png)

![image](https://user-images.githubusercontent.com/77160746/181925154-ad25b1b1-27de-4582-ae59-a53ce04599f0.png)
</li>
<li>
Minor bug fixes
</li>
</ul>

<h2>Version 2.2.0.9</h2>
Sorry hate putting out a quick release but it's probably better to just put it out and let the ones that haven't upgrade to get this version.
<ul>
<li>
Added an option under Stint Analyzer Configuration/Overlay Settings turn on/off a off-track indicator. What this does is when iRacing detects an off-track the racing overlay will turn red. This does not mean you will automatically get a 1x.  iRacing allows you to be off-track for a fraction of a second before it counts it as an incident. Also if you are off-track iRacing gives you time to get back on the track.  But after seeing the Spa mess I thought it would be interesting to know where the limits of the track are.  
</li>
<li>
Fixed a issue with users running windows scaling (zoom).
</li>
</ul>
<h2>Version 2.2.0.8</h2>
<ul>
<li>
Added an option under Stint Analyzer Configuration/Overlay Settings to flip the wind indicator direction so it shows the wind pointed towards the car
</li>
<li>
When exporting/auto exporting a session, it will now save the file as a .stint file instead of a .json file. This file is still a .json file but just named .stint. This will allow you to double click on a .stint file and auto open Stint Analyzer with the data for that session file.
</li>
</ul>
<h2>Version 2.2.0.6</h2>
Sorry for the quick releases but finding some small bugs here and there and don't want it to interfere with anyone's racing.
<ul>
<li>
Fixed a issue with the Running Lap Average not calculating correctly during a live event. 
</li>
<li>
Fixed a issue that could cause the program to display a error under certain conditions.
</li>
</ul>

<h2>Version 2.2.0.5</h2>
Couple of bug fixes
<ul>
<li>
Wind indicator in some cases was wrong, I believe this is fixed now.
</li>
<li>
Max Fuel Level was not being calculated correctly when using less than 100%
</li>
</ul>
<h2>Version 2.2.0.4</h2>
<ul>
<li>
Added a new wind indicator on the race overlay. This can be turned off in the Options/Stint Analyzer Configuration/Overlay Tab. The default is On.  

![image](https://user-images.githubusercontent.com/77160746/175593074-e5c7935e-13e1-493f-826f-145d6fa60719.png)
</li>
</ul>

<h2>Version 2.2.0.3</h2>
<ul>
<li>
Fixed a issue with driver names that have an apostrophe in them like O'Hara.  Hopefully there are no other special characters that might be causing issues. This was related to storing the session data into the Database.  
</li>
</ul>
<h2>Version 2.2.0.2</h2>

I've been chasing a bug with discord messages getting stuck in a loop and spamming the discord server. I still haven't been able to reproduce this bug. I don't know if it's fixed but tried to put in some precautions.  Also added a new Trace Mode in the Options SA Configuration to enable Trace Mode.  This will put our a log file to maybe help me figure out if it happens to you.  Only enable this is the Discord Messages seem to get in a loop with you and you want to help me diagnosis it.  I've tried everything I can think of to reproduce it and just haven't been able to come up with a rhyme or reason that it's happening. The log file will be placed in Documents/StintAnalyzer/Logs.  
<ul>
<li>
Added a new spotter mode. If you click the binoculars icon at the top, while in a session, this icon will turn green enabling spotter mode.  What this does is allow you to double click on a driver in the grid and the camera will automatically jump to that driver.  Clicking the binoculars again will change the color back to black meaning spotter mode is disabled.  If you need to see the stint summary screen while in spotter mode you can now right click on the stint and click View Stint.  

![image](https://user-images.githubusercontent.com/77160746/170885610-087fc06b-3ce3-40e8-a3a4-faa2cc13e8e6.png)

</li>
<li>
Fixed a bug when car numbers that start with 0 (ie 001) for example.  This affected the Session Events and switching the cameras to a driver. 
</li>
</ul>
<h2>Version 2.2.0.1</h2>
<b>As always if you have problems let me know, I try to help as much as I can.  With the summer months coming, I will have a little less time and not as responsive. The easiest way to ask a question is the Facebook Group. Then others might can jump in and help</b>
<a href="https://www.facebook.com/groups/440748074385914">https://www.facebook.com/groups/440748074385914</a>
<br><br>
<ul>
<li>
Updated to the .NET Framework 4.7.2. If your computer is up to date this should already be on your system. If not you can download it from Microsoft at the following link: <a href="https://dotnet.microsoft.com/en-us/download/dotnet-framework/net472">https://dotnet.microsoft.com/en-us/download/dotnet-framework/net472</a>
</li>
<li>
Updating to 4.7.2 should help with anyone using Windows DPI scaling (Windows zoom).  Also tweaked the app to try and make it more user friendly when using custom scaling settings.
</li>
<li>
Made a few changes to Discord Upload attachments. Although the Discord Bot has access to view all categories, it was listing the channels it dind't have access to.  Although it could not send attachment to these channels because it wasn't authorized. Changed this to only show Channels it has access to when sending an attachment.
</li>
<li>
Added a missing image file in the setup program that is used to test attachment uploads to the discord server
</li>
<li>
Added the option to allow you to change the sound device that the Text To Speech is going to. For to Options/Stint Analyzer Configuration/Sound Option.  Select the device and click save.  Then you can come back to this screen and hit the speaker button at the top to test.  You must save the setting before you can test. 

![image](https://user-images.githubusercontent.com/77160746/170796024-17c60c9a-2d2b-4a0b-a7f8-5a593f192ae6.png)
</li>
<li>
Added a new graph when comparing stints.  Fastest to Slowest.  This sorts the drivers laptimes from fastest to slowest and not by lap. 
</li>
<li>
Found a instance where the session might get stuck thinking it's a timed session. This is an attempt to fix that but not really sure what the cause is that is making that happen.
</li>
</ul>
<h2>Version 2.2.0.0</h2>

**First off, if you have problems with this version please let me know.  You can always down-grade back to 2.1.0.4.**

I've had several people testing this for a couple of weeks now, but you never know what problems might arise until you release it to the public. 

Another big release and milestone for Stint Analyzer.  Stint Analyzer will now save every session into a Database Table located on your local computer in Documents/StintAnalyzer/Database.  This will allow you to load past sessions easier and also allow for automatic loading data when viewing a replay.  This will allow you to use the Session Events from a past session as well and go through those as well.  If you have a replay of a official race session with SA up and it recorded the race as you advance from warm-up to qualifying, to race it will pull up each session automatically.  

**Note: I am not saving AI Sessions.  The reason is I have no way of uniquely identifying each AI session since the SessionId is 0 for all AI races.**

To accommodate this new feature a few things were changed.  From the File menu you now have Open Session which will Open a new grid and show you the last 30 days of SA data and allow you to double click on it to open a session from the Database.  You can change the data range if needed from this grid screen.

Also new on the File Menu is Import Session.  This will Import a session from a saved JSON file.  
And File Menu / Export Session which will save as a JSON file.

I have always tried to keep everything as backwards compatible as possible.  There could be some anomalies with opening older data. 
<ul>
<li>
All sessions are saved to a database now.  To open a previous session that has been ran with version 2.2.0.0 or later, click File/Open Session to see a list of sessions that have been saved to the database. This will default to the last 30 days to try and help with speed of loading the data.  You can change the data at the top of the form.  From the Open Sessions screen, you can double click on a session to open the session.  You also have the option of placing a check mark in a session and clicking the trash can icon to delete one or multiple sessions.  You can also right click on a single session and delete it.  

**Note: Open Session and Import Session will be disabled while iRacing is running. You can still import laps while iRacing is running, but not Open/Import a session.**

</li>
<li>
File Menu, Import/Export Sessions - Import Sessions will import a previous saved JSON session.  When you import this session it will be saved to the Database.  Export Sessions will save a session to JSON.  
</li>
<li>
If watching a replay as you advance through the different session types (Warm-up, Qualifying, Race) SA will load the correct data.
</li>
<li>
Session Events is it's own window now so you can minimize the main SA screen while looking at the Session Events.
</li>
<li>
Under Options Stint Analyzer Configuration you can now set the minimum number of laps a driver must complete before displaying on the grid.  0 means show all laps. This will help keep those 1 lap heros off the grid and less cluttered. This will only be during practice sessions and open qualifying sessions.  
</li>
<li>
Auto Save has been changed to Auto Export.  Since all data is being stored to a Database, Auto Save took on new meaning.  Auto Export will export the data to JSON automatically when the session changes and the application closes.  This is to help those that share their data between teammates.  If you previous had Auto Save enabled Auto Export will be enabled as well.  Also improved the saving of the data to only save if a lap had been ran to try and reduce the number of files being created.  Remember from time to time you might want to clean-up your Documents/StintAnalyzer.
</li>
<li>
New Advertisements are displayed at the top of the screen.  Currently the ads are for community influencers that provide free information.  If you click on the ad it will take you to either their website/discord. 
</li>
<li>
Added Strength of field is displayed at the bottom of the main grid
</li>
<li>
Added SessionId/SubSessionId at the bottom of the main grid, you can click on this SessionId after a session has completed and open the iRacing Results Web Page.
</li>
<li>
Changed some colors around on the race overlay to help a color blind friend out.  
</li>
<li>
Driver Profile - Right Click on any driver in the grid and and select Driver Profile and be taken to the iRacing Member Profile Web Page. Thanks Carl
</li>
<li>
Found some issues with international version of Windows.  Hopefully these are fixed.  Thanks Mike
</li>
<li>
Under Options Stint Analyzer Configuration under the Misc tab there is a new option called Debug Mode. If you are having issues you can enable this and if the application is getting some type of error it will display an error message box with an error code.  This is only in a few places in the application that seem to have problems.  Only run this is for some reason it's not logging laps.
</li>
</ul>

<h2>Version 2.1.0.4</h2>

First off I apologize for not getting this out sooner.  Some international users were experiencing SA not recording laps.  Thanks to Mike for notifying me of this and helping me work through the issues.  Hopefully this fixes it for all.

Reason for the delay is I have been working on a new version that I feel has some cool features but needs to more testing.  It's kind of hard to juggle different releases at a time.  
<ul>
<li>
Fix for some international users having issues.  If you are experiencing SA only recording 3 or 4 laps this will hopefully fix it for you.
</li>
</ul>
<h2>Version 2.1.0.3</h2>
<ul>
<li>
Fixed a issue with text to speech saying each session events.  This is something I put in for debugging purposes and forgot to take it out.  Sorry about that.
</li>
</ul>
<h2>Version 2.1.0.2</h2>
<ul>
<li>
On the Discord Setup screen you can click the show/hide Bot ClientId and Bot Token. Discord recently hid the Bot Token so if you did not keep a copy somewhere you have to reset the token.
</li>
</ul>
<h2>Version 2.1.0.1</h2>
<ul>
<li>
Fixed a issue with the race overlay not incrementing caution laps
</li>
</ul>
<h2>Version 2.1.0.0</h2>
This was a big enough change I decided to make this version 2.1.0.0.  Please if you have issues let me know. I've been testing this and had several others running test but it's hard to account for everyone's situations.  Please watch the videos below for more information on the new features.
<br><br>
<ul>
<li>
You can now view the main grid in a browser - meaning on another computer on your network, tablet, phone, or tv with a web browser. YouTube video on how to set this up can be found here: <a href="https://youtu.be/X_YUGZoPoWo">https://youtu.be/X_YUGZoPoWo</a><br>
</li>
<li>
Session Events - now SA will record events that happen through out the session. This will allow you to jump to this section in the replay by double clicking on an event. Events that are currently being recorded are each time a flag is displayed, when you receive an incident > 0, when you pit and when you start a new stint.  Watch the video here: <a href="https://youtu.be/Cluww2xbEuI">https://youtu.be/Cluww2xbEuI</a><br>
</li>
<li>
Some memory/speed improvements.
</li>
<br>
<b>Improvements to the overlays</b>
<li>
They can now be resized.  To resize a overlay unlock it first and then find the edge of the overlay and resize and move around. More information has been added to the race overlay and adjusted some so this might require you to resize it.
</li>
<li>
Added more information to the race overlay - C=Cautions, CL=Caution Laps, I=Incidents.  Add number of stops remaining.
</li>
<li>
Improved fuel usage some. I am a little conservative of fuel usage but always err on the side of caution
</li>
<li>
Improved the estimated number of laps on timed races.  When in a race the number of laps in based off the leader when in practice/offline it is based off your average laps.
</li>
</ul>


<h2>Version 2.0.0.62</h2>
<ul>
<li>
Sorry for the quick turn around but found a bug in saving the grid sizes and order if it was a new user who had never used SA.  This hopefully is fixed.
</li>
</ul>
<h2>Version 2.0.0.61</h2>
<ul>
<li>
Added the ability to re-arrange the order and resize any of the data grid columns.  SA will remember the resize and order of the columns when you start back up.  
</li>
<li>
Under Options/Stint Analyzer Configuration under the Misc Tab you can switch to what I call Classic UI.  This puts the normal windows border around the Stint Analyzer screen.  The reason for this is I had a user that drags the SA Screen to one side of his monitor to use Split Screen mode in Windows.  
</li>
<li>
Under Options/Stint Analyzer Configuration there is a new option to Speak Lap Averages.  This will tell you the lap average when the number of laps for a bucket is reached.
</li>
<li>
Fixed an issue when sorting the lap averages on the main grid
</li>
<li>
Other minor bug fixes
</li>
</ul>

<h2>Version 2.0.0.60</h2>
<ul>
<li>
Updated the Tire Comparison Screen with a new layout.  I have never liked this screen and I still don't like this screen but maybe it's a little better.  Under Options/Stint Analyzer Configuration/Misc Options you can select which layout you would like to use.  Check the checkbox to default to the Vertical Layout, uncheck the checkbox to select The Horizontal Layout (current layout).  It defaults to the Horizontal Layout.  You can also toggle the view you want on the Tire Comparison Screen to switch between the views.

![image](https://user-images.githubusercontent.com/77160746/156684632-c0bc6c86-6143-4f22-9255-315eeedb7e17.png)

The new layout looks like this.

![image](https://user-images.githubusercontent.com/77160746/156684813-98d2a7ea-9a6a-4880-91e5-ee4bdeded9b5.png)

</li>
</ul>

<h2>Version 2.0.0.59</h2>
<ul>
<li>
Added the ability to create an Optimized Stint.  How it works.  Select multiple stints and click the stop watch.  This will take all the selected stints and pick the best lap times to make an optimized stint.  If you select multiple drivers it will create an Optimized Stint for each driver.  An Optimized Stint will be designated with an Asterisk beside the driver name.  See image below

![image](https://user-images.githubusercontent.com/77160746/154186160-0d5a4f9e-f2c7-451a-b8d6-b65b280fd3c9.png)

</li>
<li>
The ability to remove a lap from the Stint Summary screen.  Double click on a Stint to go to the Stint Summary screen and then right click on the lap you want to remove and select Remove Lap  You can also restore removed laps by right clicking and select Restore All Laps.

![image](https://user-images.githubusercontent.com/77160746/154186564-0720fd8b-19e0-4215-906e-8380361cfdee.png)

</li>

<li>
Fix an issue at tracks like Knockhill where you can start from the garage in an offline session.  SA would not recognize that a new Stint would start when you would reset to the pit stall since it put you in the garage area.  If it's an Offline Session and you are on pit road and your speed is < 2mph it will start a new stint.   
</li>
</ul>

<h2>Version 2.0.0.58</h2>
Sorry for the quick update.
<br>
<br>
<ul>
<li>
Fixed a bug with the import laps not working correctly
</li>
</ul>

<h2>Version 2.0.0.57</h2>
<br>
<ul>
<li>
Fixed an issue with Offline Test Sessions sometimes counting the outlap.
</li>
<li>
Minor speed improvements
</li>
</ul>
<h2>Version 2.0.0.56</h2>
<br>
<br>
First I want to put out a statement about Stint Analyzer. 
<br><br>
<b>Stint Analyzer</b> does not send any of your data automatically anywhere without your knowledge.  I've had a couple of users ask if I store any data offline or "to the cloud" and as of now I do not. SA does make some calls to the web.  The first call is to check if there is a new version available. Other calls involve if you have Discord Integration setup. If so calls are made to your Discord Bot to post data to your Discord server. The other is if you use Google Integration. Again this is your setup and I or anyone else doesn't have access to it.  f you do ever kick a team member off your team I do recommend that you reset your Discord Bot Token and/or recreate you Google Sheets Credentials. If you are worried about setup data getting out you can turn this off in both Stint Analyzer and in your app.ini settings. 
<br><br>
irsdkLogSetup=1 ; Log the current setup to telemetry
<br><br>
<br>
<ul>
<li>
Fixed an error with the class leader in the discord message reporting the wrong class
</li>
<li>
Few other minor bug fixes.
</li>
</ul>

<h2>Version 2.0.0.55</h2>
<ul>
<li>
Updated the user interface.  
<br>
<br>
<a href="https://youtu.be/4HyT0nvnwD4">YouTube Video explaining User Interface Changes</a><br>
<br>
</li>
<li>
Added YouTube channel Stint Analyzer Playlist to the help menu
<br>
<br>
<a href="https://youtube.com/playlist?list=PLLpAgIryinSo6AfwFo7t95zvPNx-0ZTw9">YouTube Stint Analyzer Playlist</a><br><br>
</li>
<li>
Added SA Facebook Page to the help menu
<br>
<br>
<a href="https://www.facebook.com/groups/440748074385914">Facebook Page</a><br><br>
</li>
</ul>

<h2>Version 2.0.0.54</h2>
<ul>
<li>
Fixed a bug in the overlay that showed the last pit stop of any driver and not yourself.
</li>
<li>
Added Required and Optional Repair times to the overlay.  Had to increase the size of the overlay so you might need to adjust
</li>
<li>
Discord updates will now show laptimes in minutes if selected minutes for display
</li>
<li>
Fixed spelling issue with Discord Friend Finish message.
</li>
<li>
Rearranged information on the Stint Analyzer Configuration Screen. 
</li>
<li>
Google Sheets integration - you now have the ability to have live lapdata published to Google Sheets for yourself as you are running.  This will allow a spotter to monitor your laptimes, fuel usage, and tire data.  To learn more please watch this YouTube video for setup and implementation.
<br>
<br>
<a href="http://youtu.be/inf3ihBwtgM">YouTube Video explaining SA Google Sheet Setup</a><br>

</li>
</ul>


<h2>Version 2.0.0.53</h2>
<ul>
<li>
Made a change to the Stint Summary screen to make the selected tab standout some more to help my color blind friend


![image](https://user-images.githubusercontent.com/77160746/146615100-bfafbd62-13c9-4741-b3aa-4d2786201708.png)


</li>
</ul>

<h2>Version 2.0.0.52</h2>
Sorry for putting out two releases so close together, but had some time this weekend and since I did the Generate Spreadsheet option, I wanted to convert the CSV option to do a native Excel document for ease of use.  You still have the option to save as CSV but Excel is the default. Not even sure how many people use these features.
<ul>
<li>
Changed the option for Export to CSV to Export Selected and it will now default to an Excel Workbook but you can still change the file type to CSV.  Also change the Generate Spreadsheet button to say Generate Timing Workbook.  
</li>
<li>
Some small changes to the Discord setup screen, mostly around changing to a new Discord server
</li>
<li>
A few other small tweaks.
</li>
</ul>

<h2>Version 2.0.0.51</h2>
<ul>
<li>
Fixed an issue with the Setup Comparison Screen not showing Right Side Temps.
</li>
<li>
Added a warning on the File/Open and Clear Data buttons to warn you that the current data would be lost if continuing to give you a change to save the data.  
</li>
</ul>
<h2>Version 2.0.0.50</h2>
<ul>
<li>
When watching a replay no more Discord messages should be sent.
</li>
<li>
Re-arranged the Stint Summary Screen to have Tabs.  I have always hated this screen layout because it has so much information on the screen at once.  

![image](https://user-images.githubusercontent.com/77160746/137037239-748a1311-2e82-4457-a050-4c922461dc0a.png)

</li>
</ul>

<h2>Version 2.0.0.49</h2>

This might be the last update for a bit (I've said that before), I devoted a lot of time to this app and feel like it's at a pretty decent spot.  Not saying I'm quitting working on it, just that it's at the point that I wanted it at.  

Thank you to those who have donated to this project.  Thank you to Ashton Crowder for running Stint Analyzer on the side of his car.  Thank you to the guys at Crixus who have inspired some of the features you see and help with some of the bugs. 

I hope all the frequent updates didn't get on everyone's nerves but wanted to make sure you had the latest and greatest.  
<ul>
<li>
Fixed an issue at place like Michigan where you start on pit road and the first lap was not counting.
</li>
</ul>
<h2>Version 2.0.0.48</h2>
<ul>
<li>
Trying to add region support, so for example, if you live in a country that might decide to put lap times as 30,123 vs 30.123 you can override the region.  So if you are in Italy for example you can override it to be English(United States). This will change your numbers to be formatted in the United States Format.  

![image](https://user-images.githubusercontent.com/77160746/130299440-681da6b2-d952-4f96-8135-f4b603c0a74a.png)

</li>
<li>
Made a change to the Generate Spreadsheet option to treat numbers as number instead of strings.  This might also help teams transferring data from one country to another.
</li>
<li>
Bug fix to hopefully capture tire data at the end of the race when you exit the car.
</li>
<li>
Bug fix to try and fix it not adding new laps when watching a replay and advancing through the laps.
</li>
**Known bug at a place like Michigan were the cars grid on pit road and cross the start finish line it's not counting the first lap.  I haven't found a fix for this yet. **
</ul>

<h2>Version 2.0.0.47</h2>
<ul>
<li>
Fixed an issue with importing laps to a driver that wasn't in the current session
</li>
</ul>
<h2>Version 2.0.0.46</h2>
<ul>
<li>
Added the stint notes to the newly generated spreadsheet. If you add notes to a stint (right click on a stint and click add note or double click on a stint and click on the notes button to add notes.
</li>
<li>
Some bug fixes around the relative information.  Calculating a lap down driver is still a little clunky but a lot better.
</li>
</ul>
<h2>Version 2.0.0.45</h2>
<ul>
<li>
New feature to generate summary run down spreadsheet for multiple stints.  This spreadsheet is an Excel spreadsheet but you can import this into Google Sheets as well.  This will create a spreadsheet showing you: lap averages, fuel usage, tire information, and then a lap by lap run down.  It's up to you with what you do with the information.  I really think this is better as a practice tool because you get pretty consistent lap times vs race, but this allows you to slice and dice it however you want.  There is a couple of new options under Options/Stint Analyzer Configuration.  This allows you to customize the title at the top of the spreadsheet.  Also there is an option to allow after the creation of the spreadsheet to open the folder to make it quicker to go find.  

<h3>**Also of note, from time to time you might want to clean out your Documents/StintAnalyzer Folder if you have AutoSave on.  The data tends to build up</h3>

![image](https://user-images.githubusercontent.com/77160746/125172882-b9d97880-e181-11eb-8f92-30ce4e52fa75.png)
</li>
<li>
Some bug fixes to try and catch different errors.  Thank you Matt for working with me on those. I owe you big.
</li>
</ul>
<h2>Version 2.0.0.44</h2>
<ul>
<li>
Some bug fixes due to the addition of race mode.  Most notably updating last laptime with a -1.
</li>
</ul>
<h2>Version 2.0.0.43</h2>

<h3>I would like to consider this a Beta Release as it has some descent size changes. Please let me know if you have any issues. </h3>
<ul>
<li>
Race Mode - A couple of new options on the Stint Analyzer Configuration Screen for Race Mode.  This will allow you the option to sort by overall position and 
show the gap from the leader and/or the gap to the driver ahead.  I recommend clicking on options and selecting Show Only Current Stints during Race Sessions under options to reduce the 
amount of data that shows up during a race session. All are Defaulted to Off
</li>
<li> 
Added the ability to add notes to a stint. To do this Right-Click on a row and click Add Note.  Also if you double click on a row to pull up the stint summary there is a new button 
at the bottom for notes. This is just free text and please don't ask for a full blown text editor, I looked into it and it's not fun. There is also a new column called Notes in the grid. 
If it contains an asterisk (*) then a note exists otherwise a note doesn't exist.  This column can be turned on/off in the Stint Analyzer Configuration access from the file 
menu under options.  
</li>
<li>
Added new column Last Pit Stop.  This can be turned on and off in the Stint Analyzer Configuration like several columns and is only displayed in race mode. Default is Off
</li>
<li>
Bug: Fixed an issue with the RR Outside Tire Temp on the overlay showing the RF Outside Tire Temp.
</li>
<li>
Release notes on a new version will now open the GitHub Release notes page to keep from having to put these in multiple places.  
</li>
</ul>
<h2>Version 2.0.0.42</h2>
<ul>
<li>
Added 2 new graphs to the graphing a stint.  When on the graph screen there is a new radio button at the bottom to toggle between Total Time which is the total time 
for each lap accumlated over a run.  The other graph is a running average over a run. Just select a couple of stints and click Graph Selected. 
</li>
</ul>
<h2>Version 2.0.0.41</h2>
<ul>
<li>
Found a bug with importing a lap.  Hopefully this is fixed.
</li>
</ul>
<h2>Version 2.0.0.40</h2>
<ul>
<li>
Fixed an issue with importing laps.  It was importing the data but wasn't giving it a new Stint number so you aren't able to do a comparison on the imported stint.
</li>
</ul>
<h2>Version 2.0.0.39</h2>
<ul>
<li>
Minor Bug fixes. 
</li>
</ul>
<h2>Version 2.0.0.38</h2>
<ul>
<li>
If only viewing the current stint, the stint summary was pulling up the first stint.
</li>
<li>
New Overlay for Tire Data.  Under the Overlays menu you can turn this on/off.  Also have an option to make it transparent. Again just like the race overlay what transparent does 
is it allows you to move around the windows and get them positioned. Once you have the position set you will want to make them tranparent.  This allows you to click through them and 
allows them not to keep focus. Also added a Force Overlays Open/Close this will help you be able to position them easier I hope by forcing them open. What will happen after a pit stop
and the tire data is updated the tire overlay will display for x number of seconds.  The number of seconds can be configured in the Stint Analyzer Configuration screen.  
The default is 45 secs.  After which time it will disappear.  
</li>
</ul>
<h2>Version 2.0.0.37</h2>
<ul>
<li>
Car Setups were not being converted to US Unit of Measure in some cases. 
</li>
</ul>
<h2>Version 2.0.0.36</h2>
<ul>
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
</ul>
<h2>Version 2.0.0.35</h2>
<ul>
<li><b>New Feature - Compare 2 Setups</b><br> 
<a href="https://youtu.be/7-5PiIHM2Oc">Click to watch a YouTube Video explaining</a>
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
<h2>Version 2.0.0.33</h2>
<ul>
<li>Changed the graph to toggle whether to show the laptimes on the graph or not.  Also added the setup name if known to the graph legend. This will only be populated on new data.  
Opening a old SA Session will not display it.</li>
</ul>
<h2>Version 2.0.0.32</h2>
<ul>
<li>Added a couple of Links under the help menu.  There is now a link Stint Analyzer Facebook Page, you can take a survey, and also contact support. Hopefully this will 
help in communication.</li>
<li>Found a bug with the highlighting the 4th bucket on the fast lap average and fixed it.
</li>
<li>Found a bug with highlighting the current stint when sorted by a different column
</li>
<li>Added Text-To-Speech to say "That's your fastest lap" for the session.  This is only for your laps, not if someone else puts up a faster lap</li>
<li>Added Text-To-Speech to say "Fastest x Lap Average" when you run your fastest bucket average for the session. If it's your first lap it will just say "x Lap Average".
</li>
<br>
</ul>
<h2>Version 2.0.0.31</h2>
This might be the last update for a bit unless someone uncovers a bug that needs addressing.  I feel like it's at a pretty descent place at the moment and with this update I feel like this might check off a couple of requests that have been made.  
<br>
<ul>
<li>One of the most requested features was to allow for custom lap averages. This release will allow you to put up to 15 custom lap average buckets. 
If you make a bucket 0 it will not be shown. I set some custom values similar to what I have hardcoded now. But I can see that short tracks probably want to increase the lap 
count since you can run 10 laps pretty quickly.  To change this click on options and Stint Analyzer Configuration.  
</li>
<br>
<img style="width: auto; height: 50%; border:1px solid black;" src="https://cdn.discordapp.com/attachments/740205036084396044/827930152331771914/unknown.png"/>
<br>
<br>
<li>Also along the same lines is a running average. This will be an average of the last x laps. This can be adjusted on the same screen as above. If you make it 0 the column 
will be hidden. The default value is 10
</li>
<li>Since you can now create your own custom lap averages I changed the Say Lap Averages and Say New Stint to use Text-To-Speech. So that it can be any value
</li>
<li>Added a button to remove selected stints. You can click the checkbox on the grid and click Remove Selected Stints and the Stints will be removed. If you do this by 
accident you can click on options and Restore All Stints.
</li>
<li>Added 2 new Discord Placeholders called {TEAM_NAME} and {FRIEND_TEAM_NAME}.  If it is a team event {DRIVER_NAME} and {FRIEND_NAME} will be replaceed with Name - Team Name 
(ie: Ricky Thompson - Team Stint Analyzer)
</li>
<li>Some small tweaks to the overlay. Moved a few things around to hopefully make it a little easier to read.  Once you are under 5 laps to needing to pit the font changes to red.
</li>
</ul>
<h2>Version 2.0.0.30</h2>
<ul>
<li>Bug fix on Discord Messages not being set correctly if you clicked the reset discord message button.</li>
</ul>
<h2>Version 2.0.0.29</h2>
<ul>
<li>Minor bug fix no new functionality</li>
</ul>
<h2>Version 2.0.0.28</h2>
<ul>
<li>Updated the documentation to contain the latest information</li>
<li>Added a small overlay to show current stint information. This is not really meant as a streaming tool but some more basic information migth be added in the future. To 
access the overlay there is a new menu option called Overlay (original I know). There are currently 2 options, Show Overlay and Make Overlay Transparent. Show Overlay toggles whether it is 
shown or not.  Make Overlay Transparent might not do what you think.  If the Make Overlay Transparent is not checked, this allows you to move the overlay around on the screen by
clicking and dragging the window around. Once you have the position set you can then Make Overlay Transparent. Why is that important? This allows you to be able to click through
the overlay if you need to. Also iRacing needs to be the focus window after you get everything set. This will only work in Window mode in iRacing and will not work in full screen
mode like most overlays. The information on the overlay is Current Lap, Laps Remaining or Time, Last Pit Lap, Laps you have ran so far this stint and the current running average,
Best Lap This Stint and Time, and Fuel Remaining.  
</li>
<img style="width: auto; height: 50%; border:1px solid black;" src="https://cdn.discordapp.com/attachments/740205036084396044/817491776490700870/unknown.png" />
<li>
New Discord placeholder {SOF} to send the Strenth of Field. 
<br><br>
Reworked the Discord placeholders, here is a new complete list:
<table border="1">
<tr><td>{AIR_TEMP} = Air Temperature</td></tr>
<tr><td>{CAR_NAME} = Name iRacing supplies for the car name</td></tr>
<tr><td>{CAR_NUMBER} = Your car number</td></tr>
<tr><td>{CAUTIONS} = Number of Cautions during the race</td></tr>
<tr><td>{CURRENT_LAP} = Current Lap the leader is on</td></tr>
<tr><td>{FINISH_POSITION} = Race Finish Position</td></tr>
<tr><td>{DRIVER_NAME} = Your iRacing Name</td></tr>
<tr><td>{INCIDENTS} = The number of incidents you have gotten so far if team event it will show both the team and driver</td></tr>
<tr><td>{LEADER} = Current leader</td></tr>
<tr><td>{LINK} = Race result link to the iRacing Website</td></tr>
<tr><td>{POLE_WINNER} = Pole Winner from Qualifying Session</td></tr>
<tr><td>{POLE_WINNER_LAP_TIME} = Pole Winners Lap Time from Qualifying Session if they qualify.  If not, it will be -1</td></tr>
<tr><td>{POSITION} = Your current position</td></tr>
<tr><td>{QUALIFY_TIME} = Your Lap Time form Qualifying Session if you qualify.  If not, it will be -1</td></tr>
<tr><td>{RACE_LENGTH} = Total Laps or time</td></tr>
<tr><td>{RACE_REMAINING} = Laps or time remaining</td></tr>
<tr><td>{RACE_WINNER} = Race Winner</td></tr>
<tr><td>{RELATIVE_HUMIDITY} = Relative Humidity</td></tr>
<tr><td>{SESSION_TYPE} = Session Type (practice, offline test, warmup qualifying, race)</td></tr>
<tr><td>{SIM_TIME} = Track Time of Day</td></tr>
<tr><td>{SKIES} = Partly Cloud, Mostly Cloudy, Clear, Overcast</td></tr>
<tr><td>{SOF} = Strength of Field for the session</td></tr>
<tr><td>{START_POSITION} = Start position from Qualifying</td></tr>
<tr><td>{TRACK_NAME} = Name of the Track</td></tr>
<tr><td>{TRACK_STATE} = Track State Usage</td></tr>
<tr><td>{TRACK_TEMP} = Track Temperature</td></tr>
<tr><td>{WIND_DIRECTION} = The wind direction N, NE, E, SE, S, SW, W, NW</td></tr>
<tr><td>{WIND_SPEED} = Wind Speed</td></tr>
</table>
<br><br>
<table border="1">
<tr><td><strong>MultiClass</strong></td></tr>
<tr><td>{CLASS} = Class name</td></tr>
<tr><td>{CLASS_FINISH_POSITION}  = Class Finish Position</td></tr>
<tr><td>{CLASS_LEADER} = Current Class Leader</td></tr>
<tr><td>{CLASS_POLE_WINNER} = Class Pole Winner</td></tr>
<tr><td>{CLASS_POLE_WINNER_LAP_TIME} = Class Pole Winner Laptime</td></tr>
<tr><td>{CLASS_POSITION} = Class Current Position</td></tr>
<tr><td>{CLASS_RACE_WINNER} = Class Race Winner</td></tr>
<tr><td>{CLASS_START_POSITION} = Class Start Position</td></tr>
</table>
<br><br>
<table border="1">
<tr><td><strong>Friend</strong></td></tr>
<tr><td>{FRIEND_START_POSITION} = Friend Start Position</td></tr>
<tr><td>{FRIEND_QUALIFY_TIME} = Friend Qualifying Time</td></tr>
<tr><td>{FRIEND_CLASS_START_POSITION} = Friend Class Start Position</td></tr>
<tr><td>{FRIEND_CURRENT_POSITION} = Friend Current Position</td></tr>
<tr><td>{FRIEND_CLASS_CURRENT_POSITION} = Friend Class Current Position</td></tr>
<tr><td>{FRIEND_FINISH_POSITION} = Friend Finish Position</td></tr>
<tr><td>{FRIEND_CLASS_FINISH_POSITION} = Friend Class Finish Position</td></tr>
<tr><td>{FRIEND_NAME} = Friends Name</td></tr>
<tr><td>{FRIEND_CLASS} = Friends Class Name</td></tr>
<tr><td>{FRIEND_CAR_NAME} = Friends Car Name</td></tr>
</table>
</li>
</ul>
<h2>Version 2.0.0.26</h2>
<ul>
<li>More information added to the Stint Summary Screen.  Gave the ability to add Hot Tire Pressures to do some calculations on. The SDK doesn't give out hot pressures, so 
this gives you the ability to enter them manually.</li>
<li>Added Track State to the data and screens</li><br>
<img style="width: 75%; border:1px solid black;" src="https://cdn.discordapp.com/attachments/740205036084396044/817204467199246346/unknown.png" />
<li>New discord place holders {WEATHER} and {TRACK_STATE}</li>
</ul>
<h2>Version 2.0.0.25</h2>
<ul>
<li>
<p>Tire Temp/Wear Comparison - this will show the tire wear/temp for several stints. The setup name is also on the grid to the right.</p>
<img style="width: 75%; border:1px solid black;" src="https://cdn.discordapp.com/attachments/740205036084396044/814624685424771082/unknown.png" />
</li>
<li>
<p>Request from a VR User to have it say the Lap Average you are on. There are several wav files that you can replace in the programs installation folder. Under options you can select Say New Stint/Say New Lap Avg. If these are selected the Beep sound will not place. Its defaulted to off</p>
<p>SA_Beep.wav - is the sound made when a new lap average is posted <br>
SA_Beep2.wav - is the sound made when a new Stint is posted. <br>
LapXAvg.wav - Replace X with 3,5,7,10,15,20,25,30,35,45,50,75,100 is the spoken words X Lap Average <br>
NewStint.wav - will say Starting a new run</p>
</li>
</ul>
<h2>Version 2.0.0.24</h2>
<p>Wait what happened to 2.0.0.22 and 2.0.0.23? I fixed a couple of small bugs in the previous releases and had a couple of users testing it, when a winter storm hit and we could not go anywhere, so I went on a coding binge. This release will combine all versions. Also did a video of how to setup the Discord Integration.&nbsp;<strong><a href="https://youtu.be/s0u4cSkZcPo" rel="nofollow">https://youtu.be/s0u4cSkZcPo</a></strong>. If you are having issues some of the common problems are answered on the FAQ page.&nbsp;<strong><a href="https://github.com/stintanalyzer/stintanalyzer/wiki/FAQ">https://github.com/stintanalyzer/stintanalyzer/wiki/FAQ</a></strong></p>
<ul>
<li>Had an issue with the friends message where it kept adding Other Notables over and over again. Added a new Discord message called Discord Friend Heading and the default is Other notables: So if you customized any messages these might get reset</li>
<li>Found an issue with Metric/Imperial Units of Measure. Let me know if there are some values showing up incorrectly.</li>
<li>Added weather information to the top of the main screen. Also the Air Temp/Skies is tracked per lap and is shown on the Stint Summary and when Exporting the data to CSV.</li>
</ul>
<h2>Version 2.0.0.23</h2>
<ul>
<li>An attempt at Dark Mode, it's not perfect but a little lighter or darker on the eyes. Go to Options, Click Dark Mode.<br>
<img style="width: 75%; border:1px solid black;" src="https://cdn.discordapp.com/attachments/740205036084396044/813789373890822154/unknown.png" /></li>
<li>Fixed an issue with a sound file not existing in the installation program.</li>
<li>Fixed an issue with the checkbox on the grid not unselecting after a selection had been done. It should not toggle off after the action has been completed.</li>
<li><strong>Big Update</strong>&nbsp;thanks to my buddy Greg - you can now import laps from a previous session provided you have saved the session json. Another reason to use Options/Autosave. You can click File/Import Laps and it will open a File Browser Window. Normally these json files are stored in Documents/StintAnalzer. The file name is usually the track name and config, car, and a timestamp.json. Similar to this homestead_oval_stockcars fordmustang2019_2021-02-18 17.39.14.json. After you click File/Import Laps the browser will open asking which json file to open. You can then select the file and open. One thing to note, if the track is different than what you currently have open a warning message will be displayed. So if you are running laps at Bristol but try to open a Homestead file a warning message will display. Another note, if you try to import a stint to a driver that is currently running laps or SA thinks is running laps you will get a warning as well. If you try to import laps of a driver in your session this will stop their current stint while importing the new stint and create another stint. For example if Driver A is on track doing laps and you try to import laps from another session from Driver A his stint will stop during the import and a new stint will be started after the import is completed. I attempt to warn you of this but many variables come into play.<br /><strong>Video showing how it works:&nbsp;<a href="https://youtu.be/UZbggzYb-Dg" rel="nofollow">https://youtu.be/UZbggzYb-Dg</a></strong></li>
</ul>
<h2>Version 2.0.0.22</h2>
<ul>
<li>If Show Only My Stint was selected the beep was not playing</li>
<li>Maybe the pitting behind the start finish line bug is completely fixed now. This one has been a thorn in my side. If you pit behind the start finish line iRacing will count your outlap which really skews the averages. This one was just hard because you don't know where you are relative to the start finish line. Hopefully this squashes this bug for good. But I wouldn't bet on it.</li>
</ul>
<h2>Version 2.0.0.21</h2>
<ul>
<li>Added ability to remove a stint. To remove a stint right click on a line on the stint lap grid and click remove stint. If you accidently removed the wrong one you can click options and select restore all stints.</li>
<li>On the stint compare screen added a grid break between the drivers to make it a little easier to read.</li>
<li>Updated the website address on the Help menu</li>
</ul>
<h2>Version 2.0.0.20</h2>
<ul>
<li>Found a bug with Discord messages in a team event.</li>
</ul>
<h2>Version 2.0.0.19</h2>
<ul>
<li>Added the ability to display/export lap times in hh:mm:ss.mmm. Although my data mind does not like this because it makes it hard to manipulate the time in Excel I can see the usefulness. So I made two new options, one to display the time in minutes and one to export the time in minutes. This can be changed from the options menu and set. The Graph though I had to leave as seconds because the graph widget I'm using would not graph based on a time format. So at least for now it's staying as seconds. In Excel you might want to do a custom format to see extra decimal positions. The Custom format would be mm:ss.000</li>
</ul>
<p><img style="border:1px solid black;" src="https://cdn.discordapp.com/attachments/740205036084396044/817207959682547722/105073607-e4593d00-5a4c-11eb-90af-d583b3184e06.png" alt="image" /></p>
<ul>
<li>
<p>Fixed a bug with Graphs on Multiclass sessions. It would not display a graph when multiclass.</p>
</li>
<li>
<p>Add the ability to check GitHub when a new update is available. A new button will display at the bottom when a new version is available. It would be advised to close the application before trying to install a new one.</p>
</li>
</ul>
<p><img style="width: 75%; border:1px solid black;" src="https://cdn.discordapp.com/attachments/740205036084396044/817208061583556618/105073468-b8d65280-5a4c-11eb-8788-f62b84277d8b.png" alt="image" /></p>
<h2>Version 2.0.0.18</h2>
<ul>
<li>Hopefully finally fixed the bug if you are pitted behind the start finish line. For those that don't know, if you pit before the start finish line when you cross the line iRacing starts timing the lap and really skews the lap averages. So if you happen to get a pit stall before the start finish line I ignore the first lap time. If under green though and you don't get out of the car it will continue counting. But once you get out of the car it will stop counting that lap time. It was a tricky bug to catch.</li>
</ul>
<p>Also if you are interested you can change the&nbsp;<strong>core.ini</strong>&nbsp;file to select which pit stall you get.</p>
<h2>Version 2.0.0.17</h2>
<ul>
<li>
<p>Added options to play a sound at the start of a stint or when a new average has been calculated for the your car. This can be turned on and off from the options menu. You have the option of playing a sound at the start of a Stint and/or each time a new average has been calculated. The intent of this was to keep people from looking at the grid to see if a new average was calculated. This is turned off by default.</p>
</li>
<li>
<p>Big update for Discord Messaging for Multi-class and Friends. Discord will now show your friends positions as the race goes on. I had to rework the Discord Setup Screen as well.</p>
</li>
</ul>
<p><strong>NOTE: If you don't want any of these messages to be sent to your discord server you can blank them out and the message will not send.</strong></p>
<p>This is an attempt to giving more multi-class support in the discord messaging. Also a option which I wanted for a while to also put out friends that are in your race information with race updates and results. Several new discord placeholders were created for these options. Below is a complete list as of now:</p>
<p>{carName} = Name iRacing supplies for the car name <br>
{carNumber} = Your car number <br>
{cautions} = Number of Cautions during the race <br>
{currentLap} = Current Lap the leader is on <br>
{finishPosition} = Race Finish Position <br>
{driverName} = Your iRacing Name <br>
{incidents} = The number of incidents you have gotten so far if team event it will show both the team and driver <br>
{link} = Race result link to the iRacing Website <br>
{leader} = Current leader <br>
{poleWinner} = Pole Winner from Qualifying Session <br>
{poleWinnerLapTime} = Pole Winners Lap Time from Qualifying Session if they qualify. If not, it will be -1 <br>
{position} = Your current position <br>
{qualifyTime} = Your Lap Time form Qualifying Session if you qualify. If not, it will be -1 <br>
{raceLength} = Laps or time <br>
{raceRemaining} = Laps or time remaining <br>
{raceWinner} = Race Winner <br>
{sessionType} = Session Type (practice, offline test, warmup qualifying, race) <br>
{startPosition} = Start position from Qualifying <br>
{trackName} = Name of the Track</p>
<p>These are based on the class you entered the race. Notice I found a bug in the SDK in AI races do not appear to populate the class name only the class id number.</p>
<p><strong>MultiClass </strong><br>
{class} = Class name <br>
{classFinishPosition} = Class Finish Position <br>
{classLeader} = Current Class Leader <br>
{classPoleWinner} = Class Pole Winner <br>
{classPoleWinnerLapTime} = Class Pole Winner Laptime <br>
{classRaceWinner} = Class Race Winner <br>
{classStartPosition} = Class Start Position</p>
<p>These loop through all your friends and append to the end of the messages. </p>
<p><strong>Friend</strong><br>
{friendStartPosition} = Friend Start Position <br>
{friendQualifyTime} = Friend Qualifying Time <br>
{friendClassStartPosition} = Friend Class Start Position <br>
{friendCurrentPosition} = Friend Current Position <br>
{friendClassCurrentPosition} = Friend Class Current Position <br>
{friendFinishPosition} = Friend Finish Position <br>
{friendClassFinishPosition} = Friend Class Finish Position <br>
{friendName} = Friends Name <br>
{friendClass} = Friends Class Name <br>
{friendCar} = Friends Car Name</p>

<h2>Version 2.0.0.16</h2>
<ul>
<li>Added some support for multiclass races. Color coded the car numbers to match iRacing and added the car class. If you sort by car class it will sort by class first then driver second.<br>
<img style="width: 75%; border:1px solid black;" src="https://cdn.discordapp.com/attachments/740205036084396044/797195918867824650/unknown.png" /></li>
<li>Changed the sorting when clicking on the Average Lap Buckets. It will sort by the Bucket you click and then move to previous bucket if no time was in the bucket you selected.<br>
<img style="width: 75%; border:1px solid black;" src="https://cdn.discordapp.com/attachments/740205036084396044/817207829060255764/104061128-9ecf8100-51bd-11eb-9d4a-7f19dcc4582d.png" alt="image" /></li>
</ul>
<h2>Version 2.0.0.15 - INITIAL PUBLIC RELEASE</h2>
<ul>
<li>Cleaned up the green highlight of the current stint some. It's still delayed but will keep the current stint highlight until a lap is recorded for a new stint</li>
<li>Removed the Export All button as it was kind of redundant. You can click the checkbox at the top of the header of the grid to Select All and then click export selected.</li>
<li>Fixed a issue that could cause a error message when going from one session to another.</li>
</ul>
<h2>Version 2.0.0.14</h2>
<ul>
<li>Fixed issue with Min/Max settings for the player car getting erased sometimes</li>
<li>Highlight your current stint green to make it more visable. This is a little delayed, as I off load this processing not to consume too much of the CPU while calculating averages and highlight columns. It doesn't work exactly the way I would like so might re-visit it at a later time. For example as soon as the next stint starts the color gets removed and then added back. I would like for the color to stay there until a new row is inserted but might not be possible without some re-work.</li>
</ul>
<h2>Version 2.0.0.13</h2>
<ul>
<li>Minor bug fix with sending a text message from Discord Setup Screen</li>
<li>Fixed the Y axis of the line graph to show the value for each line.</li>
</ul>
<h2>Version 2.0.0.12</h2>
<ul>
<li>Fixed issue with Take Screenshoot button on the compare 2 stints screen.</li>
<li>Worked on improvements to the graph selections and zooming</li>
<li>Made some improvements to the compare 2 stints screen to have total time and total time difference</li>
</ul>
<h2>Version 2.0.0.11</h2>
<ul>
<li>Autosave will always save to Documents/StintAnalyzer if it exists. Otherwise it will go to your Documents folder. If it does not exist then it will not autosave.</li>
</ul>
<h2>Version 2.0.0.10</h2>
<ul>
<li>Attempts to fix a hard error that could happen.</li>
</ul>
<h2>Version 2.0.0.9</h2>
<ul>
<li>If was in a practice session before the real race session began SA wasn't resetting</li>
</ul>
<h2>Version 2.0.0.8</h2>
<ul>
<li>Added option to not count caution laps under race conditions</li>
<li>Adjusted when a stint is created. Must either perform a pit service or get out of the car. This was a pretty big change even though it might not seem like much.</li>
<li>Changed the Logo icon a bit, might not update automatically for those that already have it installed.</li>
</ul>
<h2>Version 2.0.0.7</h2>
<ul>
<li>Another attempt at fixing the bug where when pitted before the start finish line was sometimes counting the out lap</li>
<li>Added ability to zoom using mouse wheel</li>
<li>Added ability to left click and drag across the graph to select the laps to view. The graph will resize to show a more zoomed in view</li>
<li>Added Reset View button in case someone doesn't have a scroll wheel and wants to set back to normal view</li>
</ul>
<h2>Version 2.0.0.6</h2>
<ul>
<li>Fixed a issue with the compare not clearing the previous lap compares.</li>
</ul>
<h2>Version 2.0.0.5</h2>
<ul>
<li>Added option to only show my stints</li>
<li>Added option to only show current stints</li>
<li>Added option to only show current stints during a race</li>
<li>Re-arranged the top menu bar to have options seperated from the File Menu</li>
<li>Show the lap data in a grid on the summary screen.</li>
<li>Fixed a issue with remote cars speed. Since remote cars speed is calculated sometimes it would get a very high speed. Tried to smooth this out some.</li>
<li>Fixed a issue with remote cars showing fuel amounts. iRacing doesn't provide this information for remote cars and it was pulling the players car fuel amount</li>
<li>Fixed a issue that could cause the app to crash going from one session to another.</li>
</ul>
<h2>Version 2.0.0.4</h2>
<ul>
<li>Hopefully fixed a issue with closing the graph screen. Seems it was trying to close multiple times.</li>
</ul>
<h2>Version 2.0.0.3</h2>
<ul>
<li>Fixed missing icon</li>
</ul>
<h2>Version 2.0.0.2</h2>
<ul>
<li>Added a new screen to show the changes that have been made by version on first start up</li>
<li>Added your qualifying time as a discord message Placeholder called {qualifyTime}</li>
<li>Fixed a issue if same driver name in same race (Should only happen in AI races) the grid will show them differently.</li>
<li>Attempt to get last tire readings at the end of a race session since it does not return you to the pits if you just pull off the track. Getting the tire temps is pretty tough because you don't know when they actually change. Maybe if we ever get to re-use tires they will put this in the session string somehow but that's another story.</li>
<li>Updated the Icon with the new SA logo</li>
<li>Fixed some issues with the discord messages.</li>
<li>Auto updated the Discord messages with this new version since I can't seem to get Jeff to press the Reset Discord Messages to Default button</li>
<li>Error occurs sometimes when trying to update tire data. Put some more error checking around this. Tire Temps/Wear tries to update the last row of the LapData after the tire information changes. Since iRacing only updates after tires are changed it's tricky since cars can reset to the pits many times before completing a lap.</li>
<li>If Discord Bot Token or Bot Client Id is changed all fields become disabled on the Discord Setup Screen. You must save the data first before the app can reconnect to the Discord Server.</li>
<li>Tried to fix a issue that could cause the program to hang on exit.</li>
<li>Added a message when a file is uploaded to Discord to say who it is uploaded by. The name comes from iRacing and I may need to add a way to just populate the name when the application first starts.</li>
<li>Reworked some of the Discord Messages to get the position after qualifying, and also the pole winners lap times.</li>
</ul>