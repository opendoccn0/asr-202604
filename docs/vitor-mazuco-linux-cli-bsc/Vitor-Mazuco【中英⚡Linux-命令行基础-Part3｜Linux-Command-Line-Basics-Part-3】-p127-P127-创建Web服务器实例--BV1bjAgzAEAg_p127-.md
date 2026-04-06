# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p127-P127-创建Web服务器实例--BV1bjAgzAEAg_p127-

Hello， all students。Today here we are going to talk about our little update。Let's do it here In fact。

 we will just upload a simple web server with Apache and in it there will be a message。😡，Simple。

 the famous hello world， and then let's test our curl command。So here is a simple class。

 we are going to make some changes to our main file and we are going to do。These types of settings。

 let's go to also， also open the door， is not important for us to open the port in our cloud and access it remotely。

So this is the interesting part of our class， and at the end， at the end of the class。

 we will create our Gis so we can update our GitHub。For our updates here as well。So let's go then。

 so the first thing we're going to do is upload a web server here。

 let's create a simple hello world after running the command to be able to test remotely。

 our server is going up， our server， it's online， it's in the air for anyone to use。Okay。

 so it will run on port 80 with the default port on the web port。And then we will run our command。

 do a remote test to be able to access our instance。So let's use the same one。

 we will basically use the same file， let's increase it here。

 so the first thing is within our resources。Here we will add our user data here。

This user data is used so that we can use our instance， such as our data。

User that are basically executed on the first bo of our original instance。

So when you create your instance， then if in case you have any instance here or。



![](img/32db23635bab57f41f37d47f8e7fa6aa_1.png)

Delete an arrayse， it will now create new instances； this is important so that there are no problems。

Let's also create new security groups， also security groups， it's in the settings， output settings。

 input settings and everything else， okay。So these are new configurations and we will then do the tests remotely。

 so the first thing is to create our user data here。



![](img/32db23635bab57f41f37d47f8e7fa6aa_3.png)

As I told you， our user data is what we use to do our testing。Initialization。

It is important that you see it in the documentation itself。

 I'll leave the documentation there for you。

![](img/32db23635bab57f41f37d47f8e7fa6aa_5.png)

It's important that you take a look。The link there is the date of our terraform。

It is important that you read and see some optional features。So I'm going to use this。

 this concept of ours here。

![](img/32db23635bab57f41f37d47f8e7fa6aa_7.png)

So it's quite simple， it will be a command。It is a type of file that we are going to edit。

Command and everything comes down； Let me leave it a little bit longer。So here it is。

 would it be our user data， would it be a bash， so it's all going to beBsh。

 I'm going to do an update， then I'm going to install Apache 2。I am using Uuntu， so it's Apache。

Then I'll run his demon。For system CTL， then I will create a Ho world here。

 I will create an index HTML file with the famous Hello world。Simple， there's nothing special here。

 and when we run our query， it will run and we will see。Our hellello world。

 so this is what will be our user data， as I said， this will be our first setup。

 initial setup here when our files happen， EOF should already be used， especially。

If you have already made the script and our syntax that transforms it also uses it。

Also used in scripts that allow us to create multilined strings without having to insert the character。

 not all the time。So this part is important All right。

 we also have another setting here that we have to configure as well。It's there in the documentation。

Which is this user data replace on change？What would this be， is it set to true or false？

If it is true， obviously， and when you change the parameter of our user data。

 anything you change here in terraform。It will shut down。

 shut down our original instance and start a new one。



![](img/32db23635bab57f41f37d47f8e7fa6aa_9.png)

So be careful because it ends， it finishes， it kills， it erases everything。

 our instance and creates a new one， so be careful if you have anything。



![](img/32db23635bab57f41f37d47f8e7fa6aa_11.png)

If not， you can use it or consider it false， but since the data usage is only run for the first time when you create the machine。

 then no。Makes a lot of sense， so be careful about that。

Because the default behavior of our terraform is to update the original instance from the right location and not。

Delete and create a new one。So this is very important for you to know。

Because it has user data anyway， then this may all be lost。

 so since the data here in our user data is only for the first time at boottime。

So this process is important for you to know。So here's the warning for you to know。

RAAWS It does not allow any kind of incoming traffic， as I said。

 we have to open port 80 when you create an instance。

 it's either all blocked or input and output is all blocked， so you need to do this。

 free up the input port and the output port， exit door you release everything through the air。

 through logic， you release everything， now you only release the ports you really need at the entrance。

So for security reasons， you only release what you really need。

 so in this case it is a web port an Apache web port is port 80 by default。

