# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p125-P125-启动EC2实例--BV1bjAgzAEAg_p125-

Hello to all students。Okay， after you installed Terraform， the binary on your operating system。

 let's now do R。Initial settings and the first thing is to get our access key credentials and our secret password that we。

Showed there in the AWS class， so you have written down the codes there。Now let's register it。

Here on our machine， so there are basically two ways。There are others。

 but basically there are two ways we can work with these credentials。

 one is you authenticating and configuring every time you log into your machine。

Or do you leave it stored permanently on your machine？

This makes it easier when you are always logging into the machine。

When you log into it and or when the machine is restarted。Anyway。

 your password will always be saved inside your machine。

 so these are the two settings that I think are practical， because they will always be saved。

And the other one， if you want to use it sporadically， you can also use it。

So let's start here sporadically first and use Export。This is the one that will use our credentials。

So put your ID here。I'm not going to show my code， obviously。

But here you will replace it with your code， this is our variable that we have to use。

 and let's use the export command， then you press enter。And we also have the secret。

The secret key is that hidden key that AWS shows。I hope you saved it too。

Then you will put here the replace this part here。And you will enter your secret key and press enter and that's it。

 you can now use it or as I said。Leave it permanently saved in your profile。

Linux has the advantage of being safer and more secure than Windows， for example。So by default。

 I will work with the root user。Me is Ru user， and if you come to work with more than one user。

 this is one of the questions that some students have asked me did。Quite a lot I have， I don't know。

 five users， three different users there on our AWS。

That is those common users with restrictive permissions。

And I have here just a single user on my Linux， then you create the same names to be able to help on Linux with users that are there in your AWS。

This is a great advantage that we have compared to using other systems， for example， with Windows。

 so this is the big advantage of working with Linux， even if it is virtualized， OK。

 so that's one of the reasons。I especially preferred working with Linux than with other types of operating systems with the。

Terraform so we can manage our clouds。Even if cloud is a Windows， for example。So I think it's better。

 we use Linux for this and other reasons that we will see later。So let's use our Bsh RC here。

So our file。This one gives a command LS minus LA and the RC is this RC。Ours， our user profile。

In this case， I'm using the rootot user If you come to work with another user。

 all users created in Linux have a file。Basherrk orBsh profile， depending on your Bsh file you have。

Is your profile correct？This depends on each user。So I'm going to edit my BshRC， so let's come here。

 ViIm uses its BshRC text editor and here are all our user profile settings。There you go。

 you will enter all your credentials here on RWS Okay， I'll leave it here。Here look， that's it。

 you save the file and exit。And it gives an in at6， restart your machine there。

 every time you work with aWS as the root user， you will already have access。Saveed。

 then you don't need to define it every time and use the export command every time whenever our terraform is going to work。

 it will always work with these credentials here。So if you have other users with other codes。

 then you create it on Linux。Users preferably with the same name， OK。

 the name that is there in your AWS， and put all the codes in it。

Then each user on your Linux will match exactly the same username there in the AWS profile。

And each user has their own password access。If it becomes a larger infrastructure， let's say， OK。

 so that's with them， as I said， it's one of the great advantages of working with Linux and instead of working with Linux。

Okay， it's with Windows。So that's one of the big advantages， you have this total performance。

 so that's it， replace the code here， I will replace it， I'm not going to show it to you here。

 obviously for reasons of logic， saveve the file and give it a reboot or reboot your machine。

Once that's done， let's go back and do the configuration tests。Our terraform， here on our Linux。

Coming back， here are the credentials， they are ready and now the next step is to create our structure。

In RR Linux。Our folders and let's create our files so first thing use a quality eyed。

 Use an IDE you like， for example sublime， vim or Viual Studio， Adamom Id。Any odd want， okay。

 but I'll use a quality idea that you prefer because we're going to work with several。

As I said at the beginning， with several codes， several files and all our infrastructure will be。

Based on codes， so this is our logic of using our terraform。Okay。

 so the first file we have to create is called FTF。Our default extension that terraform works with。

 which is created by Corp， which would be a configuration。Language which is HQL。

So all files of this type end with the UTF extension。Of course it is a declarative language； that is。

 you write your infrastructure and terraformed does it？Well do as creation。

 he will turn around and do everything else。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_1.png)

Okay， so you declare something and he goes there and creates it。

 so I created a passion here on my Linux。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_3.png)

Okay， let's go， I'm going to create a folder called Terraform。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_5.png)

![](img/19cbefdd11a3bbfe492c09b41e430aa3_6.png)

I created a folder by entering it here through the terminal as well。All right， PWD。From the reform。

 he has nothing， okay， it's empty。So let's do the creation now。

So first we're going to create a file called P and the first thing we're going to do is create。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_8.png)

