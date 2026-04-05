# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p48-P48-使用临时命令--BV1bjAgzAEAg_p48-

Hello to all students。This time we are going to talk about the commands that we are going to execute on our host machines。

Here we are doing our management and we call it ad hoc or ad hoc， which are our。

Commands that are made by our football。So these are commands that you can use to perform various commands。

 create users， run scripts， anyway， everything you do on a machine locally。

 you do all of this remotely via Ensemble。The commands。

 obviously they require that you already have our communication working。

We basically did the tests in the past classes and they follow a syntax。Here in command， for example。

 our Anible， we have our options here， which would be ours；

 the options we will use would be our modules to execute a task on a specific host。

Or on all specific hosts。And some arguments that should also be made using the word X。

So this is our syntax Do you remember to be in the Ansible directory so you can always run it smoothly？

It's the simplest test we can do； This is what it means to do communication tests via ping。

 but through ansible。No， no， I couldn't see ping from the system itself。

 from the Linux operating system， so how does it work？Use the word Ansible， call the command minus M。

 which would be our module。Called Pingweb 1， which is the name of our host minus1。

 which is our web user one that we。Created the same username with the same host name as the machine。

So this would be the simplest and most basic command we have， which is the test command。

Our communication via Ansible。I didn't see the ping we did in the previous classes。

 so here we are already running ours in practice， Ansible commands via remote。That alone is enough。

Press enter and let's see if it is responding or not。So here's Ansible Pingwe 1。Not responding。

Let me see。Could not as only。Let me see if you're not responding。Here， our ping there。

 if the communication didn't work， you need to see what happened。



![](img/856a56b4f6315743d864a81ad1c701f2_1.png)

So， in my case， if necessary， put the nomenclature correctly。CfG， sure。



![](img/856a56b4f6315743d864a81ad1c701f2_3.png)

If you need， and do the tests before pinging， for example， ping a web one that is working or via SSH。

Once this is done， we can now run the same command and it will work。Look here。

 WebM gave the format a success sensibleible fact， that is， what kind of？Let's say。

 what kind of command did he run？He ran the command from our Python and our discoveryover which are already running the Python binaryary end。

The ping responding is pong， so I sent a ping， it's received as pg ping pg， so that's fine。

I pinged it and it answered me， so see if it will fall and it will appear in green。In other words。

 the color itself already helps， so it's the same thing， just for others。

Then Web2 ping2 Web2 that increases my other machine。And so it goes， debug， debug。

It's a debug user too。We have four machines， four hosts debug user debug。

And DB user 2 on DB2 machine。Exactly。So everything is working here。

You can also see the difference between Debian and Ubuntu systems；

 you can see it here on Debian systems we have our Python 3。And here we have and here。

 we don't have here from our Midwest system， from Red Hat。You can see it's different， the result。

 so you can see that each system really has its own， its own particularity。Even in this。

 it is different。So you can see that our result here is different。

But they all have communication ready。So， once that's done。

 you can even run this on a monitoring system， it also helps， for example。

 in the Zabic system to help with communication rather than monitoring itself。From them。

 so once that's done， we do it， what are we going to do？We can also do the test。

 people with just a single command。So instead of you putting all the systems here。😡。

Web1 debug Web 2DB2 you can do just a single command， like， for example， are anible。Ping or ansible。

M。 sure Ping remembering to run this disease command in the Ansible directory。Okay guys。

 this is important， just to remind you。So this ping minus minus。Penguin。

 we're going to paint all our faces at the same time。So if I have 100 faces。

 it will pick all 100 faces， remembering that the hall in that nomenclature of our archive is something that is there at the very beginning。

So that's exactly what he's going to use。So this haul， it will take everything we have here。

 a small problem that we will。Have to make the correction； I am running my user as rude。That is。

 if I were to give the command here。In other words， who am I， I am root user？Look here。

 and I can run this command here， ping， or it will run as rude user。And obviously。

 UR faces will remain on the WebADB2， Web2 and debug the root user。

Is not enabled via SSH we only enabled our common user， which is Web1， Web2， debug and DB2。

So once this is done， it will not be possible to test our ping either because it will use as user。

Root， but we can fix that。No problem at all， so how do we make the correction？

Just run the SSH copy command again。So let's go back to our home directory of our Root user。Okay。

 let's go back to our root user。Give me a CD here， let's go back to our user， our Home directory。

 because we need to get the SSH directory。Which is our SSH Hi directory？Once this is done。

 let's run the SSH copy command again， the copy we made in the last classes。

Then you just run the same command， but with a root user configuration。

Remembering that these commands are available for you to download and follow。

Then you just run the same command that is already running here， then run this same command here。

 what did we use Web1 Web1， web1， so let's use as Ro Web1。Enter the password just once and that's it。

And do this for all machines。But remember， people， this is not cool。

 it's more about monitoring issues， then yes， I suggest you do this。

 because with just one single command you will be able to do everything at once。

Our Webweb 2Dbug will also do as well。We will also save and it is our DB2 host。B2， just right。

So the same thing we did in the last class we can do with Root user or any other user。

 another type of user， OK， so here we have the rootot user enabled in our common users Web 1， web2。

And so on， once this is done， now run our command again。So let's go back to our Ansible directory。

 shall we？PWD check that you are actually in the directory you configured so we can get the file。



![](img/856a56b4f6315743d864a81ad1c701f2_5.png)

Which is our default？Remembering that if necessary。

 put the complete nomenclature in your CFG or even put the file。

Complete route or the name of your user if necessary。



![](img/856a56b4f6315743d864a81ad1c701f2_7.png)

Exactly， so once that's done， let's run the same anible minus M command again。By Maria Ping。

When cleaning the screen。So this is the command to test everything。Look how cool。

 just a single command We have already run everything and remember。

 this command is just so we can test the ensemble communication。On our host machines， okay。

 so once that's done， we now have our communication ready for us。Be able to run our anible。

Remembering that this ping is in front of the ping on our Linux system。

 this ping is the communication from our ansible directly to the host machines that we are going to do our。

Proper management So that's it guys， I hope you liked it if you have any questions you can ask them on the forum of our course。

 it's on our platform that you are seeing。So that's it and see you later。



![](img/856a56b4f6315743d864a81ad1c701f2_9.png)