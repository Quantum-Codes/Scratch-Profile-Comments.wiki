# Responses

## Success response: 
Link: https://scratch-profile-comments.sid72020123.repl.co/comments/?username=Ankit_Anmol&limit=5 (page is optiinal)
```
[
  {
    "CommentID": 152569140, 
    "Content": "Did you leave Scratch?", 
    "IsParent": false, 
    "Replies": [], 
    "Time": "2021-07-10T05:30:35Z", 
    "Username": "MahiCaty"
  }, 
  {
    "CommentID": 152289136, 
    "Content": "sadge. i appealed", 
    "IsParent": true, 
    "Replies": [
      {
        "comment": "@-Crowbar- the ST will only unban if the person who got banned will appeal, not anyone else.", 
        "id": 152569140, 
        "timestamp": "2021-07-10T05:30:35Z", 
        "username": "Chiroyce"
      }
    ], 
    "Time": "2021-07-10T05:30:35Z", 
    "Username": "-Crowbar-"
  }, 
  {
    "CommentID": 152188901, 
    "Content": "Hello!", 
    "IsParent": false, 
    "Replies": [], 
    "Time": "2021-07-10T05:30:35Z", 
    "Username": "dat012"
  }, 
  {
    "CommentID": 151002519, 
    "Content": "I sent an appeal! Hope you will get unbanned soon :D", 
    "IsParent": true, 
    "Replies": [
      {
        "comment": "@GR8-Kings the ST will only unban if the person who got banned will appeal, not anyone else.", 
        "id": 152569140, 
        "timestamp": "2021-07-10T05:30:35Z", 
        "username": "Chiroyce"
      }
    ], 
    "Time": "2021-07-10T05:30:35Z", 
    "Username": "GR8-Kings"
  }, 
  {
    "CommentID": 150933875, 
    "Content": "Scratch sucks  I quit\n\n\nScratch sucks I quit", 
    "IsParent": false, 
    "Replies": [], 
    "Time": "2021-07-10T05:30:35Z", 
    "Username": "bigfisher_animator"
  }
]
```
## Error response:
### common error
Links:
1. https://scratch-profile-comments.sid72020123.repl.co/comments/?username=Ankit_Anmol&page=10282929 (page doesn't exist)
2. https://scratch-profile-comments.sid72020123.repl.co/comments/?username=@skwkwj (user doesn't exist)

```
{
  "error": "page doesn't exist"
}
```
### username error
Link: https://scratch-profile-comments.sid72020123.repl.co/comments/ (no user specified)
```
{
  "error": "username arguement is mandatory"
}
```
### limit error
Link: https://scratch-profile-comments.sid72020123.repl.co/comments/?username=Ankit_Anmol&limit=1000000 (comments doesn't exist)
```
{"Error": "Limit too high!"}
```