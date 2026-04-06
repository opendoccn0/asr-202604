# 【全集】北卡罗来纳大学-CS必备开发工具链-中英字幕-1080P-p11-Lecture-11---API入门--BV1JBX5BMEWX_p11-

All right everyone it's now six so this microphone may or may not be working but I'm going to try and talk a little bit more talk a little bit more loudly so that I go in the back you're able to hear if you haven't already heard there are cookies in the front courtesy of HaNC so if you are if you haven't gone one already feel free to get one it is on row two over here in the meantime if you are attending Ha andC so if you registered for HaNC please scan and fill out this this form here this will attract your attendance for Ha andC and we'll allow you to get points I think for mergech etc ce and if you are a 290 student but not attending poll for one second there'll be another QR code in a minute so I'll give everyone some time to fill this out and then。

We'll get going。All right， I think from what I can see everyone who's needed to scan it has scanned it again。

 this will be at the end of the slide deck as well， but first of all， thank you all for coming today。

 I know it's a bit late on a week where there's often a lot of midterms and other things so it's great to see you all here if you don't know who I am if you're not from Com 290 my name is Aja I am one of the instructors of Com 290 this semester and very excited to have this collaboration with hackncC Ha andC has always done great things is brought a lot of festivity and different different companies and opportunities to UNC so we appreciate the chance to be able to work with them So today's workshop was called which there is a slide right here In to APIs So what is an API that's what we're going to start out with and an API is of course like many things in the computer science world and lingo and acronym this stands for。

😊，Application program or application programming interface and basically APIs are tools that allows one computer to be able to access data from another and allows this easy communication between to computers and essentially allows data transfer。

 so being able tobsend data and retrieve data from a server。And this is a very。

 very powerful component of the software， engineering and computer science toolkit and you know it says here with use of APIs。

 engineers so software engineers or anyone who's working on coding connect the programs that they are writing to other programs or other computers via the internet so we're going to do a bit of a discussion here。

 there seems to be good pretty good self-contained groups here from what I can see in our zones we're going to spend a few minutes I would like everyone to kind of talk about why we might want our computers to be able to access data from the internet what that might what benefits that might bring to our to our code and to our program so we'll spend five minutes doing this and then we'll kind of listen and see what people are thinking so feel free to discuss your cookies etca。

 we'll get started now。😊，All right， there's been some good discussions here。

 I would like someone maybe to share what they were thinking。

 why would we want our programs to potentially connect to the internet。

 what are some benefits of that？Does anyone have any idea。

 sorry the projector's light is kind of glaring in my eye here so I'm not really be able see people too well any ideas。

 I know I heard some good stuff from row two， I don't want to call anyone out but。

If you want to share it with what you assess， go free。那就这嗯。

So without A you go functionality but I mean because of's so many having to go your own can so that's a great that sums it up very well so sorry that's why I wanted to call you all out because that was a great I heard that so yes this is a this is a very important idea there's so many different software and different patches that people make and they post online they have data and they have a lot of resources available and why would in certain cases it would be easier for us in our program to be able to access that and make use of it without having to do all of that re-engineer。

Our。So that is a great， great idea。 And in general as well。

 you'll find that there's a lot of data out there and。😊。

we'll be looking through an example today of this where people are collecting thousands or millions of data points and instead of doing that ourselves and collecting all of it。

 we can just access data that's publicly available and that's another example of where we might want to connect to the internet so great great work and great discussions there。

So yes， the key idea here and if you were in290 you may recognize this diagram here。

 but the key idea is that we want to be able to transfer data and transfer information from somewhere else on the Internet that could be on a server or something anywhere and we want to be able to access that in our own program and so we have of this we have this model here where you may have our program which is written here and represent it by this laptop where we might want to request some data from some other server or whatever and then the server should respond back with that data and this happens across the internet specifically if we want to get more specifically about this use something called HTTP which if you're not into2 90 you might recognize from when you type in something to your a search bar on Google or Goto website。

 it says HTTP it's the same idea here， we want to be able to request data from some。

source and then access it in our application without having to download all that data manually beforehand and hard code everything。

