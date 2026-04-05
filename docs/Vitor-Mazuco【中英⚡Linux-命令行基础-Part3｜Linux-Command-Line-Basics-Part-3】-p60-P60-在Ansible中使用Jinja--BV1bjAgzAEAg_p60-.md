# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p60-P60-在Ansible中使用Jinja--BV1bjAgzAEAg_p60-

Hello to all students。This time we are going to talk about how we can use our template。

 more specifically are。Ginja2， which is basically a web template engine geared towards programming。

In Python language， that is fully compatible with our football is the most common task that people use。

 and to be able to copy files to manage hosts， then it has some modules， let's say。

Which are called copypy。To accomplish this task， for example， we use the copy module。

We have several other modules， but one of the most common I even opened a new document here to use the module。



![](img/ab0653c53ea045cc12c2f32369572f4a_1.png)

Copy more or less like this here。For example， you copy something to some host。

 then it grabs a source file， say。This would be our source file。With that name。

 everything is fine here。And it copies it to a destination file， would it be a remote host。

 a remote machine？So this is the origin and this is the destination source。

And here is proof of destiny。So basically you can use it as a copy。

 you can use it to copy a file to multiple machines at the same time。So it may seem a little silly。

 but let's imagine copying many files to several others at the same time。Same time。

 so it becomes very unfeasible， and answersible came for that。And here in our example。

 we have the template， obviously for the copy。We basically use this one。In other words。

 we are working with a template， we need to create a unique folder with the name template and place all the files inside it。

That you want to be placed。Let's work on this class here and we'll create a simple file of a message。

Let's replicate a message to our server， a warning message， for example。

 a maintenance warning message from our servers。This is quite interesting that you leave a warning for all machines at the same time。

So I'll open it here。😊，We need to create a templates directory。

This directory must be inside the Ansible folder OK。

 so let me create a new folder here called Templates。



![](img/ab0653c53ea045cc12c2f32369572f4a_3.png)

It has to follow that name， okay， that's important if we were to do an LS here。

 we would have to create a new folder here called templatelates。



![](img/ab0653c53ea045cc12c2f32369572f4a_5.png)

Exactly。And here inside our template folder， we will create our files that will be used for us。

Be able to make air copies。So the first thing we're going to do is create a file called MTD2。

 let's create a new file here。Remembering that these codes are all there for you to download。

Okay guys， don't worry。In order for you to download it， you need to use a text editor。It's on Linux。

 I used， obviously an IDE and it is a little different。It's time to create our file。

It doesn't follow the pattern we were creating until now。

 which is that this pattern here basically has key value。Key the value within temptations。

 everything correct with the lines it will not be this type of format it will be。



![](img/ab0653c53ea045cc12c2f32369572f4a_7.png)

Another type of format， it is also important that you view it in the documentation itself。

I'll leave our documentation here for you。It's a little different， but it's not hard to understand。



![](img/ab0653c53ea045cc12c2f32369572f4a_9.png)

So， for you to be able to create， for example， create comments。

 you have to use brackets with a fence or T Tact toe。So， for example， I want to leave a comment。

 brackets and T T toe。Then you leave the name of your file here。

 any type of comment or text you want and close。He with the。

The game of T ta toe or Cio and brackets Okay， so this is a comment。

 it will not be included in the file。Comment it is completely ignored by the system。

Now we have the expressions part， which is where the code follows。

Then all expressions are placed again between brackets and percentage。Okay。

 it will also close with brackets Its percentage Sure， but here， let's go， what are we going to do。

 let's put some particularities here。Let's set a date and time format。Let's create variables In fact。

 we are going to create some types of expressions so that we can put our date and time that。

Our maintenance of our servers will be placed。So brackets percentage here close with percentage is with brackets and so on for all the other lines。

The cool thing here is that you don't need indentation， you don't need those spaces。

You can leave everything here， it's an easier way。Use the set command These codes here。

 guysy are all there in the documentation itself， there's not much secret to tell you because I'm actually going to create a date and time format。

 right？So you use the word set for this setting。So let's set our start and end date and time for our maintenance here。

So we're going to create a message here and here are our variables。So start， time。

 end time and date are the date and time periods that you will find all right here。



![](img/ab0653c53ea045cc12c2f32369572f4a_11.png)

There is quite a bit in the documentation itself， it's important that you take a look here。

It's all here in the configuration section， just fine。



![](img/ab0653c53ea045cc12c2f32369572f4a_13.png)

Now let's format our date and time。Let's also format another line here where the beginning。

 middle and end will be。This is the beginning， start time， this is our ending。

Let's put one more comment here。Or ciio here， one more comment and now let's get to it。

Let's use our facts； these are our facts that we are going to take。Here we have a difference。

 like when you put two， two empty brackets with nothing。They are external variables。

 in this case it's our facts from anible itself。So we have two facts here， the FDN and the default。

IPV4 address are facts that are there in our documentation in case you want to take a look。

So these are our peculiarities that you have to learn。

So two empty square brackets are outer variables with He and a comment will not be and will not be。

Included in our code， the reading will not be done and our percentages are our expressions that we use for our。

Settings So basically what does this script do in short。

 it has our local variables here that we put date， start date and start。Time is end time。

We reuse them here。So we can configure it。So we set the date， interruption date， or start time。

It's the final hour， then we define a format that we use。Okay， so why is year， month day。

 so here we have the team that is hour， minute and second。So this would be our date here。

We have several other types of date formats， we will also show you in the next classes how to set the date。

Which is very important。And then we leave here our vacation settings。Most importantly。

 they take all the IPV4 addresses， from our host's file。

