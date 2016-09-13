### Setting up API services

First of all you should create A API Services through google.
first go to [API Console](https://console.developers.google.com)


When you see allot of colums select the colum Google Maps Javascript Api. 

![](http://appworks.nl/wp-content/uploads/2016/03/google-api-console.jpg)

 go to Dashboard Tab and press on google maps JavaScript API Enable.

![](http://docs.aws.amazon.com/mobile-hub/latest/developerguide/images/google_enable_api.png)

 After That go to credentials Tab and select Create credentials ----> API Key.

![](http://www.daimto.com/wp-content/uploads/2015/08/CreateAPIKey.png)


 When the API Key has been Created.
 Copy the Key and press the button close.

![](https://1.bp.blogspot.com/-adP4dNGRpKk/V3lTxu2f-GI/AAAAAAAAEE8/pkHfCKdsvQg0Wr19V_XQcFEo3r7NzGzDACLcB/s1600/apikey.png)


 alright after the Services has been setup we need to edit some configs.

Download or clone the https://github.com/maierfelix/POGOserver/tree/api 
when you have the files place them into You're Xamp/Htdocs. should be located C:\Program Files\Xamp\Htdocs.

### Edit the configs 

first open up the POGOserver/cfg.js i Preffer with Notepad ++ and scrol down when you see.

  // Google maps api key
  GMAPS_KEY: "AIzaSyDF9rkP8lhcddBtvH9gVFzjnNo13WtmJIM", replace this API Ket with You're API Key.
  
  And press save.

than open up into API/js/init.js and search for

  loadScriptDefered("http://maps.google.com/maps/api/js?key=" + CFG.GMAPS.API_KEY);
  loadScriptDefered("js/gmaps.js");
  loadScriptDefered("js/ajax.js");
  loadScriptDefered("js/main.js");

you need to place You're Api KEY Behind /maps/api/js?key=.

example 
  loadScriptDefered("http://maps.google.com/maps/api/js?key=Place here You're Api Key" + CFG.GMAPS.API_KEY);
  
  And press save.

When evreything has been edited, go to You're internet Browser and go to localhost.

![](https://cdn.discordapp.com/attachments/216235545393627136/224472383208030210/unknown.png)

Login with root and leave You're password empty and click login.

![](https://images-2.discordapp.net/.eJwFwQEKwyAMAMC_-ABjjdHZ34g6K7SNaAaFsb_v7qs-81S7OkTG2gFKX5ln0Ut4plZ1Y25nTaMvnfmCJJLycdVbFtjNWyRyhBG9DRt6sNZFNBiNC_QyhoKHd39q0eNu6vcHvrYh1w.d5EmSAetGKkh_vj3lnqgHqhVwYQ.png)