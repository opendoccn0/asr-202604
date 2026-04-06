# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p94-P94-创建自定义指标--BV1bjAgzAEAg_p94-

Hello to all students。Another class here today。Let's do it， let's study another metric。

 but it will be a little different， we will be using personalized metrics， that is。

 you will create your own metric here in your system。And our Prometheus， he's going to get her。So。

 here in our metrics we have those that are predefined by the system。

So these are metrics that are already ready in their results。Okay， but in this case。

 we're going to create our own metric。And show here our result here for our Prometheus。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_1.png)

All right， so let's start here。It's very simple， we need to edit our nodede exporter。

We need to use the Collector text file option and for that we actually need to create a directory。

Let's create a specific directory for this and change the permissions and create the files in it。

The files are standardized， they have to be in the correct order so that our Prometheus system doesn't cause any kind of。

Of conflict or error， so it is very important that you follow the formatting of our files correctly。

So let's get started， so let's also create a root directory here。

Let's create a directory here and see I'm going to call it text file。

 which is the default name it gives， but you can give it whatever directory you want。

But just so you know， Directory A is where they are located。Now let's create a file。

The file name is this one。Is the test okay？That's what's important， guys， you use this extension。

Which is the extension that our Prometheus system can read？You can finally work correctly。

So this is the correct expression， so let's create our file here。It's very simple。

 we will create our metric here and insert a value， OK， so it can be any type of name， metric， value。

 anyway， we only have two things that we have， that respect is our hashtag here。R sharp。

The tick tacto symbol， the word help in capital letters is type。Okay， that's important， why。

 because there is an order here。

![](img/39e0ba7fb227b7aa56a7868aa4b708fc_3.png)

Let's go back here at Darmetric， they all follow this order here， what would be a header。

 so to speak？An index， so to speak， for the system to know what is correct by name。

By metric and whether it is a counter or a gauge。

![](img/39e0ba7fb227b7aa56a7868aa4b708fc_5.png)

Did understand so all of this has to be just right。So here's the name， the name。

 you can write whatever name you want， but it has to be all， all linked， so to speak。

It has to be underlined here。So you put whatever name you want。Then the file name。

So you put whatever name you want here。This is of little importance here。

 I put the file as a test and here in the type field I put metric for testing。

It's here in the end it's like Gage， Why is it important for our system to know when searching？



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_7.png)

We see here， the gauge counter appears here。So， we can know。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_9.png)

So you need to follow this formatting exactly。Put it here。This is really a space。

In the word gauge or counter， as you can see here。

![](img/39e0ba7fb227b7aa56a7868aa4b708fc_11.png)

In order to appear， if you don't put it in， it will work out。

 but an error will appear here as undefined OK， so it's important that you follow it correctly。

 there really is formatting and here is our name metric test。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_13.png)

![](img/39e0ba7fb227b7aa56a7868aa4b708fc_14.png)

The value equals 10， it will appear here later， test metric value equal to 10。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_16.png)

Just that okay， but it's just so we can do a test， Nothing more， so let's edit here。Save。Saving here。

 we will change the permissions of this directory here。For our Prometheus system， it is important。

Otherwise he won't read it， so it is important that you change the user。

 the permissions here are fine， and let's edit our node spotter。Why。

 because this directory we created here is not configured， it is not indexed。

 let's say so for search， so let's create it here， we will edit our demo in Note Explorer。

It is important to work with the demon。Let's edit our Explorr demon。Services。And let's edit here。

So here you can leave it the same。We have to get our collector back。

Let's edit our beloved Collector here。Let me delete it here， I put the entire link。

So it will stay like this here。The full directory of our Note Explorer binary。

And here is the difference， which is the two dashes collector directory。In other words。

 it is the directory where our customized files will be located。

The directory we created there in Prometheus file。That's why we created this directory and set the permissions for the Prometheus user This is important。

 otherwise he won't be able to read it， he won't be able to read it。

 he won't be able to access it and consequently， he won't be able to export it here。

 our metrics Okay that's it then， so it's important， you put whatever directory you want here。

 I put it in this directory to leave a pattern。It is good too。So that's it just saveve and exit。

Remembering that all these files and codes are there in the file for you to follow step by step。Well。

 we edited a demo， we have to reload it。Every time we change， we will do a reload。It's a restart。

 it's our node Explorer， right？So we have to restart， see how the status here looks， you're running。

 you're important。Be very careful with copy and paste here it is look。

 see if there are any broken lines or anything otherwise it will get here All right， here you go。

 the binary calling our collector here。So all the files now when you put the text file here in this directory。

 it automatically。We'll catch them all； you don't need to change our demon anymore。

 it will stay like that。

![](img/39e0ba7fb227b7aa56a7868aa4b708fc_18.png)

Okay， let's open our metrics page here。I think it must have changed by now。

 let's give here the clear your cache， press control F5， and it is the word test。

Let me see how big it is here。Have you already searched， see？

The text Sun C Have you already looked here？四。😊，Prometheus， so you already got our file。

