# Chatapp 
### -An API that can be integrated in any app to automate the task for answering FAQ's for any organisation.
**Features-**
+ Gives simple functionality to  train the bot to give replies for questions posed by users.
+ Organisations can train the bot with data sets that is relevant to their context.
+ Contains possible integrations mentioned throughout the code in form of comments for ease of use.

***
 
## Aim:
To create a personalised bot for each organisation that can be integrated to handle unknown queries elegantly providing best possible solution and often if not found a humanoid one to keep the user engaged.
ex-Slack Bot

***

# Usage:
+ Install dependencies mentioned in requirements.txt.
+ To train bot open customTrainer.py:
    There you can either run the code that is commented if you do not have your data set apart from you FAQ's
    or create a custom one by modifying the code of customTrainer.py.
+ Now run the file server.py  after closing customTrainer.py
+ You can test it using chatFormNew.html present inside the templates folder which sends an ajax request to the    local server.
+ To host the app online (For heroku users):
    -run init.sh
+ To test your app you can do so using the chatForm.html by changing the address where it sends the ajax request to the location where your app is hosted.
+ To make this more secure you might want to exchange auth tokens as an input parameter which can be added later.    
    