So I also want to do one more if you will bear with me here with discussion。

 we already had one example， but if you know let's say that we have these APIs allow us to get this data。

 some any data that we like from some external source。

 what are types of apps or projects that you might want to or you might create that would utilize going and getting some sort of external data so we're going spend maybe two to three minutes on this and then we'll get a little bit more hands on。

 so feel free to discuss in the same groups as last time we'll see。All right， so silent。

 that's fine I will actually because know I heard some different ones I'll talk about this so one I know that actually in the front is already mentioned in previous in the previous example which was AI and AI bots right so ChatyBT is an example where you may want to have AI in your application in some way and of course ChatyBT is a chat bo you send it some sort of message and then it sends back a response and that really well follows this diagram of your computer you would type in some message it would be sent over to ChattBT server and then ChaBT would send back some sort of a text response and so that is something that you can build into your own apps as well so ChatyBT gives you the ability to to have access to the server and they charge I think thiss one example of where ChatyBT charges because that's a very popular service。

😊，That is a great example of being able to use an API There's many other ones I heard like I think I heard flight like some flight information。

 something that was great stock prices this is data that you wouldn't be able to just calculate or figure out if you didn't have the internet you need to access it on the internet fitness trackers。

 weather apps this is one that we' look at a little bit more a little bit more today and that's kind of a common one that I like because weather is something where there's so much data out there and you need to forecast you have to forecast weather sometimes and that's not something that you can really easily do on your device you'd rather just ask for the data and retrieve it so any apps that really require realtime data or dynamic data and when I say dynamic I mean changing so it changes live those are apps that utilize this thing called APIs and you'll find that nearly every app on your phone right now。

Every popular app， every built in app， nearly everything uses the internet in some way。

 and all of them use APIs， websites as well use APIs。

 so pretty much if you're able to begin learning and begin working with APIs， you've unlocked a very。

 very large part of functionality for most most software projects。😡。

Now the example that we're going to be kind of looking at for this segment is with the weather app idea and the common thing here is you can have many different apps so you can have a weather website。

 a weather app， maybe even a smartwatch app and all of them may do the same thing we'll request some data from a central weather server of some kind and then that server will respond with some data and so the server's job is to basically whenever somebody ask for data it's going to send data out and that data is supposed to be the most upto-d dateate weather information。

Now， a little bit of a bigger picture here because you know we talk about APIs and this is。

 of course a workshop for hack and C and in Haens C。

 you'll be working on many different types of projects。 some people will be making website。

 some will be making apps， some will be making something completely different and all of those different types of projects use different programming languages right so if you're working on a website or maybe even like some sort of data science app or an AI app very likely that you'll be using Python to do so。

 if you're making a web app you'll be probably using jascript typepescript， ios， maybe Swift etc。

 and the thing is is that even though so this example that we're going to be doing today is going to utilize Python。

 the reason is because that's the most accessible Comp 10 students will be able to use it but even though we're using Python here。

 all of the same things that we're talking about can be used across all of these languages and in fact。

 in a lot of the slides I will when I mention something。

Python I'll at least mention the alternative one in the other language so the key thing is learning the concept and then once you learn the concept。

 you'll be able to apply it in any language of your choice so we're going to be using Python here is the most accessible。

😡，So there's a very cool website called Google CoLab and if any of you have worked in。

 maybe if you've had a stats class， you may have used this。

 this allows us to essentially work on code in this notebook notebook style format so if you go to this link I'm going to quickly show you what you would see and then I'll go back to the link so that you can access it if you need。

😡，It should look something like this， so you'll find this file open and you'll see that this just allows you to run code very nicely in this notebook format。

 the reason why I want to use this one rather than some sort of project in Python or something else like in visual Studio is because there's a lot of setup things that are often required and in Google callllab it's very easy to set up everything and that way you all will be able to follow along without being bogged too much down by setup。

😡，So when you access this， try and go to this file tab and I think there should be like a duplicate or like save a copy。

 save a copy and drive because I don't think this should be editable for you all。

 so try and save a copy and drive so you have your own version and then we'll work off of that。😡。

Just to go back， so everyone has access to this link。

This is what the link is so it's go unC doedu s hackncc APIpis。

 so I'll leave this up here for a few minutes that way everyone gets set up and we'll have some try and duplicate your。

try and duplicate this notebook as well and we'll come around and make sure if you have any questions。

 we'll get those answered so spend a few minutes on that。あだね。まラ。さ。一す。觉得。Yes。

 so NoAah who is my the other instructor 290 is now here， so if you have any issues。

 feel free to raise your hand and he'll also be able to come around and help debunkg some things if needed。

I Thomas。You could just be plain about this。All right， so does everyone。

 did everyone have the link we're able to get here？Great， okay， I also you know what。

 explore the state of？😊，This year as well。就C。All right。

 so this is now also on the board if you need it。So if everybody has duplicated this。

 we can probably get started， let me pull this here， so I'm going to make this a bit larger。

