# Intro

We all like to sprite items. Some people would love to see their items come to life! 
Making a butt-ton of XMLs for server coders like me can get annoying. So we sometimes just say no to ideas if the spriter cannot make XMLs. Well, fear not! For I am here to help you create some of your items! 

Check this out. XML introduction by W3Schools.com Its a pretty great place to learn things! I suggest you take a look and read the intro to Xmls here https://www.w3schools.com/xml/xml_whatis.asp

For this i suggest NotePad++ 
https://notepad-plus-plus.org/

After that come on back and we can get started!

## Getting Started

Welcome back! did you actually read the link? Probably not. But if you did read it, here's a medal 🥇 

Lets get started!

**Object**

When creating an item xml you always start off with object

<Object>

Next we add the Object Type! This can be a random combo of numbers and letters

type="0xba3"

That's what an object type looks like. I don't know if a bunch of tutorials teach this but do NOT put it super high for your items. The server wont load it fast enough and cause it to be an Art tile in the main screen! Making things lag out when you use it in game. Object types that work, that i have found are

type="0x400a" Up to type="0x500a"
and type="0x400" Up to type="0x460" 

Now after you choose a snazzy combo of numbers for the object put it like this!

<Object type="0x400a">

