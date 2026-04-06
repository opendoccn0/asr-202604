# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p154-P154-创建配置文件--BV1bjAgzAEAg_p154-

Hello to all students Another lesson here This time we are going to start another section。

 another new topic， which is our profile。We create our profile。

 be it a profile here in our Oracle database。And what would our profile be？

It is a set of limits on the resources that we limit or not in our database， including。The password。

 our profile， our profile here limits these two things。The resources would be memory， sessions， CPU。

 and passwords。Passwords that expire， passwords that must be change， a certain type of time。

So these are the two topics we address when we use our profile command。And this profile。

 then we have to assign that profile， that user in our database， so it's a。Its syntax is very basic。

 the syntax basically has only two。Let me open here， including a new one。



![](img/03f02bb7893b26c9550abf1ff53a81eb_1.png)

A new document here is very simple。So here we have our createreate profile。

 you put the name of that profile here， the name of our profile， and you put your limits here。

That we have many limit options。We have our resource parameters。

Would our resources be the physical resources on our server that we are going to define？

We saw something similar to this in previous classes， but here we will look at it in detail。

And besides that， we also have passwords， which would be the password settingstting part。

Passwords that expire when they are inspired， when they should be changed in short， sum。

Type of limit So we configure all of this here in our parameters， which are several parameters。

 there are several resource and password parameters that I even created a small slide with these parameters here。



![](img/03f02bb7893b26c9550abf1ff53a81eb_3.png)

Just to let you guys know， I will be leaving you the link to the documentation。

It's there in the database there。There are all the explanations in more detail。

Here I'm just going to give an overview because there are a lot of parameters。

I'm just going to talk about the main ones so we can know。



![](img/03f02bb7893b26c9550abf1ff53a81eb_5.png)

Well， let's start with the Re parameters， which are the resource limits of the。



![](img/03f02bb7893b26c9550abf1ff53a81eb_7.png)

Our machine So here we have some resources， the name itself。

 if you read it will already give you an idea， for example， if you find a superuser。

 which is the number of simultaneous sessions to make that user's connection。

A security issue here too。So you can now define1，2，3， in short， the number of simultaneous sessions。

CPU determines the CPUU time for each session。Here it is represented。

 if I'm not mistaken in the documentation in hundreds of seconds later you give take a look there。

 CPU perca， defined here the CPUU time for an analysis call， for example。One run。

 one search with all this can also be limited。We also have our Connect time which determines the time limit that the user will have in their session。

This is also set up in minutes。We have idle time， which would be the number of minutes lost due to periods of inactive time。

This is continuous and active， right from that session。We also have several parameters here；

 logical reads itself determines the number of blocks read for user session。In memory and on disc。

So this part here is a little more specific。Follow this guide to determine the amount of private memory space that can be allocated in our pool。

This in the global area of the system， we already saw this at the beginning in the architecture class。

 right？And we have our limit， which basically determines the total resource cost for a session。

 then we have other types of parameters that it will calculate with CPU per sessionss， connect。Time。

 private， SGA， and so on。This section here is a little more complicated， which we can see later。

This is in the resource part。Only from the resource， that is in the resources part。

 and we also have the passwords part。The passwords parameter which is separate from passwords。

We have been logging in until the number of bad， bad attempts that have gone wrong。

Then it will lock the pattern as 10 times。This can all be changed。If you don't define anything。

 it will always use a default parameter that we will show you。We have a lifetime。

 the name itself indicates the number of days the user can use the same password。

 then he has to change a security issue as well。The team we have this parameter here。

 which is the number of days in advance that the user can reuse。A password。So。

 a confession that is also quite important is that the user Max determines the number of changes to。

 be necessary。Before it can be reused， so there we have it。But you have to set the right team in Max。

For them to have an effect， otherwise they don't have much effect we have the team basically determines the number of days that our Oracle database will lock the account。

After a special executive failure login number。One day is the default that is already created automatically。

If you don't define it， obviously， and grace time basically determines the number of days after a period begins。

So if you don't set a login， you get a warning and then you get blocked。Okay。

 but seven days is basically the right standard。Here are several parameters okay。

 we're not going to use all of them， that's why it's a good idea to take a look at the documentation and see the parameter there。

 there are some examples。Some of these examples also fall into the security part。

 such as session user in the login part。For some time now， especially a part that is very important。

 lifetime too， right， because it forces the。User to change password。