So you see here that there is some text which kind of helps some comments as well in our code to be able to explain certain things that way。

 if you're ever looking at this， like let's say in the event you want to do something with APIs。

You should have access to this and the comments will maybe help to explain some things。

 So the first thing here is we want to I have this thing already installed and so by duplicating this file you all should already have like you should be able to run this code with no problem and so if you've not seen notebooks before I don't really know if they use this anymore in 110 if you took compf1 16 though there's a chance you've seen this but basically you can run each of these code blocks like as their own like each of these cells as they call it as their own blocks like if you press run。

 it's going to run the code in this in this section here and the first time might take a second you see it it runs it and then we can go down here and run another cell and it will just run our code so this will be an easy way for us to。

An easy way for us to work with our code。So I encourage you run the first two cells so let's explain what's happening here so the first thing is that Python there's this tool called requests and you can import this is a package and request in fact here it is it gave some detail here。

 what does this allow you to do what allows you to make what are known as HTTP requests and so if we go back to the diagram that I had on here which is over here this diagram we are saying here that whenever we want data we need to request it we need to send our request to a server and we do that by sending an HTTP request so we can use in Python is very nice。

 there's this built-in request package that we can use to do so。



![](img/f66cb5b4f467332cfda0602a91f30edc_1.png)

![](img/f66cb5b4f467332cfda0602a91f30edc_2.png)

Now I also have something else here which is a URL and this URL takes us to an API so remember API is just any software that allows us to be able to communicate with and get data from maybe a server and there's this link right here which is this goweatherroku app。

 coweather/raleigh and so if I go to this URL you'll see that a website doesn't show up here but all this text shows up and let me make this a little bit bigger there we go that's as big as it lets me make it so you can see that there is text here we see some weather related information right like we see partly cloudy as a description right that sounds like weather we have temperature 23 Celsius here forecast etc and so this is raw data and what we did using this using safari or any browser of your choice we went to this URL and。

Whenever you're in a web browser like Safari or Chrome， and you type in a URL。

 it's going to be making a request for Eddie website， so if you went to， for example， unC。

edu or you went to Apple。com or something like that。😡，Every time you do that in your browser。

 like I'll go to unC。ed right here。😡，What's actually happening is our computer is sending a request。

 an HTP request out to the server that has this website on it。

 and then the server is going to respond to your computer with that website and so that's how were able to access web pages and the same way that we can use this to access web pages we can access data as well so this URL here would look at right here this URL brings us a weather forecast and it brings us the weather forecast for Ro and I can put any other city in here and it would also provide it would also provide the forecast for that city。

😡，So using this URL in our Python code， let's try and get this data for ourselves。😡。

So I'm going to skip， there's some text here kind of explaining a little bit more about what HTTP is talking about and sending requests。

 for example here， whenever we wes send a request， there's actually four different types of requests today we're only going to be focusing on the first one which is retrieving information but as you progress and as you learn more about APIs in fact I believe I don't know so don't quote me on this I think on Saturday there's a workshop posted by Pdo which talks is going to talk a little bit more about these ones where this is like our is going to focus on retrieving data and working with it but actually updating resources getting posting new information to a server。

 all that I'm sure that Pdo will talk about a little bit more so I recommend attending。

But using requests， let's try and access our data， so to do this all we have to do is we can type in so requests is the name here of the package that we're using so request is remember whether we imported here。

 that's the tool that we'll use to access our data。😡，And now this package gives us different options。

 so it should give us these four get post put and delete for how we want to send what type of request we want to send。

😡，We'll send to get requests。😡，And then in here， you'll see that this Google Collab tells me what I should pass in which is a URL。

 so we want the URL for what we're trying to request。😡，And since we saved our URL up here。

 our URL up here in this variable， we can pass that in to this function so I can say。😊，Request。

ge URL。😡，And if you run this。You'll see that you have this weird looking object right here。😡。

So I'll give people a minute and of course， if you have any issues。

 N NoAA is watching from the corner of the room， so they'll be able to help debug on your computer if there's like a setup issue。

But。What does this mean， so obviously we sent out a request according to my diagram right over here。

 we sent a request and our API is supposed to send back a response and it looks like we have a response that says that there's a response and then there's this code 200 here if you take a higher level class in the CS department you might recognize 200。

 basically all this is saying is that your request succeeded。

 so there was no errors when you were trying to access your data。😡，The problem is。

 though we don't have any data here， right， we just have this response object。😡。