Open your eye， use your eye。I'm going to use a text file from Linux itself， which is enough。

This is the name of our file。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_10.png)

The head of our first file to be configured。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_12.png)

Let's open it here。Let me access it here。In my file， markers。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_14.png)

So the first thing we're going to do is put his name here。At TF Point。Well commented。Put two，2。

Two spaces。Two bars inverted。Now let's put our content， we have several ways to place our content。

 we have many options， many codes， many options， variations。Okay， but let's just put two codes。

 one which is our provider， which would be the name of our cloud。AWS， Google Cloud， Azure。

 DigitalOcean or Virual Box itself， if you see virtualrual Box or VMware。

Which is also possible and also the region you are going to use In this case。

 Oz has regions all over the world， but check which account is yours。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_16.png)

It is allowed。Here I will use the Sao Paulo region， which is Sa。Traccingo is。

 but you can use any other region of your preference coming here from the United States。

There are several here， there is one here in Asia， but choose one closer to you。

 obviously to achieve higher quality。I'll pick one here。So take the sawaw East Code 1。

 which is your region code。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_18.png)

They all have a unique code。So these two things we will create our code here。Just three lines。Then。

 ProVdor AWS As I said， if it's another one， if it's other clouds。

 then you have to see what their name is。Use Oz Azure has Digital Oceancean， it has Google Cloud。

 it has several types of providers。Terraform has it for many providers， many， lots of clouds。

 it is already being used there。And our region， As I said。

 I'm going to use the one from South America， which is the only one that is from Sao Paulo saw。

 there is a certain code that is ours here， Os。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_20.png)

There is one， each provider or cloud has its own type of code。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_22.png)

So you need to see what your code is。Are we going to use our AWS， I am using my free account。

So if you also want to use a free account， follow what we are going to do step by step。

Used to avoid costs in short， to avoid costs， if you don't want to have it， that's fine。

So let's go then， let's continue here then。We have already configured our provider and our region here。

 we now need to configure our resource syntax。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_24.png)

What do we want to climb Will we want to spin up an instance on a virtual machine called each provider？

Cloud has your name。Each one has its own name， but the logic is the same；

 do you want to upload a virtual machine to a server？That's basically it。

So here on the site we have our types of virtual machines， which is our provider。

There is also a name， right， that we have to put in the type that would be an instance。

And besides that， we also need our code， which would be the code for that virtual machine。

So this is in all clouds。This is also a concept that all of them have。

 they all have many types of systems that you will want to use。No， Amazon's is no different；

 we have thousands and thousands of operating systems for you to use Linux， Windows。

 firewall servers。Okay， there's a lot of stuff， there's a lot of stuff， and they are here， look。

 let's get to the point in case you don't know， stay。Copy the word I accept here。

You're going to enter the dashboard page， right？S2 standard， All right。There you have our zones。

 I said it's from South America。Sao Paulo。There we have our instances here， here on the left side。

 instances， here we have the images tabs。Let's see it here in pictures。

 the images are the images of our systems to be used。We need her code so we can put it in ours。

It's our terraform， this is mandatory， so there's no way you can guess。

So let's see it here in pictures， that panel there。Let's see here images in Amos' catalog。

These are Amazon Linux。Images。Here are our catalogs。And as I said。

 we have a lot of Linux images for us to use； many， almost all of them have more than 8000。

This number is constantly changing， so there is even one for the community and one for the marketplace。

So there are several， but not all of them are qualified for you to use for free， Cu。

Need to see this class I'm doing is a class that was recorded。

 but it's important that you access it when you want。Are going to do。

 so that's because it can change， the version can change， it can change， Amazon may want to change。

Take this type of system to the free level。So all of this could change。

 then you need to access your ACE dashboard and see which images are eligible for you。

Be able to use There is usually always a Linux machine， there usually always is， like Linux。

 it's free， so they'll usually provide it to you。But it is available for other systems too。

 like Windows， but then I don't know if you have to pay later。

 so you have to be a little careful with the free level。

Then it will show you which ones are free for you to use。

 so you can also filter was what I recommend。Come here， look， and let's filter only the free tier。

 okay？Linux categories and 64 B system types。Here is X86。Then there will only be this one left。

There are some others too， but basically they are the most used ones。It has decreased a lot。

 so here are our systems that we are going to use。I will be using a newbuuntu server。

 it's a very good system。The server is a very good server system， I use it a lot。

 and here is our home code。Do you see here。It's a unique code Okay guys， take care What about X86。

 there's one for arm 2， but I'm not going to use it， so here it is Amy and this code here， look。

And each of them has a unique code， so， as I said， when taking this class。

 check what code you are going to use。So go to your page， your dashboard， your site， your AWS。

 and check your code。Region because if you change the data center region。

 the code changes completely。So this is a unique code， it's not even ours， it's our cloud。

