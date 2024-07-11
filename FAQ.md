## I am getting an error similar to the one below when starting Stint Analyzer.
`System.Configuration.ConfigurationErrorsException: '.', hexadecimal value 0x00, is an invalid character. Line 12, position 1. (C:\Users\< username >\AppData\Local\Crixus_-_A_fictional_soft\StintAnalyzer.exe_Url_0ea5j2reaqqnidd1gcin12lnwfytqdzy\2.2.0.0\user.config** line 12)`
<br><br>
This means that your configuration file is corrupt. Delete the file listed in the error message. On your PC the directory structure will be different than the one below so make sure and go to the one listed and Delete the user.config file. <br>
`C:\Users\<username>\AppData\Local\Crixus_-_A_fictional_soft\StintAnalyzer.exe_Url_0ea5j2reaqqnidd1gcin12lnwfytqdzy\x.x.x.x\user.config`
To get to the folder in Windows Explorer you can type the following in the address bar: %localappdata%/Crixus_-_A_fictional_soft

Click the image below to see a YouTube video to show you how to fix.

[![How to fix Video](http://img.youtube.com/vi/U91ALpMEiDQ/0.jpg)](https://www.youtube.com/watch?v=U91ALpMEiDQ "Video Title")

## Why are you making this free
Mainly because I don't want to feel obligated to make continual updates and bug fixes. I have a full time job and busy life already. I only get to race a few times a week so if I asked for a set price I would feel like I need to answer questions 24/7. If you like it you are more than welcome to make a donation like many have. You can make a donation via paypal to: [https://www.paypal.com/paypalme/ImRickyT](https://www.paypal.com/paypalme/ImRickyT)

## Where can I get the latest version
**[http://stintanalyzer.com](http://stintanalyzer.com)**

## I'm having trouble installing
Your virus scanner/firewall might be stopping you from being able to run or install Stint Analyzer. You might have to create an exception for the software to run. Since I'm just a small time 3rd party developer some virus scanners will detect this as suspicious software.  

## Using the Setup Compare Tool isn't working for me
First under Options/Stint Analyzer Configuration/Export Tab make sure you have Save a soft copy of the setup for each Stint for comparison selected. Second if you have changed your app.ini file make sure irsdkLogSetup=1 is set to 1 for on. If it is off the setup will not be logged. Also you can not view other peoples setups only your own in a session. 

## Why does the lap average not highlight yellow immediately
I was trying not to use a lot of CPU processing power by updating it each time someone completes a lap so I schedule it to run every 10 or so seconds.

## How do I learn more about setting up Discord
Click on help / documentation it's explained in detail there. Also created a YouTube video to show how to set it up. [https://youtu.be/FKjKgpDaWy4](https://youtu.be/FKjKgpDaWy4)

## How do other team members use the Discord Bot
Each member of the team will need the Client ID and the Token. They will put this information into the SA Discord Setup screen and enable all the options.

## Some of the Discord messages are annoying can I only have certain ones?
If you blank out the message, it will not send a message.  You can customize the messages to better suit your team. You can add your Twitch, YouTube, or Facebook, and/or Twitter url to the messages or reword them to make more sense for you.  I do have some canned phrases like converting laps to timed races ect.  

## Will this post to other social media accounts
No, and there currently is no plans to do so.

## What is the Add Friend when I right click on a stint
Add friends serve two purposes, it will sort your friends to the top of the list to make them easier to find.  Also when using the Discord Status Messages it will add your friends that are in the same race to the Discord messages what position they are in.

## How do I get my data into Excel or Google Sheets
There are a couple of ways.  You can export the data to CSV format and open in both Excel and Google Sheets. Also you can double click on a Stint and go to the Stint Summary and highlight the lap times and press Ctrl-C to copy and Ctrl-V to paste into the spreadsheet software.

## Does any of the data get shared
Only to the people you share with manually by giving them screen shots, CSV data files, or the session JSON file. In the future this might be a feature but users would be able to Opt In or Out of using this feature.  The only call to the internet for this software is Discord Messaging, Google Sheets Integration and to check if a new version is available.

## The lap grid is cluttered can I do something about that
Under options you have several things you can do.  You can select show only my stints, show only current stints, or show only current stints in a race session.  

## Caution laps seem to skew the averages
Under options you can specify Do Not Count Caution Laps.  This will remove them.  Although it will start counting the next lap after green and you still may not be fully up to speed on the first lap but this will help.  When I developed this it was more for a practice tool.

## A driver left our team and Stint Analyzer is still sending messages
If a driver leaves the team and you want the messages from this team member to stop, you will need to regenerate the Bot Token. Go to **https://discord.com/developers/applications/** and go to the Bot tab and under token click Regenerate.  Then you will need to copy this new Token and paste it into the SA Discord Setup Bot Token Field.  

## Sound volume for SA loud/quiet or select another sound device
With Stint Analyzer open, on the taskbar right click on your sound speaker and select Open Sound Settings. Go down to the bottom where it says Advanced sound options and click App Volume and Device Preferences. Scroll down until you find Stint Analyzer. Here you can adjust the volume and which device the sounds play on. You might have to go into Stint Analyzer Configuration and click the Test Sound button at the top to make it show up because windows might want it to play a sound before it will pick it up. Also under Options/Stint Analyzer Configuration/Sound Options you can select the text to speech device.
  
## How do I use a custom Discord emoji
You need the emoji Id.  To get the emoji Id, in the message box type \:emoji_shortcut: and it will return the id that will look something like <:emoji_shortcut:999999999>. The short cut can be gotten by clicking on the emoji button and then hovering over the emoji.  At the bottom it will display the shortcut name.  

## I use Windows DPI Scaling (zoom) and the application fonts are too big what can I do
Right click on the Stint Analyzer Icon and click properties.  Click Change high DPI Settings.  The check the 2 checkboxes in the screen shot.<br>
![image](https://user-images.githubusercontent.com/77160746/169743131-e56d0a27-e7bf-4dc3-91d5-e25c29f36f17.png)

## Sometimes I get weird fuel or tire data.
So far I haven't been able to figure this out. I know it's annoying, I'm not sure if iRacing is returning the wrong information or if I have a bug somewhere causing the information to become wrong. In the latest version (2.2.1.19) I have put some things in to try and fix this but since I haven't been able to reproduce it, I can't figure out what is really going on.  