Can this be changed It's possible to change， but let's keep the basics of our class here。

 otherwise there will be a lot of things for us to configure， so here is our resource， our instance。

Here we have the image， the instance type and everything；

 now we need to configure what our security is， let me come back here to Oz。



![](img/32db23635bab57f41f37d47f8e7fa6aa_13.png)

This one is security groups， so one is the instance and the other is our security groups。And here。

 as I said， security groups basically take care of the Ingress and Egress rules。

 so you can create several types of security groups。

Type of port protocol port that should open port that should close。

 so by default everything is closed， as I said， everything comes， everything comes close。

 everything is completely inaccessible by default， including through the AWS console itself。

Can't connect it。So it's important that you create entry rules and exit rules。

 this is important to be able to have full access。

![](img/32db23635bab57f41f37d47f8e7fa6aa_15.png)

So outside of our resource， outside of it。Let's create another group here called a WS Security Group。

And in it we will have all our codes here， so input rules and output rules。

Let me tell you that our code here is our resource security group， which is our。



![](img/32db23635bab57f41f37d47f8e7fa6aa_17.png)

Security Group， it's in English； Security groups are basically that。



![](img/32db23635bab57f41f37d47f8e7fa6aa_19.png)

Let's put our name instance。Our name here， Ser test。



![](img/32db23635bab57f41f37d47f8e7fa6aa_21.png)

Here we have our Ingress。It would be our entry rule； here is the entry rule， do you see here？



![](img/32db23635bab57f41f37d47f8e7fa6aa_23.png)

R Ingress， so let's open the door， port 80， which is the web port。Our protocol is TCP If I am UDP。

 you can also put our SID， which would be what you put or de limit which addresses。IPs will access。

 so you have to be a little careful because if it's a general thing for everyone， it's not good。

Block But if it is something restricted that only your company will access， for example。

 then you can put your company's IP address。But it has to have a fixed IP。

 because if you have a dynamic IP change it won't work， so you have to be careful here。

So everything is fine， everything is released even TCP Procol in Port 80， which is our Apache port。

 okay？Remembering that our web security is independent of our AWS instance。



![](img/32db23635bab57f41f37d47f8e7fa6aa_25.png)

They are two different things， as I said， one is our secret groups and the other is our instance。

So we can have several different types of secret groups and several different instances with different names。

 different， so what do we have to do now？

![](img/32db23635bab57f41f37d47f8e7fa6aa_27.png)

Index。Index what， In our instance with these security rules？So how do we get ourselves indexed？

We have to use a name called VPC Security Group。That is。

 we have to tell our instance and our S2 to actually use the security group ID。

That we will use here in that case， what is our name right。

 so we have to use our expressions correctly。So we have this kind of syntax。I'll show you。

This would be our syntax。So quickly， for you to understand。

 our provider would be the name of our provider。AWS Azure finally， we have here the type。

 which is the type and the resource type， for example， security group。

 which is the that we are going to use Security group， sure， in English。

Here name is the name and the name of this resource type。So in this case。

 here is our name and instance。Here is your attribute。

What is one of the arguments of this appeal of ours For example。

 the name or the name of the exported attributes you find in your list？So in this case here。

 how will it be？He'll stay like this， look。The WS Security Group instance ID of the instance is here。

If you change your name， then you come here and change the secret group。



![](img/32db23635bab57f41f37d47f8e7fa6aa_29.png)

Because we are working with a WS and security group security groups。If it were other providers。

 then there would be other names， okay， I don't remember exactly what Azure Digital World's documentation is like。



![](img/32db23635bab57f41f37d47f8e7fa6aa_31.png)

Each one has their own right， but in Owez it starts like this， OAWS Underline Security Group。

And you can use that security group ID D in our argument。Then you can use it as follows。

Let me put it here。Put it under our instance type， then put VPC underline security， right？

VPC Underline Security Underline Group underlineIDS。Equal， then you put it here in brackets。

Name a AWS security group。Group I。So here we add a reference from one resource to another。

Although our file is the same。It's not our main thing that is the same， but they are separate things。

One is the creation of the instance and the other is the creation of our security group。



![](img/32db23635bab57f41f37d47f8e7fa6aa_33.png)

So， as I showed you， one is the instance here is the other， our security groups and we have。

All other settings。We are going in part。We have IPs， load balancealance， among many other things。

 all fine。

![](img/32db23635bab57f41f37d47f8e7fa6aa_35.png)