So let's see here， copying is important。Copy it， I'm going to use02204。And also one more thing。

 maybe it changes from time to time， the versions here。

 so it's always a good idea to check the Amy code。Sometimes it can。Sometimes it can change， anyway。

 it may not stay the same。It's important to always check the code and there's no way we can guess。

 as I said， so whenever you come here to their marketplace and check the code。

 maybe that's why we'll put。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_26.png)

Now our resources， we basically have two things， one is the type of image that we already talked about and also the instance。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_28.png)

The instance is also something else， we have to tell you here the type of instance we are going to use。

What is an instance， instance and the type of system you are going to use as hardware configuration？

We have chosen our software， which is our operating system。

 and now we have to choose the type of hardware this is where the restriction for free accounts comes in。

I don't know if you'll join and AWS will still remain free。For I don't know how long。

 but they have been there for many years， but I don't know if they will continue in the future。

That or they will start charging。But anyway， we have the various instances here。

Let's choose the lightest instance。The weakest， let's say， the weakest instance。

Just so we can learn how to use AWS。 What about our terraform， so let's use our N2 here。

 which is the weakest version and it keeps increasing， right？

Here we have several types of instance types and the bigger it is， the more hardware it has， right？

For example， MSG is already quite a lot， it is already much more expensive。

It's a much more expensive configuration， expensive processors anyway， so it's pretty cool。

 we have several types of legal processors here， so all of this has a cost。In this case。

 until this class is recorded， the free part is restricted here， obviously。Let's use our T2 micro。

There is a warning here。Look at your documentation。

I'm going to tell you this link so you can see if it changes， unfortunately it might。

 things change very quickly and constantly， but as long as it's free or maybe the cheapest you can get。

So that you don't have any type of very high charge。So here is your documentation。

 if you read on for more details， be careful not to use and incur charges like I did。These。

So here's the T2 micro。This is our code that we will use as well so there are two codes here we have to look for。

 which is the instance it only has one CPU， there are CPU credits here， for now its RAM memoryory。

 one gig is very weak。A very weak virtual machine okay， it's not big， it's really， really weak。

 but it's just so we can learn Okay， we're not going to use the cloud itself。

 we're just going to create our instance in this class so we can learn。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_30.png)

How it creates So with these two codes here， our home is the instance type。

Let's go back here to our code and create and finish creating so here we go so let's put it here。😡。

Let me show you our code here。About source。So here it is。

Very easy here we have our source AWS instance， which is our instance。

That's the name we're going to use。Example Ser， this name here has to be unique。Because this way。

 if we want to change our instance， it is possible only by name， otherwise it。

We'll create another instance if you change the name。Here we have our home。

 which is our code that I just got from our Uuntu server。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_32.png)

![](img/19cbefdd11a3bbfe492c09b41e430aa3_33.png)

Do you see this code here？

![](img/19cbefdd11a3bbfe492c09b41e430aa3_35.png)

And me and this is the microphone here。Where did I get this code from It's here look， then。

 as I said， there are still several types of codes， OK。

 but for free or lower cost use this would be the nano。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_37.png)

Intel， but Micro is also allowed until then。So far this recording here is fine。Then just that。

 just this here， you can see 1， 2， 3，4， 5， 6，7 lines。

 it's enough for us to be able to launch an instance usingterraform through our AWS。

 then everything is documented， so， like I said everything stays， everything is very well documented。

 very clear and configured so that we can work here。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_39.png)

In our infrastructure。So let's go then， save your file。

 and now let's start now we created our PDF file here and now we're going to do it。

Our terraform initialize。So what does our first file type look like？

So let's start with our terraform in it。Let's go then，terraform in it。

 terraform in it is a binary that our terraform will execute and it will create a。

Code structure here。It will create other folders， he will basically do a checkup。It will log。

 it will create several hidden files。Let's go then， let me show you the in so we can put it in。

It will create multiple files， as I said， several hidden files， files that we will study later。

 later， so there are several files， it will even create a folder here with a hidden folder。

A hidden directory， and let's basically get everything ready for our terraform binary。

So let's see here， run LS and there we have our means where we created our hidden directory and our log。

HQL， which we will study later。Okay， this is basically a record of information in our downloaded provider code。

Which is AWS Later we will study this here， but just so you can see how it works。

So it's more or less similar， more or less similar target。We run Gi in it。

 it starts hidden folders and makes the initial configurations。So the logic is more or less the same。

So our next step， besides in it， is plan。So let's go then，terraform plan， what would this plan be？

That's the plan， it will basically show you terraform what will actually be changed。

Changed will be included， excluded， modified， so it's a great way for us to be able to check what's going to be done before we can actually execute it。