I'll be using the same password for a long time， for many years， months， anyway。

 so these two parameters here， I think， are basically mandatory。

You define here by security relationship correctly。



![](img/03f02bb7893b26c9550abf1ff53a81eb_9.png)

Well folks that's it， now let's get to the practical part here。

 we have already seen the theoretical part， now let's create a new profile here。It's very simple。

 it's a very easy step by step process， so let's do the creation here。

Let's go to our SQL+ in the system。If you don't have a correct log。

 we will see our existing profiles here。We didn't create anything。Run this command here， look。

 these commands， to be able to view the profiles。😡，All of them are the default pattern。

Default always no， no default default。None of them are specified。

 so we didn't create any and if we did， I think it was for testing purposes。If I'm not mistaken。

 we're going to create a new one here， and we can still view the values that are being used。

Here's what you'll want to see。The default pattern let's run this command。

Let me clean up this select command here so we can see the default parameters to run this command。

Here is the default profile。Let's see by the resources in the name。Come on。

 let's see we have several others。Okay， the spirited team is in human form。

Limited EMX Also in more limited， Team 1 I said lifetime is also here， Look， 180 days。

So if you don't define any type of profile， when you create a user， it will always。

Use the default profile OK whether you like it or not。

 he's going to use some kind of profile when you create a user and OmID which profile you will use。

 it always uses the default。It always uses the default so you can change the default too if you want。

 but this is not。It is recommended to do this， it's a good idea to create a specific one here and then index that profile to the user。

So our lifetime 187 is an inactive account time limit， that is unlimited。Here。

 this part is important indeed。I spoke。The number of logins you gave failed。At most10。

This is important here， you can change this here as well with a much smaller number。

 remembering that exposing a database on the internet is very dangerous。

So always use the security part as much as possible。Good practices are also considered superus。

 I think it's interesting to limit this from here。A matter of security， among other things。

So let's see here。Let's create our own profile。Okay， let's create a test mode。

Let's define the resource limits。We'll show you here。

 I'll copy it here because it's a bit complicated to write Create profile。Okay。

 let's create our new profile here and then test the profile。This is ours， our name here and in it。

Let's limit it， let's do the limit part。So let's leave a CPUU per user limit in the part。

We also go in unlimited form CPU per CA 3000 and connect time 15。That is。

 we are defining the following limits。User can have any number of concurrent sessions， OK。

 this is our first one here。The CPUU perions is for each session。

It can consume any amount of CPU time because here it cannot sin。

And it cannot last more than 15 minutes。And here it cannot consume more than 305 CPU time in a single call。

And here is 15， which cannot last more than 15 minutes each session。

So these are the limits we are creating here。Let me use Alver sessionession。

 I always forget to use it。That's why it gives this error。Created。So here it is。

 our profile name has been successfully created， that's it。Test profile Come on， come on。

 let's create a new user and then index that new user in the same command。This is our profile。

 so the profile name is this one， profile test， let me clear the screen here and let's run the same command here。

So create user VorR 6 identified by password as our profile profile。Test profilefi until then。

So we'll be here， we always stopped here。It didn't continue， and here we are creating a new profile。

We are defining the profile， like the profile for this user of ours here， Victor 6。Let's check here。

Let's use the select Usename Profi command。Our user Victor 6。Here profilefile is the profile test。

So we have already created a new user。We have to give the grant， we have to give other things；

 we are just defining our profile， our profile， so this user。Before six。

 he has all these limits here。Profile。V it User Unlimed CPU Per， power limitit 3000。

 it would be 3030 nor， it's connect Time 15 OK， so all of that applies there Use here is our Victor 6。

Let's set a numb limit of 100。Now let's change here。Let's create a new one as many as you want。Okay。

 so let's create a new profile called Cliente Professor Limited Loin Up to 5 and password lifetimetime。

90， that is， at most five here。So it's the number of consecutive failed login attempts。

Here is 5 login until 5。Then the account will be blocked and the Oracle database itself will block it。

And here we have our password lifetime， which would be 90， that is。

 it is the number of days to change the。Password is 90 days， right？So this is our created profile。

He was raised here， I think the profile was created then。



![](img/03f02bb7893b26c9550abf1ff53a81eb_11.png)