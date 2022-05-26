**Why are you making this free**<br>
Mainly because I don't want to feel obligated to make continual updates and bug fixes. I have a full time job and busy life already. I only get to race a few times a week so if I asked for a set price I would feel like I need to answer questions 24/7. If you like it you are more than welcome to make a donation like many have. You can make a donation via paypal to: [https://www.paypal.com/paypalme/ImRickyT](https://www.paypal.com/paypalme/ImRickyT)

**Where can I get the latest version**<br>
**[http://stintanalyzer.com](http://stintanalyzer.com)**

**I'm having trouble installing**<br>
Your virus scanner/firewall might be stopping you from being able to run or install Stint Analyzer. You might have to create an exception for the software to run. Since I'm just a small time 3rd party developer some virus scanners will detect this as suspicious software.  

**Using the Setup Compare Tool isn't working for me**<br>
First under Options make sure Save Setup in Stint Data is selected. Second if you have changed your app.ini file make sure irsdkLogSetup=1 is set to 1 for on. If it is off the setup will not be logged. Also you can not view other peoples setups only your own in a session. 

**Why does the lap average not highlight yellow immediately**<br>
I was trying not to use a lot of CPU processing power by updating it each time someone completes a lap so I schedule it to run every 10 or so seconds.

**How do I learn more about setting up Discord**<br>
Click on help / documentation it's explained in detail there. Also created a YouTube video to show how to set it up. [https://youtu.be/s0u4cSkZcPo](https://youtu.be/s0u4cSkZcPo)

**Will this post to other social media accounts**<br>
No, and there currently is no plans to do so.

**What is the Add Friend when I right click on a lap grid**<br>
Add friends serve two purposes, it will sort your friends to the top of the list to make them easier to find.  Also when using the Discord Status Messages it will add your friends that are in the same race to the Discord messages what position they are in.

**How do I get my data into Excel or Google Sheets**<br>
There are a couple of ways.  You can export the data to CSV format and open in both Excel and Google Sheets. Also you can double click on a Stint and go to the Stint Summary and highlight the lap times and press Ctrl-C to copy and Ctrl-V to paste into the spreadsheet software.

**Does any of the data get shared**<br>
Only to the people you share with manually by giving them screen shots, CSV data files, or the session JSON file. In the future this might be a feature but users would be able to Opt In or Out of using this feature.  The only call to the internet for this software is Discord Messaging, Google Sheets Integration and to check if a new version is available.

**The lap grid is cluttered can I do something about that**<br>
Under options you have several things you can do.  You can select show only my stints, show only current stints, or show only current stints in a race session.  

**Caution laps seem to skew the averages**<br>
Under options you can specify Do Not Count Caution Laps.  This will remove them.  Although it will start counting the next lap after green and you still may not be fully up to speed on the first lap but this will help.  When I developed this it was more for a practice tool.

**How do I setup the Discord Integration**<br>
If you click on Help/Documentation there are steps at the bottom of the documentation on how to setup the bot. Also I created this YouTube video to hopefully walk through the steps of setting it up.  
**https://youtu.be/s0u4cSkZcPo**

**How do other team members use the Discord Bot**<br>
Each member of the team will need the Client ID and the Token. They will put this information into the SA Discord Setup screen and enable all the options.

**Some of the Discord messages are annoying can I only have certain ones?**<br>
If you blank out the message, it will not send a message.  You can customize the messages to better suit your team. You can add your Twitch, YouTube, or Facebook, and/or Twitter url to the messages or reword them to make more sense for you.  I do have some canned phrases like converting laps to timed races ect.  

**A driver left our team and Stint Analyzer is still sending messages**<br>
If a driver leaves the team and you want the messages from this team member to stop, you will need to regenerate the Bot Token. Go to **https://discord.com/developers/applications/** and go to the Bot tab and under token click Regenerate.  Then you will need to copy this new Token and paste it into the SA Discord Setup Bot Token Field.  

**Sound volume for SA loud/quiet or select another sound device**<br>
With Stint Analyzer open, on the taskbar right click on your sound speaker and select Open Sound Settings. Go down to the bottom where it says Advanced sound options and click App Volume and Device Preferences. Scroll down until you find Stint Analyzer. Here you can adjust the volume and which device the sounds play on. You might have to go into Stint Analyzer Configuration and click the Test Sound button at the top to make it show up because windows might want it to play a sound before it will pick it up. 

If this does not work for you, you might be able to try this <br>
You can also press the Win+Ctrl+N keys to directly open Narrator settings.
![image](https://user-images.githubusercontent.com/77160746/170491549-59eecc27-dd93-42f2-a182-0cc814cbda1a.png)
  
**I am getting an error similar to the one below when starting Stint Analyzer.**<br>
`System.Configuration.ConfigurationErrorsException: '.', hexadecimal value 0x00, is an invalid character. Line 12, position 1. (C:\Users\< username >\AppData\Local\Crixus_-_A_fictional_soft\StintAnalyzer.exe_Url_0ea5j2reaqqnidd1gcin12lnwfytqdzy\2.2.0.0\user.config** line 12)`
<br><br>
This means that your configuration file is corrupt. Delete the file listed in the error message. On your PC the directory structure will be different than the one below so make sure and go to the one listed and Delete the user.config file. <br>
`C:\Users\<username>\AppData\Local\Crixus_-_A_fictional_soft\StintAnalyzer.exe_Url_0ea5j2reaqqnidd1gcin12lnwfytqdzy\x.x.x.x\user.config`

**How do I use a custom Discord emoji**<br>
You need the emoji Id.  To get the emoji Id, in the message box type \:emoji_shortcut: and it will return the id that will look something like <:emoji_shortcut:999999999>. The short cut can be gotten by clicking on the emoji button and then hovering over the emoji.  At the bottom it will display the shortcut name.  

**I use Windows DPI Scaling (zoom) and the application fonts are too big what can I do**<br>
Right click on the Stint Analyzer Icon and click properties.  Click Change high DPI Settings.  The check the 2 checkboxes in the screen shot.<br>
![image](https://user-images.githubusercontent.com/77160746/169743131-e56d0a27-e7bf-4dc3-91d5-e25c29f36f17.png)


