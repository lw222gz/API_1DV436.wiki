## Problems that I encountered during this assignment.

* **Asynchronous calls:**

Since I've never worked with an API before I learned the hard way how difficult it may be to work with asynchronous calls. Example is if I wanted to set some values that I would get from the API, but the values could be undefined when I wanted to use them later on in the code due to that the values hadn't been set yet, but my code has still moved passed that point where they get their values. 

After time I started to get used to it but there is still one place where I am not satisfied how I solved it. It works but it's some real ugly code. Ill be thinking of another solutions until the deadline but after spending quite some time trying different things I gave up for now.

* **Returning to javascript:**

It wasn't really a major problem but I did some stupid mistakes here and there, example forgetting to link in a script or I had to look up common syntax since i forgot some. Last time I worked with javascript was about 8 months ago and I have never felt as good in javascript as I have in C#. Why I decided I why I would not use java you might ask? Well I have never made a page in Java before and since I also need to get started with a project in my other course I really just wanted to get this done with asap.

* **Getting started to work with APIs:**

At first I felt really confused and didn't have a clue what I was doing or what I was supposed to do. But after some guidelines and discussions it got easier. When I first got up my google map I couldn't believe how easy it was. Maybe I was just overthinking things or I just didn't google right but when I started to get the idea of how API calls worked and it's syntax it was easier to look things up as well as do progress. 

Still quite hard assignment tho, considering time spent and how little code it actually turned out to be. 


* **Code issues:**

I didn't really have many issues per say, mostly it was just bugg's with the asynchronous calls and I had to move around code or make some timeouts. 

The only issue I really think is worth bringing up is on line 43 in MailHandler.js where I use a timer to make sure that the labelMails array had a value before I started to place out the map markers. I tried several different possible solutions:
* looped all the labelMails arrays to see if they where NOT undefined, it did not work.
* looped all the labelMails arrays to see if their length where higher than 0, it did not work. I ended up in an infinite loop.
* gave the labelMails array a boolean that was set when it was created and then I would see if that bool was true in all arrays, it did not work.
The ugly solution I did at first just to try functionality is still there and I don't like it as I stated earlier. I will be trying other solutions i might think of before the deadline but for now I gave up on it. So I've decided to keep that ugly code unless I don't come up with something else because at the end of the day it works.