And so what I can do is let me save this response object to a variable， can call this response。And。

IIf you haven't used ColA before， basically， whenever you put。

 like let's say I have Re equals or request get， if I add responses as the last line and run it。

 it's just going to print out。😡，The last， it'll just print out response。 That's just a feature of。

Of collabs， so if you notice at any point that I write just a variable randomly down here。

 that's just so that we can see what it is。😡，So we've saved this as a response。

 and I'll run this cell right here， you'll see a check mark meaning that we've ran our code。

 and so now let's actually retrieve the data。How do I do that， Well， I'm going to say response。

And then you see here in my instructions， I write dot JSO。😡，DtjSON。

 and we explain what that is in a minute。Because it seems that if you've never seen this before。

 this is probably a bit peculiar。If we run this， though。😡，Now this looks familiar， right。

 this is our data， so this is the data that we tried accessing over here。

And just like we did with our response， let's save our response to a variable， I'll save it as data。

 and again， since if I put something on the last line， it should print it out。😡。

So'll stop here for a second。A lot everyone get this written up。

We'll explore what JSON means in a second so JSON and' I'll kind of cut to the teach here a little bit as to what this data variable is looking at。

 but data is actually treated as a dictionary and Python if you're in 110 I hope I checked this schedule I think you all may have talked about this。

 but if you haven't just the data if I have data and I want to access right some one of these attributes so you see here I have temperature and temperature maps to this string of 23 Celsius when maps to 10 kilometers an hour。

If I just add brackets and type in one of those keys， like wind， and I print it out。

 you should see that it gives me that value back of 10 kilometers per hour。😡，Okay。So let's see。

All right。So let's do one other thing here， lets let's go to this cell right here。

 so what I want to do is I ran this code here which gives me right I have a URL。

 I I get the response and then I do this dot JSON whatever that is， to get our data。

 I'm going to write a very quick function here that allows us to kind of repeat this repeat this process and that way you can see what is actually required in making a getting data from an API。

😡，So I'm going to write a get weather function， so get weather。

 And what I really want is I want to be able to get the weather for any location that I type in。

 right， so ideally I'd want a location as my input。

 and then my output should be the data that I see up here but for that location， right。

So how would we do this well remember there's four main well three main steps that we've done right the first one。

 step one was create the URL。😡，Step two was this right here of making a get request。

 so make a get request。And three， which was to load the data or get the data out right of the response。

Right。So I've added some comments and now let's just copy this stuff over， so creating a URL。

So my URL is just going to be， well， let's look up here we have。😡，This string。

Right for for our which represents our URL， the only thing that changes though is this last part because that's the location that we want to input。

 So let me copy this。And paste it here。And what I can do is I can just pass in my so instead of this Raleigh。

 I can just delete that and we'll add a location， whatever our location is。

 we just want to add it to the end of our URL right so if we're Raleigh， it's swe slash Raleigh。

 if it's Charlotte， it's slashwe s Charlotte etcter。And。Actually。

 the rest of it is just copying what we had， right， so we have getting our response。

So we make a request to this weather server with that URL。

 and then it's going to give us that weird response 200 object。And then we need our data out。

 so let's say data equals response at JSO。And of course， since this is a function。

 we want to return our results， so return data。Now， remember that when you write this out。

 you'll want to run this cell before we run the next one because if we don't run this。

 our function doesn't get created。😡，And now if I run this， you'll see all the weather。😡。

I'll make sure not to hide too much at the top if you're still copying。

All of our weather for three locations of Raleigh， Charlotte and New York have been printed out。

Are there any questions about the process that we have followed so far in terms of？Creating our URL。

 getting our data。And creating this weird JSON thing with it， which I'll get to in a second。

All right， looking pretty good。So let's talk about this so we have this response to JSON。

 but what does this really mean and that's a key thing here。I think I went through that already。Yeah。

 so notice that our APIs returned data and what's known as JSOt and now JSOt like APIs and many things and yes。

 this is another acronym， you don't really have to know what this means。

 but basically it is a textual representation of any sort of data or object so typically the way this came about is you know if you learned in Python or maybe in Com 210 or something with objects and object graded programming there's a way to represent data as one like cohesive unit in our code well that JavaScript is a programming language and they created a way to represent this as text as text data so it's easily transferable between computers Now of course if you look at this let me get back。