Let me see here， our metric is down here。I don't know if you can see it。

 but it's down here and it's already there。C， here you have the word help textext metric。

Because it is important to leave metrics read from the file。He speaks to you here， look。

So this metric was red， was it caught， it was， it was， it was caught from our file。

 which is our file in a test that we have here。Okay， so you can click on thesis。

 any type of metric and file in Playmetrict Test and here is the metric Test 10。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_20.png)

So that's why it's important and it will be here with our name。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_22.png)

So what's our name？And metric test。Let's see here。From our archive。

 let's look for the update test here。Update your page here too。It's important。Let me see here。

 Let me see if you've already searched for test here。Test metric。I think it's just metric testing。

Here。😡，10 here is our table。So here it is a 1， since there are only 10， there is only one file。

 so I don't have anything else， but our test is already working。Both in table。Hereat。

 in the numbers themselves and in the graph。It's here R line 10， right？So guys， that's it。

 so this is the custom part。

![](img/39e0ba7fb227b7aa56a7868aa4b708fc_24.png)

So let's now create something a little more interesting than practical。

Let's create a file now Okay it's a Shell script， it is important to work with Shell script and let's create a directory so we can determine the size of our directories；

 It's an example， remember that here at NoNo there are several scripts for you to use for free。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_26.png)

They are completely free and licensed， so you don't have to pay anything。

And here we have several types of files， so we have scripts for VMSSD， we have metrics。

For database part， specific systems are apt。Anyway， here are a bunch of scripts。

You can create any of your own； there is also a database on the internet。

There are several types of shell scripts for this。Apppt info if you use Uuntu Ser， monitoritor Uuntu。

 Debian System， etc from our PACman。If you come to work with our Arch Linux， among many others。

There's one here， the red Hat system is here， some types of scripting systems。

 I'm going to use our director size here。It basically means you determine which directory or folder directory。

 in short， you want to know its size。So if you have there， there are several HDs on external HD PenD。

You want to monitor its size， monitor to see if it really doesn't match our size。

 then you can use it here OK， let's use it here then in our tests。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_28.png)

Well， we have to make some modifications； Let's create another directory here where our shell script will be stored。

So one thing is the Shell script， another thing is the prompt file， they are two different things。

So let's go， I'm going to create our Shell directory。It is important to store these scripts。

Everything is organized， everything is fine， and let's create a directory， a script in it。

So let's put our directory here and do an LS and a PWD here to prove that the directory promised the。

Shell and let's create a shell script here。Be very careful when copying， it's in our copy and paste。

It will basically take the size of the directory you want to use and show it to you。

M bytes that's basically it， okay， this is the part of the script。That's all。

These are comments and how we use the useful part as here。

So here it has the help and the type that I told you that it is important to leave the help and the type correct。

It's the same here our counter right， depending on the metric you are going to use Here is some help。

 our metric is this one。No directory size bytes。So this is the name of our metric that we will copy here and then search for here。

And here it is， look， this is our Shell script command itself。

 he will use the do command and will see the size of our directory。Which directory， anyone right？

And a directory that you will have to specify when running this shell。Is our shell script okay。

 so for example here， he gives an example of the varlib to Prometheus。

 which is the size of the directory。From your Prometheus database。He has a database。

He has a storage there， so we will monitor the storage size of our database， of our system of。

R Prometheus That's basically it， but as I said， you can monitor any directory you want。

 you just specify here the full path of the directory to be monitored。So here it is。

He will use our directory here。Will he replace it with the right name。

 we can search for metrics in our Prometheus more easily， so that's basically it。

 let's save and let's exit。It's here， shallll we leave it executable。

 then give a CH+ X and the name of our script。So how can we do it， shall we call it through bash。

 or it could be a semicolon？There are two methods here to call baash director size。

Let's test here and we will use our gauge here。Hey， let me come back here。

 we don't have Ga or sponge。This sponge， it is important for us to be able to use our metric correctly。

So that it doesn't change anything in our file。So I come back here。

It will use our Sponge command and create the file automatically。The file name is this one。

 directive size。是。😊，And it's there in the directory we created in Prometheus。Text file。

Just to come back here。Then it will create a new file called directory sizeize。Okay。

 so you don't need to touch this file。The Shell script itself will put the information here and rewrite it。

It will write the values to our Prometheus， capturing the metrics。

But we need to install this package。Let's say that our sponge。It is not installed by default。

 for Ubutu systems or red Ha system， it doesn't come installed， so for Uuntu it's easier。

 we have to install the More UTLs program， which is this one， O more UTLs app installs apt。

 get install UTLs。Watching Red Hat is a little more complicated， you need to install EPL。Okay。

 so let's install our EPL here。We need red hat， red hat， fedora， and short Linux。Anyone install EPL。

Then we will install， we will enable CRB。Then we will install more UTLs okay。

 so it's a little more boring。Install here， are you going to install via Apple？Can CRB apply it。

 enable it？So let's do the installation here so we can install this sponge。

 which is a better program。Then me。This one is already great。Okay， let's test it now now yes。