Fact at our instance。Or better， or execute our plan。And press enterter。

 it is also very similar to Git。Its logic is very similar to Git， for example。We have it here。

 let me upload Terraform plan here， so let's use the createate command。

 then it will show you what will be removed， change。Or added plus sign following logic。

 something will be created， the minus sign is something that will be removed and the Tilde sign is something that will be modified。

So that's the logic， so， as it is our first execution， first creation。

 everything positive here we will create everything。Do zero， we have nothing。

 so let's create everything here from scratch， all positive C。Let's create a lot of things。

 let's create our home， our code。Let's configure other things as well。Okay。

 the type of instance that is important to have two micros， then we have other common ones。

 such as private address。IP DNS， Public address。After the apply， okay。

 after the apply that we will show you， source among many other things。So look how easy it is。

 how it makes things much easier with just a single click。

Then he asks you if you want to continue with our application。So let's go then。Then terraform apply。

Now comes the final part， now let's execute what we did。In other words。

 let's now create our instance。Then he will ask a question。He will see you again here。

And you will ask， do you want these actions to be approved？You can't go back later。

 so if that's the case， but if not， he'll stop right away。So let's go then。Yes。

 then he will create it in aWS here create。He is already creating our instance here through our terraform。

So we are already putting our creation into practice here。

 we are already creating an instance on our AWS。Look how cool here it is already uploading and then we will go to our dashboard and see it created。

Okay， this is cool here。It doesn't take long， usually just a few seconds and it has already been created successfully。

Do you see here， So he creates， creates， creates。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_41.png)

It took 26 halves here to be able to create it， so let's go to our dashboard， Let's go back here。

Let's take a look at our AWS Instances dashboard here。Look at him here。It has an ID code of 0。

27 ending in 27 here look， it was created successfully C so our first experiment has already been successfully completed。

 here we have our first experience withterraform， creating our structure using code。

Here is the DNS Public IP address。The area is fine。

 which is where everything is fine Look how cool Linux is now working perfectly here。

We chose a Ubuntu server and it's already working。If you want to make any kind of modification to your code。

 you can do it。It is unnamed。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_43.png)

Look here， Okay， so let's edit the name。You can edit here too， but let's do it through code。

 which is cooler。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_45.png)

Put our tag here so it's easy for you to understand。Tags would be your settings tags。

So name is one of them name， right？

![](img/19cbefdd11a3bbfe492c09b41e430aa3_47.png)

Herear the name Okay， we have other tags too， but the main one is the name Uuntu T。Save the file。

Change made， save the file， so this test is what will be shown here， which has no name。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_49.png)

Let's see here again。Run apply again， then you don't need to do in it again， the plan。

There is no need for that。Will it show you what will be changed？

Uncle's motto was for you what will be change"，Then the name will be changed and the correct name will be added here。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_51.png)

So it's an instance that already exists； here is an instance that already exists by our name in our file。

How does he know this name here， it has to be unique。Otherwise， it will create another instance。

So this name here is the unique name of our terraform， that's the name。

 here is the name we will use in our AWS instance。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_53.png)

So once that's done， let's click yes and change the name remotely。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_55.png)

By our computer name， we change a gigantic cloud and RA AWS。Shall we update here， let me update here。

If I。Update your dashboard here。I think it will take a little while。

 Let me see here this updates through the hair， through the little button。

It's better to update the instance here。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_57.png)

Good test。四。😊，It has already been changed， this is through our terraform， so look how cool。

 so we made one， so in this class we uploaded an instance and made changes to it。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_59.png)

So guys that's it okay， we're going to have many more classes， stay calm， it's just the beginning。

 it's very simple for us to get used to working with our terraform in our cloud。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_61.png)

So guys that's it， I hope you enjoyed it， if you have any questions or concerns。

 you can ask them in our course。Sorry for anything， I have already said more， said too much。

 but it is important， the first lesson if you have never used terraform。

 is important to know all the details。

![](img/19cbefdd11a3bbfe492c09b41e430aa3_63.png)

And again， be careful when using free instances so you don't get charged。If you don't want it。

 here it is。As I said， the free form or the form is charged， but very little。

It depends on how much you want to use it。So guys， that's it， if you don't want to run it。

 you can stop right here。If you have any kind of fear， you come here， interrupt the instance。

Leave it still， so it doesn't consume or remove it。You can also remove it if you want。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_65.png)

But then we will have to create it again later。So guys that's it okay。

 let's go let's learn how to use that too remotely okay， it's just for you。

 if you want to speed things up so that you don't have any problems in the next classes， that's fine。

So guys， that's it， have you enjoyed it and let's move on to our next class。



![](img/19cbefdd11a3bbfe492c09b41e430aa3_67.png)