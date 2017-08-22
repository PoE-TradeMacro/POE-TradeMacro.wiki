You only have to do this if you don't want to use the automatic cookie retrieval, this is optional.  
[Take a look at the FAQ.](https://github.com/POE-TradeMacro/POE-TradeMacro/wiki/FAQ)  
How to retrieve the user-agent and cookies to bypass poe.trades CloudFlare protection:

### Firefox

Go to [poe.trade](http://poe.trade) and open developer tools with `Ctrl + Shift + Q`, you may have to reload the page to see network information.

Copy the `__cfduid` and `cf_clearance` cookies (only the assigned values). Be careful, `cf_clearance` most likely consists of two or more parts seperated by a `-`, make sure to copy everything.

![cookies](http://imgur.com/6Nys1S1.png)

Copy the `User-Agent`.

![user-agent](http://imgur.com/UPadW6V.png)



### Chrome

Go to [poe.trade](http://poe.trade) and open developer tools with `F12`. Navigate to the `Network` tab. You may have to reload the page to see network information.

Copy the `User-Agent`, `__cfduid` and `cf_clearance` cookies (only the assigned values). Be careful, `cf_clearance` most likely consists of two or more parts seperated by a `-`, make sure to copy everything.

![cookies](http://imgur.com/Yftvb0a.png)