So they are two different things， even though they are in the same file。So， here is our terraform。

 he will analyze all of this， it will analyze these dependencies。

 he will also build an interesting graph that we will see for you， soon。

 so we can help you see what our instances will look like。

And what will our configurations look like in our cloud？So our file will look like this。

Provider region remains resources。Here we go， we're just going to change basically here in our VPC。

Let's put our assignments here。A AWS security group。So this one is there too。

It's in the documentation itself， if you do a search， you can find the name of each cloud provider。

So it's interesting for you to see this， our user data， as I already explained。

 is also an initial configuration。When creating our instance is false， if you want。

 but our data is the logic as this。To use， write when it boots。

 otherwise it will destroy the old machine and create a new one。

He will also do this and will run here Aashash will actually run an Apache。

 a web server and will have a hello world for us to use。There to be able to see， that's basically it。

Finally， here we have our resources， our security group。We will have that by default， as I said。

 when creating an instance in your AWS， everything comes， everything blocked， all outgoing rules。

 incoming rules， you can't do anything， so you need to release the doors， so much for leaving。

 then you have rules to be able to release everything。



![](img/32db23635bab57f41f37d47f8e7fa6aa_37.png)

![](img/32db23635bab57f41f37d47f8e7fa6aa_38.png)

The graduate releases everything。These are exit rules。

It's the entrance you go to this really makes it more restricted。Leave it restricted。

 don't leave everything exposed to the internet， because when you upload your instance。

 automatically， will be exposed on the network。So be careful with that。So if you want other ports。

 you will see how to configure all of this。But port 80 is a simple port here。All right。

 let's test it now by saving our file here。We only edit our main。



![](img/32db23635bab57f41f37d47f8e7fa6aa_40.png)

In this class， so let's go then， let's make our graph now to be able to show， as I said。

 that it is A。Interesting setup。Enter the Dream website。I will。 I will leave you the link too。



![](img/32db23635bab57f41f37d47f8e7fa6aa_42.png)

Hear， O dream。It's cool， it's a HF language。He shows you the diagram here so you can understand what an example is；

 when you enter， it will always give you an example of a graph。

 so let's generate it through our terraform。

![](img/32db23635bab57f41f37d47f8e7fa6aa_44.png)

So saving the file here， obviously save the file and let's go then。



![](img/32db23635bab57f41f37d47f8e7fa6aa_46.png)

So it's a terraform breath for us to see。In the correct directory。Let's go。

Then taketerraform graphph pH。It will extract the code correctly。

 you just need to copy it in its entirety and paste it。It may seem a bit confusing， but it isn't；

 the graph copies everything， opens the brackets and closes them。Here it is， so copy our entire code。



![](img/32db23635bab57f41f37d47f8e7fa6aa_48.png)

He may seem a little confused， but he isn't。Copy it all and paste it here。Delete it here。

And stick it here， look。Look how cool there you are showing your diagram。Look here。So here it is。

 a root user。We have RAWS here。Our cloud provider。Here we have our instance。

 its name is Inst Ser and we have our security group here， which is the instance name。

Or you can put any other name， No problem。There we have our AWS provider here。

It's really quite simple， Age， our first class， but it's cool for you to see。

 a cool curiosity here for you to see how it works。



![](img/32db23635bab57f41f37d47f8e7fa6aa_50.png)

![](img/32db23635bab57f41f37d47f8e7fa6aa_51.png)

So that's more of a curiosity。And now let's go to our famous terraform apply。Apply。As I said。

 it's a GitHub like output， it will show what will go out， what will come in， what will be changed。

As we don't have any kind of。Instance will be created from scratch。So it's all positive。

 it won't touch anything。Here's ours。We only had our instance， our Amy， our code。

 and everything else。The real news is here， part of our security group。So let's open port 80 here。

A ingress。And our protocol 80。And our TCP protocol。What about our ego you have to release everything。

 Okay guys， no， our machine will not work for us to be able to install the machine and install Apache。

Otherwise， you will not have access to Uuntu servers。Having two microphones is not important。

 our instance here is to not generate many costs。All done。

Then clickYes and our security is created here。

![](img/32db23635bab57f41f37d47f8e7fa6aa_53.png)

Group duplicateup， There is even a server already。

![](img/32db23635bab57f41f37d47f8e7fa6aa_55.png)

Then。I said that since it already exists。All traffic。So let me remove it here。



![](img/32db23635bab57f41f37d47f8e7fa6aa_57.png)

One says he has。

![](img/32db23635bab57f41f37d47f8e7fa6aa_59.png)