This might not be that easy and we will see， yeah this is our data。

 it might not really be that easy to use this because this is JSON format data， this is text data。

 but we're used to working with objects right in Python and in other programming languages。

 so we really we don't want to just be able to work with，😡。

To this raw text data now the cool thing is with with our request Packers we were able to get our objects like at these dictionaries。

 so as you saw， we could work with our data， sorry where are we here。

 we could get data using like this and data， wind， etc cetera， and that gets our data。

 but it still might not be the easiest easiest to use。

And this really comes back now to what we kind of call a pipeline right or how we what are the different steps that we need to actually go through when we're working with APIs。

 so retrieving the data is just step one， so that's what we did， we went to a URL。

 we grab data and it gave us this data in JSON format。

 but most of the time you don't want to use just JSON data。

 we actually want to convert our JSON into objects that are native to our programming language so then we can just use we can use our data kind of in a way that's very natural and intuitive in the language of our choice。

😡，And so what we did is we focused on step one right now， which is just retrieving the data。😡。

And what we're going to do next is we want to move to actually modeling our data or what we call decialize the fancy term the data。

 and all this is is we're taking now our JSON that text with the curly braces and all this stuff right here。

 all this。😡，And we want to convert this。😡，Into objects of our language。Okay。So。

We want to model right basically what we want to do is want to create a template。😡。

Four objects that we want to create in our programming language that will model the data that we are trying to work with。

😡，And then our goal is we want to take their JSON and then just convert it over。😡，Into these objects。

 and then we don't have to worry about any of this anymore， like any web stuff， JSON， anything。

 we just use normal like Python objects or swift objects or whatever language we're working with。😡。

And。This conversion process of being able to take JSON and converting it into an object is in every programming language or most of them and Python uses we use this package called Pantic。

 which makes it really easy to really easy to do this process it's only a few lines of code。

 in JavaScript， this is kind of because we're using JSON and JSON is there's built-in tools in JavaScript to be able to handle that in something like Swift。

 there's something called JSON decoder and no matter what types of project you're working on。

 if you just search like if you search this right here decializing data in Xproming language。

 you'll typically find the tool that allows you to do it。

 but the steps that we're going to take today are the same or should be relatively the same across any language。

😡，Okay。So let's go back to CollLab here。I will showcase this。

Py intake might not be installed for everybody just because that that。

It worked for me the first time but I tried out another computer and it wasn't installed。

 so if it wasn't installed in Google Collabb you could just run this and I would just run this anyway that way it can tell you like see it tells me that requirement already satisfied meaning we've already installed it。

 but this will just help you install Pantic， which is the tool we're going to use to convert JSON to objects。

😡，And then we'll import it， so now we can use Pedantic in our code。😡，So I'll give everyone。

A second here for。For that。Just to。Just to get everything installed and good。

 if anyone has any questions， of course， please raise your hand or if you have any issues with your code。

Who will be able to help you。All right， I see I think most people have probably gotten there now。

 so let's get started so what is the idea here， we're trying to convert this JSON right here into objects。

So we have our JSON， but what about our object right we we want to convert this to an object。

 but we need to define what that object is going to look like。

 we need to make a template that says in Python， we want our object to look like this。

 like let's say it's our weather data and it needs to have certain field et cea in it。😡。

So we can do so down here。So if you're in， I think one kind also should they may have gotten to this already if they haven't。

 it's coming up， but this keyword class right here。

 and class allows us to create templates for what these objects， what they're going to look like。

And so let's say that I want to create a weather。Object right here， so I would follow along。

 so we're creating a weather object。And our weather object is going to store the data。

 it's going to essentially look very similar to this up here， which is going to store these things。

 right temperature， actually， what I'll do。😡，I'll just go to this that way it's easy to switch。

 So it'll looks something like this， right， so we'll have like temperature data， wind， description。

 etc cetera。So。This is step one now what we want to also do is there's this is maybe slightly conceptually slightly above above where 110 or  two1s at。

 so I would just copy this here and I'll explain very briefly we're right here pedantic dotbased model and what this basically is telling our program is this weather thing that we're writing here。

 this is a template for a four data that we're going to be using with pedantic。😡。

That's kind of the explanation that I'll give here because I think I don't want to go too into the weeds。

 but by writing this， this weather class of writing will have all of the pedantic functionality。

 so pedantic allows us to convert from JSON and like take JSON and convert it to objects and vice versa。

 and so just by adding this we're just giving this weather class that functionality。😡。

And I'll even write a comment here。 So I'll just say this like。Defins a weather object。In our code。嗯。

