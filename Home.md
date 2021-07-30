Welcome to the Scratch-Profile-comments-API wiki!
Developers: [@Quantum-Codes](https://github.com/Quantum-Codes/)(on github) and [@Sid72020123](https://github.com/Sid72020123)(on github)


# API is almost complete.

# How to request API:
Be patient. This API might take 5 secs to load as it has to process much data before sending... and hosted on replit.
This is a REST API. Data is gathered by webscraping the Scratch site-api.
```python
import requests
res = requests.get("https://scratch-profile-comments.sid72020123.repl.co/comments/?username=Ankit_Anmol&page=1&limit=5") #gets first 5 comments of 1st page of user Ankit_Anmol's profile.
res = res.json() 
print(res)

```
Link: https://scratch-profile-comments.sid72020123.repl.co/comments/?username=:username&limit=:limit&page=:page
Responses: https://github.com/Quantum-Codes/Scratch-Profile-Comments/wiki/Responses (page 2 of wiki)
## The link has 3 arguements
### username
Mandatory. No default value. Input Scratch username
### limit 
Optional. Default value: all (gets all comments in the specified page)
### page
Optional. Default value: 1(searches in 1st page)

# NOTE THAT ANYTHING MAY CHANGE WITH OR WITHOUT ANY WARNING.
### to get some warnings, go here https://github.com/Quantum-Codes/Scratch-Profile-Comments/discussions/7
Recommended light usage only. Note that it's slow.