Well， like the name one。So there you go。I think you already have terraform apply。If you have。

 I think my changes。He will make our creation okay。

 so the first thing it creates is our security group， and then it creates the instance。



![](img/32db23635bab57f41f37d47f8e7fa6aa_61.png)

That's the logic okay， so even though the code is down here， right。

 it doesn't read from bottom to top it。Read it by his logic， what is the main logic？First。

 create the security rules， then create the instance and apply the security rules， already created。



![](img/32db23635bab57f41f37d47f8e7fa6aa_63.png)

See you soon， it didn't take long here。It didn't take long， I created our instance。

And now I have created our security group and then I will create our instance。

 so it was created very quickly and quickly， so it took here 22 halves to get everything up here。



![](img/32db23635bab57f41f37d47f8e7fa6aa_65.png)

Let's update here the E already had a server。I didn't update it here， but I already had Ser1 here。

 which is our instance。Entry rules En everything about exit rules。Everything goes in， the protocol。

 everything， everything。And the input only our TCP protocol is  port 80。That's all。

And then we'll create our own our own instance， let's see here for our instance blocklock update here。

Our instance， our instance is already here with a group name。Leave me here。

 our security Group security group is already indexed。Test test Ser 1。

So all those rules that we established are indexed to our instance and ready。

What we need to know is his IP address， click here in yours。Instance。

 it will give you the public IPV4 address， this is important。It is the dynamic number， random， no。

Each one will have their own， obviously， each cloud will have its own。

 but you can already do the tests。

![](img/32db23635bab57f41f37d47f8e7fa6aa_67.png)

It's already running。Now let's do a test of wanting。So let's go then。IP address you can put HTTPS。

 but you don't have to。Look how cool hellello World is here Are you seeing if it's working？



![](img/32db23635bab57f41f37d47f8e7fa6aa_69.png)

So look how cool， so it's already working here。Our server then we have already uploaded it to our server。

 we have already created a basic script here。And we've already created our security groups， right？

Which would be the input and output rule settings？So everything is already set up correctly here。

 they are already， we are already， we are already strengthening ours， our instance。



![](img/32db23635bab57f41f37d47f8e7fa6aa_71.png)

So look how cool。And to finish this class， we made changes to our main file， our main file。

 and we moved。

![](img/32db23635bab57f41f37d47f8e7fa6aa_73.png)

In just a single file， let's mess around on our GitHub。Let's make ours complete。Our complete class。

So like I said， let's go through all the changes you make to your file。

Then you comment and leave everything recorded on your GitHub to show to your team and show to your company。

 to your superiors， in short， what you are doing with your infrastructure。So let's go then。

 we just mess with our main。We only touched this file， so let's go then， so let's get our main file。

What about our terraform？So let's add it to our commit。

 because we only changed this file if you have changed other files。

 put them in your Git commit as well。Then you put change in parentheses。

In the subject and you need to give a lot of details， right？Change in the subject OK。

G a git commit and now let's update our repository there in R。



![](img/32db23635bab57f41f37d47f8e7fa6aa_75.png)

GitHub OK， so the first thing we have to do is update our GitHub and from there， local Git。

So there's our file。

![](img/32db23635bab57f41f37d47f8e7fa6aa_77.png)

We are uncommitted。Look here at the commit， so what are we going to have to do？Do a get push。

Pull less so we can update our repositories。We have updated， so there were no changes。

 but if there were， we would also take those changes。So we updated our Git on GitHub。

 so it synced correctly。And now let's throw our update in there on our GitHub， then GitPll。Oops。

 it's like origin Maine。So we can play there。

![](img/32db23635bab57f41f37d47f8e7fa6aa_79.png)

All done。Updated successfully， let's go back to our GitthHub。

Let's update he was at the beginning commit。And there was already a change on the site a minute ago。

Then it's already synchronized。Let's click on it here so we can see what's changed in our code。

Let's see， here we will open our little file。Look how cool， so here's the before and after。

What has been updated in our code？What was before？What was next？So guys that's it。

 here are all the statistics， how many lines were added， how many were removed。

 how many were changed。All of our registrations were successful。



![](img/32db23635bab57f41f37d47f8e7fa6aa_81.png)

So as I said， this is important to make clear to your team， to your company， what？

You've been messing with your infrastructure， it is important to leave everything recorded。That's it。

 you liked it。That was our class today if you have any questions or concerns。

 you can ask them on our course forum， okay， so that's it and we'll have many more classes and see you later。



![](img/32db23635bab57f41f37d47f8e7fa6aa_83.png)

![](img/32db23635bab57f41f37d47f8e7fa6aa_84.png)