那 maybe。That might be more descriptive， that way makes sense。

 finds a template for what a weather object should look like。Now。How do we proceed from here？Well。

Let's look at our data again。😡，And our data has these different data and it might be slightly harder to see here。

 but we have temperature data， so that's one thing and notice that temperature data here is actually passed in as a that's a string right there's quotes just like you've seen。

 then we have wind data which is right here。And this is a string。We have a description data。

 and that's also a string。 And then we have forecast。

 And let's get to forecast after because this you'll see， you'll notice this is a list， right。

 This is a list of data。 So let's get started with the easy ones first。 So we'll have temperature。

 I'll write this here， temperature。😊，This is a string。Wind is a string。

 and I think there is day as well， right， Did I miss day， Actually no， sorry。

 just temperature wind description， that's what I immense description string。

And this just defines all the different properties that our object will have。

 so when we're working with our objects， we see these things。嗯。Great。

Now the last thing is we have this list here， you'll see here。This is a forecast。

 And then we have all this list。 And what a forecast is saying here is we have。

 you know different days。 So， you know， one day out， here's the weather， two days out。

 Here's the weather， three days out， Here's the weather， et cetera。

 And you'll see that each of these items in our list are also these Json objects with their own data。

 right， day temperature and wind。 then there's another one right here for day two。

 if I highlight that。 This is day， temperature wind。 The third one， day temperature wind。

 So let's create another， because we want to list here。 So this would be like forecast。😊，And list。

But we need to specify what type of data we're storing in our list。

And we can do that by creating one more of our classes， so this class is for weather。

 but let's create a forecast， one for our forecast。So class forecast item。And just like before。

 because we're using pyedanic with this， we'll use pyedateic based model。And if we look again。

Apologize and your copy， I'll give it a second。I just want to switch back so I can show you remember those three things。

 So we are using day， temperature and wind， right， So let's add that。 We have day。Temperature。Wind。

And we're providing our data types just like you would in Python。

And so this is like data for an individual forecast day。Whoops， sorry about that。

 I need three quotes for this type of comment。呃，O。And so now it would make sense that this forecast item。

 this is the data that we're modeling for every forecast like every day in our forecast。

 let's add this here。Because our forecast would be a list of these types of items， right？

And so this defines our。These define our two objects for weather and forecast a cast item。😡。

So run that。We'll give people a second in case we're still。Rightt in here。Okay。Okay， I can actually。

I have access to the cella， this is up here， so the next thing now that we have our data like we were saying here that we have weather and we were saying this is what it means to be weather data。

 we need to have these properties， let's convert our JSON to this weather object we can work with it like we would with any other Python object。

😡，And so first， let's get our JSON data for Raleigh， let's say this as an example。

I can just say Raleigh Jason and remember up here。We just use get weather and then Raleigh to get our JSON data because we made a function for it。

😡，So I can copy that。Paste it down here。And remember， I can just add this here to print this out。

 so we'll print it。That's our data。That is in this JSON format， the string version of what。

Our data looks like。And so now， how would we convert from this？To are weather data。

Well there's a feature in them that's the reason why we added this pedantic here。

 this gives a special method to whether that we can then access to convert our data over and it's called model validateate。

 so I'm going to scroll down。And what I'll do here is whether we'll access weather as a like with capital weather and then dot。

And then there's model validate。And what Moto validateidate does is we pass in JSON data。

 and it will convert that JSON data into a weather object。So if we take Raleigh JON。

 we paste it in here。And we run this。You'll now see that what we've created is a very nice weather object。

😡，hich stores all of the same data that we access。😡。

And this is great because let's say I saved this as like Raleigh。

And I want some sort of data like the temperature in Raleigh。

 all I have to write is now Raleigh dot temperature。And it runs right just like a normal object。😡。

And so this step is that second piece of our diagram of taking our JSON data。

 which is this raw data from the server and now converting it into data that our programs can actually use and this step is a really big。

 this is a very key part in a lot of when you're making software and you're working at data because often working with this JSON data is really hard to work with and it's better to use objects here。

That we define ourselves so like weather。All right。

 and we can confirm if I were to do like there's a special function in Python called T and I type in Raleigh。

And I run this。 We get。You can see here this is a weather object， it is not JSO。😡，if I compare this。

To Raleigh Jason。We get a dictionary。So you can see the difference here in types between the Raleigh JO and Raleigh。

