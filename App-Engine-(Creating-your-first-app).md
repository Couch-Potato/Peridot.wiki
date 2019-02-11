# Peridot App Engine
Continuing on from the last tutorial, if you haven't seen it, you can click [here](https://github.com/Couch-Potato/Peridot/wiki/App-Engine-(Getting-started)).

## Writing your first app

First create a cs file in your main directory of your app

![](https://i.ibb.co/2ngjhfn/Screenshot-205.png)

Next lets give it some of your basic c# stuff

### Class Structure

First lets import our classes that we will be using for our app

```CSharp
using System;
using Peridot;
using Peridot.AppEngine;
```

Next lets setup out namespace and class. 
**Your namespace needs to be PeridotApp and your class must be whatever your file is called (without the .cs of course), also make sure your class is public** After that you should have something that looks like this.
```CSharp
using System;
using Peridot;
using Peridot.AppEngine;
namespace PeridotApp
{
    public class myApp
    {

    }
}
```

Finally lets create our entry method which is `public string main(AppSession app)`
It all should look like this

```CSharp
using System;
using Peridot;
using Peridot.AppEngine;
namespace PeridotApp
{
    public class myApp
    {
        public string main(AppSession app)
        {
            
        }
    }
}
```
In this method, the return statement is what will be returned to the http request that called it.

### App Writing

I will  make a method to change the page to another page, check the API docs for some information on this, here is the total code:

```CSharp
using System;
using Peridot;
using Peridot.AppEngine;
namespace PeridotApp
{
    public class myApp
    {
        public void changeLocation(AppSession sess, string page)
        {
            App engine = sess.appAPI;
            engine.setCurrentPageForUser(engine.getCurrentUserAppToken(sess.session),page);
        }
        public string main(AppSession app)
        {
            changeLocation(app,"test.html");
            return "refresh";
        }
    }
}
```

Now lets create that new "test.html" file we referenced above. I will place it in the same directory as that index.html file.

![](https://i.ibb.co/XxnRvdf/Screenshot-206.png)

I just put some random text in there like last time.

Just to show it off, start Peridot (if you haven't already) and try and goto that new test.html page you just made. You will see that you actually can't go there as it will return a 404. This is because you are only allowed to see "index.html" and you need to be granted permission to got the test.html. We are doing that with the script above. 

### Javascript Writing

In that handy assets folder, lets create a new file called "test.js" Inside of it, I will be making an API interaction with that C# script we made.

```Javascript
function testCallback(codeResponse)
{
    if (codeResponse == "refresh"){
        document.location.reload()
    }
}
function test()
{
    Peridot.run("myApp", {}, testCallback)
}
```
Now reference it in your index.html file and now we should be able to run the function "test" from your chrome console.

```Html
<script src="assets/test.js"></script>
Hello World!
```

Now lets run our "test" function!

![](https://i.ibb.co/tYLyB79/Screenshot-207.png)

As you can see, our page changes to the test page we created earlier!
