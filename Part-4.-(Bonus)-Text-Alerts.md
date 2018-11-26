<img width="250" alt="chiptriggers" align="left" src="https://cloud.githubusercontent.com/assets/10930201/17817725/805ebc84-6605-11e6-8249-b856d31bed01.png">If you want a text or email alert every time someone's device leaves or arrives, you can easily set it up inside of Initial State!

We are going to follow the Trigger notification setup process outlined at [here](https://support.initialstate.com/hc/en-us/articles/360002992631-Getting-Started-with-Triggers-Step-By-Step-Test-?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20CHIP%20-%20%5BSU%5D%20-%20Trigger%20Support).

Just click on the shelf icon (in the top tray to the left of the Initial State logo) if it's not already open, and click on "settings" beneath your "Who's Home?" bucket name. Click on the "Triggers" tab in the settings menu. 

You'll want to set up your triggers like mine on the left. Select the data stream to trigger on (you can use the drop-down list to select from existing streams once a data bucket has loaded or you can type in the stream name/key manually; *note Safari does not support HTML5 dropdown lists). In my example screenshot, I selected both "Rachel" and "Josh".

Select the conditional operator, in this case '=', and set it equal to either present (which I symbolized with the emoji 🏡 , aka "house_with_garden") or whatever you used for not present.

Click the '+' button to add the Trigger condition and choose either email or SMS. Click the '+' button to add the action. You'll need to input any verification code if adding a new phone number or email to complete setup. Click done to return to the main screen.

Your trigger is now live and will fire when the condition is met!

I set mine up to text me whenever someone was present:

<p align="center"><img src="https://cloud.githubusercontent.com/assets/10930201/17818079/7ed16572-6607-11e6-8429-de184a34d75f.PNG" width="250"></p>

[<< Part 3: Run the Script from Boot](Part-3.-Run-the-Script-from-Boot)

