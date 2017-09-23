# Welcome to the AlexaSkills

## Facebook Group Reader
I created this skill for my 86 year old Grandma loved to use facebook to keep up with what the grandchildren and great grandchildren were up to.  However, a small stroke took her sight and she can no longer see well enough to use her ipad.   I created this skill so she can ask her Amazon dot to read our family group's feed. 

## How to use Facebook Group Reader
To use this skill you must link your facebook account.  Link your account in the Alexa Skills mobile app. 

Then you must configure which facebook group you wish Alexa to read.  In order for this to work you need to be admin of the facebook group. I created a special group for my family and made everyone in it admin.  Not ideal but we are limited by the facebook API.

To configure the Facebook group  please say the following to Alexa:

"Alexa ask Facebook Group to Configure Group"

This will prompt Alexa to read the names of your facebook groups and assign a number them.  Remember the number, you will need it to say the next command.

"Alexa ask Facebook Group to set group number <<number from previous command>>"

Now you area all set.

Just ask Alexa

"Alexa ask Facebook Group to read"

To change the group just re-day the Configure Group commands.

Alexa will remember the last group you configured.  You only have to configure group once and it will remember.  I did this say my Grandma only has to remember to say, "Alexa as Facebook Group to Read"

## Terms of Use
This is a use at your own risk skill.  I built it for my grandma but am making it available generally.  

## Privacy Policy
* This skill saves the facebook group id which is visible in the browser URL. So it is a publicly visible ID.  This id is saved in the Alexa Skill SDK dynamoDB.  
* This skill does not capture or save any personal information. 
* If you do not wish to use the skill anymore simply unlink your account in the Alexa Skills app