Now， a quick thing if you're ever wondering that， oh， what if I want to convert back。

 is there a way to go backwards， we went from JON to whether can we go back， Yes， we can。

 This is just using， it's actually kind of funny。 It's just Raleigh Do Json just like before。

Doug Json， if we print this out， we get back our JSsonN data。

 And you as you see this time this is definitely a string。

 This isn't a dictionary at all it surrounded quotes So that is。That is how to convert backwards。

All right。Are there any questions about？The process that we've done here。So just to recap again。

 we took JSON data， this came from our server， this came from the internet。

 and this ist a format that isn't the best to use in our code。

 so we created a we wrote a template for what this data should look like in our program。

 then we converted the JSON data over to our new object that we made or this new type web。给。Everyone。

 good。Oh yeah， sorry question for the weather forecast does the inside have to be the exact same？啊。

那个。So's are you saying like day， temperature， wind， that type of stuff， or？Yes， good。

 thank you for bringing that up actually that's a very good point yes it does have to match I probably should have clarified so the idea here is whenever pantic has this model validate it uses the names of like the data that you're passing in and then those parameter names and trying to match them together so if for example I change this to say temp here let's just I'm just as an example I run this and then I try you know I get my data and I try converting it there should be an error。

Because the data doesn't match up right with the type， so you can see here。😡，This temp。

 there's an error with temp because it's trying to look for this data in that JSO we sent it and it doesn't exist。

 right， we only have temperature。😡，So yeah， thank you for bringing that up。All right。

That step was step two， right， so we are converting from JSON to regular objects。Now， in our code。

 we're actually able to use these objects ourselves。😡，Now， if you， for example。

 wanted to make a weather app you can take that data and very easily make something interesting with it I'm going to skip I'm going to go back to the code lab and the code because I want to talk about something else that I think might be helpful。

 especially if you're working in Hainancy so the process we did going from raw data。😡。

Converting it over， and then I'm now being able to use the data in the object format of our language。

😡，Sometimes and and very nicely some developers will actually automate or make something called a wrappper which allows you to do it basically does all of this for you。

 so and there are some cases where it's very nice because the developer has already written like in every language like in Python you just import something and then you can just sayt get data and it just does't you don't have to do any of these steps and it usually hides the API requests and that conversion logic for you。

 it's all written kind of in native like in code that seems recognizable。😡。

And there's a cool example I want to bring up here if anyone has played Pokemon before theres a very there's a very cool API here called the Poke API and you can actually see that this API there are 2。

5 billion requests to this API every month so you could just imagine how many people there are on this there's a8 billion and somehow 2。

5 billion requests are made to this server every month right so any apps that are like Pokemon related apps or websites etc they get data from here and behind the scenes they're using this API they're not storing there's like if you've ever played or watched anything with Pokemon there's like 1 thousand different Pokemon types right species you're not all those apps are not downloading all that data and just storing it like as text files in their app right because that's a lot of data like a lot of images and things to keep track of instead it just calls this API。

😊。

![](img/f66cb5b4f467332cfda0602a91f30edc_4.png)

![](img/f66cb5b4f467332cfda0602a91f30edc_5.png)

![](img/f66cb5b4f467332cfda0602a91f30edc_6.png)

Gets the data and then works with it， and so that's something that's very interesting that these type of apps are utilizing these free APIs。

😡。

![](img/f66cb5b4f467332cfda0602a91f30edc_8.png)

![](img/f66cb5b4f467332cfda0602a91f30edc_9.png)

For example， if I copy this URL right here， I can actually press submit。

 I think and it will do it for me。😡，Maybe not。's just， let's try， So I copy and I paste。

And look at that， so you can see instantly I requested data for a specific Pokemon and now we have an entire page here of data。

😊，Now can you imagine trying to make a model like how we did with Pyantic to try and capture that that would be a nightmare right because there I mean look how it's not even it's very hard to even read what this says and so luckily the people who made this API created what's called a wrappper that allows you to use this very easily in your programming language so if you go to I believe it's。

Is it an about oh， look， what's an API There it is right there。 I think there is a。

I might need to look it up if it's not here。Documentation， maybe this。There are ads， unfortunately。

 all right， so you see here in the documentation there's something called wrappper libraries and when you click on this。

 let me refresh because the formatting， there we go。😊，Maybe not， what is happening here？

's there's a lot of there's a lot of stuff which used to not be on this website。

 I don't know what's happening， but I'll zoom in and hopefully ignore all the all of the all the ads for some reason。

 I use this last year and there were no ads so maybe there're those 2。

