# Peridot App Engine
The peridot App Engine allows you to create some brilliantly secure apps and dynamically use CSharp code while inside of it. App Engine is recommended for those who know basic HTML/Javascript knowledge, and CSharp knowledge. Let's get started.

***

## Initial Configuration
First, let's get a fresh new install of Peridot. **You can only have one app per server instance** Run peridot first and wait for the console screen to say "6:53:21 PM [NOTICE] Started listening from endpoint http://*:80/"
Next lets create a folder in our peridot directory. I am going to call my folder "app"

![](https://i.ibb.co/tQptRXC/Screenshot-201.png)

Next, lets make a folder in there called "assets"
**It must be called assets, as it is the only directory that can be called from the client without needing special permissions.**

![](https://i.ibb.co/KmDgnKB/Screenshot-202.png)

Finally, lets create an index.html file.

![](https://i.ibb.co/SQ8mbLs/Screenshot-203.png)

I am just gonna put some random text like "hello world" inside of it.

Once thats all done, I am gonna open our configuration file ("peridotConf.pcs")

I am going to write the following code below the first initial line.
```CSharp
peridot.createApplicationEndpoint("app","app");
```
whereas the first "app" is our directory that we will type in our browsers
and the second "app" is the directory that we specified earlier. Once we are all done, run the peridot server application again, and goto the following url **THESE MUST BE THE SAME FOR NOW (FIX COMING SOON)**

![](https://i.ibb.co/VJx3Vh8/Screenshot-204.png)

Yippee! Thats only the basics. Goto (App Engine - Making your first app) next.