Now let's come back here， Best directory size is the name of the directory you want， the name。

 the directory you want。VAR LibB Prometheus， which is our directory where the database or data is located in our Prometheus。

Let's call ours here。Our sponge sponge。And let's create our Prometheus file。

Text file is the name of the file， not him， he doesn't exist， but he will create， okay。

 he creates it for you。Put the name here， I'll call it direct size。It doesn't exist。

 but it will automatically create it， so it will run the Shell script。

 it will get those metrics and those text formats in。Are you going to play our file， right？

And which directory will it analyze， this one is LibB and press enter？

It can't give any kind of error or message， basically it's there， you press enter。

 it becomes invisible。It doesn't show， it doesn't return anything。

But if you use one with a CA command， let's see here。

Give a caaman in this file here it has already been created and configured correctly Look here。

Here is the direct size。The metric is here is our metric。Here is a Prometheus directory size。

Here we have the size of our Lib directory， which is 43 mega。

So it's not much and it's already there in ours。

![](img/39e0ba7fb227b7aa56a7868aa4b708fc_30.png)

In ours Prometheus is clean Cl your browser cache here too。

 clear your browser cache and let's get the metric。Let's get it here。Look at him here。

Is it working yet， We already found it。 Do you see here。So here it is， look， directory。Prometheus。

So our metric is already working correctly and is already correct。

 that's why it's important to leave the help， the correct type。Come on。 Let's go back here。

Look at him here， nope。四。😊，Is it already？So it's working properly now， excellent。

Let me also leave the information here in the diskspace user section and our file here look。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_32.png)

Here is our file。

![](img/39e0ba7fb227b7aa56a7868aa4b708fc_34.png)

This is it， Look， do you see what is shown here and shown？Opa here， for you to see， yes。

It's important you， what is this metric？Then you can specify this metric is the space of the X directory。

 Prometheus or some other type of important information。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_36.png)

Sure。We have a little problem， it is not running constantly that's where our beloved cron tabab comes in。

 so we need a cron tab for this to be able to enable That's easy there it is If you saw our crrontab lesson there you do a Z。

Okay， let's run the entire command here。Let's have it run one by one minute。Okay， that's important。

So you didn't see our crrantab lesson。Go back there， go back and review the。

It will run every minute Okay so here it is， so every minute it will be taking the metrics from the directory and running our She script。

Okay， but then you define the time。One minute， half an hour，1 a。 finally。

 what do you know so here in minute， hour day， I think I think month。I don't remember。But it's here。

 so in the metric， one minute here in the field， one minute， it will run the script every one minute。

 our bash command。Crash the entire file name。Including the full path to where our Shell script is。

The directory you want to be monitored。So if you want to change the directory， change it here， look。

Then you can put whatever directory you want。Okay， I'll promise you the same spams。

 which is our little program that we installed in the file。To be created， which is the director size？

I'll leave this one alone， okay， I won't， I won't touch the file。

But if you want to create another file， you can。The important thing is that our Prometheus will always scan this directory here。

So he will always be reading all the files。Autoomatically， let's save and let's exit。And that's it。

 save and exit， and let's see Cat here。Let's see the logs。Log。Let's see here 17561758。

 Let's see if it will run our command here。Just wait a little bit。

 it will start running every minute。So let's see here if there is any type of error， it shows it。

 otherwise it will show the command being executed。Our Chron tabab， let's see。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_38.png)

Let's wait here for a minute。So the crron tabab will always be generating the metrics and will consequently be feeding R。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_40.png)

Prometheus， and we will have a graph in the future with the data on the size of our Lib directory。

Here it is already working。It's important for you to see it， it's in your Kab logs。

If it actually worked right， then that's hugely important。So here on my blog it already worked。

 so every minute you can see one by one。It will be running this script here and it has already run。

 Okay， and we can see here what the"，Our file has also changed size 49-15-200。

Let me see what the last value was here。Let me see if I can find it。Let me see the value here。

0439 then it has already changed， Can you see， is it running yet， okay， yeah。

 this value here changes constantly， it's always increasing。49-15-200 All right， so it's here too。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_42.png)

![](img/39e0ba7fb227b7aa56a7868aa4b708fc_43.png)

Let's see here。Let's see if it has already generated any different value。Let's see here in our Qran。

1800 has already generated。

![](img/39e0ba7fb227b7aa56a7868aa4b708fc_45.png)

Not much has changed， but anyway it was generated too。

 so it's important the values in our graph will always be here。You will have all the graphics here。

Here are our values。So guys， that's it， so it's a way for us to be able to customize our metrics and find what we want。

Remember， you can do this with anything， practically with databases with any type of metric that is not here in the standard。

 you create your average with the help of a She script and cron tabab。So guys， that's it。

 Is that okay for you？The link here， but some scripts are ready for you to use。And that's it， okay。

 if you have any questions or concerns， you can ask them in our course。



![](img/39e0ba7fb227b7aa56a7868aa4b708fc_47.png)

And see you later。