5 billion requests are probably costing them a lot of money let's just。Even at that。

 but basically rapper libraries you can see for every type of language Python， for example。

 there's something called Poki Pi right which is like a kind of a play on Pokemon and python this code you can just Pip installst this Pooppi and then you just use like functions like get Pokemon it would just return the data for you so this hides all of that all of that work of saying oh I'm I need to get a URL。

 make a model for it， do all the conversions it just doesn't and it then returns an object for you to use and using rappers especially in something like hack and see if you want to work with a lot of if you're working with a lot of data it might be beneficial to try looking for a rapper library first that's easy to interface with and get data with rather than having to reinvent the wheel now there are some cases where you'll have to do the steps that we showed and if you're trying to work on a specific。

You useYou want to make your own API， you want to go through this process yourself。

 and it's really good， it's really useful to kind of understand behind the scenes how all of this is working。

 because if you're ever working on this on your own。

 that these steps are very important and that's the reason why I wanted to showcase those。😡，Now。

 as someone in row two mentioned earlier。Many APIs are free， like the Po API is completely free。

 but there are also some that are not free， and some are also free but with some sort of limits。

 meaning that you can't access this like100 times in an hour。

 you can only access data a certain amount of times and so when you're working if you want to use APIs and use external data in your programs。

 you want to make sure that that you're choosing free APIs。

 especially if you's something that hack and see right you don't want to probably spend a lot of money on APIs so make sure you do your research and look for APIs that are free if possible。

 you may even sometimes have to if you find that URL， you can do the steps that we did。😡，For example。

 Cha ET， they charge for using their API， but there might be other tools。

 other AI tools maybe you might know if there's any that are free right now though most AI tools do cost something because it's of it's a very big area right now。

 but I would imagine maybe in a few years AI might become accessible enough where there are free APIs that are available。

😡，Are there any questions， oh yeah。Re。Google GitHub， public APIIs。

 and gives you like an enormous list。Yes， let's do that GiHub， public APIs， thank you。

 this is something yep I have been here before this is actually thank you for mentioning this because this will actually help everybody so this particular link and maybe I'll provide I'll send this out as well to the people who came。

😊，This gives you a very， very nice list of different APIs for all the different categories so for example animals。

 you're interested anime I think is popular with a lot of people。

 there's all these APIs here and it tells you it tells you like see quotes are over 100 plus there's like facts and there's different columns so if so off is a good way to check if something will be free or not because a lot of times if it's not free。

 like if you have to pay they'll give you like what they call it key an API key which is just like a password that allows you to access it so for all these ones like over here。

 these seem free for the most part you can see there are a lot of different ones there but there's so many things Pokemon is one that we did there's anime I mean there's I know a lot of people are interested there's always usually sports projects and fitness you can see there's all these different APIs like bikes around the world right so when you're working on your hacks。

Projects I highly recommend and again thank you for thanks to your fellow student this is a website that you all should check out because there are so many APIs and as you're working on your own projects you might find an API in here that will really that'll help to transform your project。

 you can either go through the steps that we did of getting data and converting data or you can use some sort of built-in wrapper。

😊，Now there is one thing I know I'm going to skip this piece because we are out of time and there's some code that I provided just to show you working with our weather data that we did。

 I'll send that out one other thing which which I recommend checking out I know Hainee has a theme it's the space and Galaxy this year there are many space themed APIs so if for whatever reason you're interested in potentially doing a project that's kind of around Hainay's theme you can try to look for APIs and if you want to spend a few minutes afterwards working on this probably I'll be for a little bit more if you want to try this out but otherwise。

😡，Since we are running shorts， I will put up the attendance form again so if you want to if you came late for whatever reason and didn't have a chance to scan this and you're attending hack andee。

 please scan this and then if you're a 290 student who maybe came a little bit late there'll be another code in a minute again though I want to stress that there is a workshop that's going to be hosted by Pdo they're a local company here。

 they do a lot of good work and they're collaborating a lot with UNC they are going to be hosting another API workshop that's actually going to go a little bit more in depth on how you make APIs on the other side so that'll be really cool I highly recommend checking out that'll be during the event on Saturday but even if you're not attending the event I'm sure that it's going to be on here so I'm sure there'll be a lot of space so I highly recommend checking it out thank you all for coming today。

 answer any questions if you haven't。And if you're in 290， here's the 290 code。



![](img/f66cb5b4f467332cfda0602a91f30edc_11.png)