And we're going to replicate all of our addresses from our hosts files and put them on all of our other machines。

In other words， remember at the beginning of our class about this Anible module that we took and created a host's file there。

 here in our node and C until I show you here。

![](img/ab0653c53ea045cc12c2f32369572f4a_15.png)

We set this up here on each machine we have to place， get an IP address Well。

 we're going to do what we're going to do， we're going to create a new file or edit it。

 in this case it already exists and put all these hosts here with their IP addresses on all these machines。

So we're going to put both in Web1 and debug， in Web 2 and in E and DB2 automatically， because。

Imagine if it has 50 hosts。So imagine， you have to waste time creating。

 copying and pasting on each machine， so it's totally， this is unfeasible， with this we can take。

 create and replicate for all of them automatically， correctly。



![](img/ab0653c53ea045cc12c2f32369572f4a_17.png)

So this would be our setup。But this is just a template。He's just a model。

We need to actually create our file so we can do our configuration。So with that。

 let's create a file called Uppdate TD here in our Bo directory。

Remembering that it has to be below our directory。The template has to be our file that we created。

 the MTDJ2 has to be below ours。

![](img/ab0653c53ea045cc12c2f32369572f4a_19.png)

Templates folder and our update has to be below the。So here we go for you guys here。

 the trick for us to understand the template below the MTDJ2 is that the update must be below the。

Our file from our Ansible directory that we have here。



![](img/ab0653c53ea045cc12c2f32369572f4a_21.png)

So it's very important that you put it in the correct order， there won't be any errors。

Now let's create our file here， the format is the same as the one we are already creating automatically。

Let's put our tasks， our task hosts here。Let's choose them all；

 obviously we won't forget any of them and put our tasks here。Let me put it here。

Let me copy here from scratchratch the indentation， All done。So here are our tests。

 which are just a single task， which is you use the file in play。Him as Desttiny， just that。

 just a copy and paste that we're going to do here， how did we do this already？As I already said。

 in fact， at the beginning of the class， there are the properties and group settings here。

I will show everything as Ro user， because as the hosts file is a sensitive file， then it is。

It's good to leave everything like that。There are all the addresses， IPs and everything else。

 so I suggest you always leave it asro user， even for security reasons。

 if it is a file that belongs to some other type of user， then you can change it here if necessary。

But in this case， leave it like that。It has the right source and destination。

 so the source and destination， and we're going to use our modD model here MTD2。

So that's basically what we're going to do。Let's reply to just one comment。

It's just going to be a message， what message is this here， of QDN， what is the name of our machine。

 our IPV4 address， that is the Machine X with the address。IPY will be under maintenance。

On that date and time between such and such time。That's basically it， okay。

 so now we're just going to send a message， then in the next class we'll do the copy。En file glue。



![](img/ab0653c53ea045cc12c2f32369572f4a_23.png)

Just so you understand So copying here， saving here。

 let's now run a playbook in your playbook and our update。

So MTD or YML and pressent and let's see now here we are just going to send a message， a message。

Of the day so we can configure it。So wait for our tasks， which will only be a single task。

But it will run on all hosts。And that's it， folks。They have all been changed。

 so it was done successfully， all of them， great， now let's see if our message was actually configured。

Let's run a web command and give a CA command so we can view the file that was created。

This file was created there in the bar of all our hosts。That contains only a single message。

This message here web 1 write this web 1。

![](img/ab0653c53ea045cc12c2f32369572f4a_25.png)

Remembering here again that it is RdN， it takes the correct host name。



![](img/ab0653c53ea045cc12c2f32369572f4a_27.png)

![](img/ab0653c53ea045cc12c2f32369572f4a_28.png)

And here we have the IP address 192015-1002， which is this other fact here IPV4 IPV6 also if you want to use it。

 it is also possible。It will be under maintenance in。Here is what I wrote。

 here is the beginning of the day。It would be this day here， the day， month and year。



![](img/ab0653c53ea045cc12c2f32369572f4a_30.png)

So here is Sunday May 8， 2022， that is on Sunday between 2 and 3am。Time minus UTC minus8。



![](img/ab0653c53ea045cc12c2f32369572f4a_32.png)

If you want to change the time or text， you can do so。But that's basically our setup here。



![](img/ab0653c53ea045cc12c2f32369572f4a_34.png)

How are you， guys？So this here is just a format of a date format， and also we just created a file。

You're just using copypy and paste， that's all。We can use this too We use this in some classes using copy and paste with SSH。

 but it is very unfeasible in my case。O if I have many hosts， so it's not very interesting。

 even more so if you want to change the messages。Changing the messages will also look bad。

And it isn't， it's not just for that， imagine you have to copy and paste some script files。

 so it's not feasible。So you can do it， it is replicating a file to all machines at the same time。

This is much more practical， so it becomes much more interesting to test Web1 on Web2 as well。

You can come here and switch to Web2。Sure， it will have the same result， RDB also DB2。

All test it here， RDB2。And that's it， folks。Okay， so there。

 that's it So basically summarizing our class， this template of Rs it makes a copy and paste from the source。

 destinationination for our files， okay， and it's not just this type of file， any type of file。

 a script if you want to copy a script， some kind of file。



![](img/ab0653c53ea045cc12c2f32369572f4a_36.png)

And you can use the templates for this as well to make things easier here。So guys that's it。

 I hope you liked it， if you have any questions or concerns， you can ask them on our course forum。

 and let's go to our next class。

![](img/ab0653c53ea045cc12c2f32369572f4a_38.png)