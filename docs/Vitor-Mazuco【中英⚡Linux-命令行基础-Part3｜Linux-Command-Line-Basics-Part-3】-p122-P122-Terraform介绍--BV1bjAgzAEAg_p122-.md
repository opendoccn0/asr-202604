# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p122-P122-Terraform介绍--BV1bjAgzAEAg_p122-

Hello， all students。 How are you。Guys， another introduction class here。

 talking a little about our terraform here。So it's a more theoretical class。

 this in the next classes， basically our terraform is a tool to build。

 change and see add an infrastructure。Safely and efficiently。

It is widely used today for those who work with DevOs or are going to study。In short。

 it is an excellent， excellent tool to manage our service providers。Existing， for example， in Cloud。

 WS， Google Cloud， Azure Digital Host， among many others。As internal solutions。

 if you are going to work with virtual machines via mode， for example， it can also be used。

The main terraform features that we can see here。I've even listed some of the main ones here。

 the main one is the Scout infrastructure， which is basically everything in our infrastructure。

And using codes。It's all left， everything very well recorded， we're going to talk to you。

 we're going to come back to this subject in more detail so we can understand。What would this be？

The main thing of all， we also have others too， which is ours。

Plan which is an execution plan in English。Another form has a planning stage。

 basically where our terraform is generated。As the name suggests。

 an execution plan and we can execute it。And we can run the apply command， so to speak。

 which is a void。Which actually avoid surprises， or unintended things here that could be harmful to your infrastructure。

That too， let's study2 Just write a step by step， we also have graphics。

 our charts are all graphs of our resources that show the creation modification of any。

Resource in our terraform and nondependent resources。

So it basically builds an infrastructure more efficiently in our configurations。

Are quite easy to discern。About our dependencies， our infrastructure。

 so imagine a very large structure， it's important to have all these graphs so we can know what we're doing。

Basically that。It's change automation， or are they sets of more complex changes that can be applied to our infrastructure with minimal？

Of human configuration， the least change from， from our programmers。

So our execution plan is the resource graph。We know exactly what ours is；

 our terraform tool will change and in what order。Thus avoiding many possible human errors。

 so all of this is to be able to avoid and make it more efficient。So let's go back。

 what is an IAC infrastructure？Basically the。The idea behind this is that everything you have in your infrastructure can be written。

Then you can write and run your code to define， deploy， and update your infrastructure。

Completely In other words， you can do almost anything via code， even write code。

And you can do a lot of things with it。For example， managing your servers， managing your databases。

 managing your network managing。Your log files records also manage the applications that run on your operating system。

Leaves everything well documented。Anyone who imagines a large company usually has some kind of turnover。

 so it is important that everything。Be documented to know how your company is working。

So that's the important part， including also the tests that we can do。

Automated testing and deployment processes are also possible， among many other things。

So this is the basics for us to understand how our IAC works， so everything is via code。

 everything is registered so we can manage our entire infrastructure。

 and we have some categories of tools to be able to work with this IAC thing Let's start with our ADHc scripts。

 which are very simple。Okay， let's talk quickly。We also have our management tools。

 we have our server template tools R。

![](img/81a5129b645004a1e981bb4e6f56df59_1.png)

Orchestra and our provisioning tool。Okay， so let's start at the beginning。

 let's start with our ad hoc ADC script， which is basically a more straightforward approach。

Basically， these are our scripts， our files that we create according to your programming language。

Favorite programming， for example， a Shell script file is one of them， a Python file， a Java file。

 etc。So these are all ad hoc scripts that we call。Okay， there's nothing new in this course。

 we've already studied a lot about it， we've already created multiple files， multiple scripts。

 so in this regard we have no doubt whatsoever， okay， we have that too。



![](img/81a5129b645004a1e981bb4e6f56df59_3.png)

Continuing here with our element tools， which are our configuration management tools。

We have also studied this with our famous anible。Ensemble has other tools like Che or Puppet too。

 but flavor is the main one and we have already studied about it。

 we see it in several classes in case you haven't seen it， then you must have skipped the section。

 but I left several and several lessons on。Ansible， very cool。

 so it's a kind of configuration management tool。

![](img/81a5129b645004a1e981bb4e6f56df59_5.png)

We've also studied here， that's fine。One thing we have already studied a lot is the famous Docker。

 which are our modeling tools。Here on our server。We use Dockeray a lot， so there's not much to say。

We have several classes about this and the same about orchestration tools。The most famous of them。

 which we have also studied several classes in our Kubernetes we've also studied a lot。

 there are others like SwarRm， we also have a WS， which also has a very similar service Sure。

 so I don't need to say much about it we've already studied this a lot。

 we've seen a lot of classes we've studied a lot and there's not much to say。



![](img/81a5129b645004a1e981bb4e6f56df59_7.png)

The news is here and in the part of our main subject is the provisioning tool。

Tools which are basically our terraform that we will study here， but there are other tools。

 also like OpensStack2。It also serves this purpose。

 they are responsible for creating our own servers， so in fact。

 you can use these tools to create not only our servers， but also databases， as I said earlier。

 right load balancer， monitoring， network settings， configurations。Firewall， routing rules。

 certificates， W， SSL， and much more， so there are many benefits that we can be using here。

I left you here a print of a screen of my code。A simple code in our terraform， how it works。

 so here we have an instance of RA AWS， there is an instance here on our Google that points a route from the IP address to Oz。

Something very simple， with just a few codes we can do a lot of things， so it's quite interesting。

 but one of the points here too。

![](img/81a5129b645004a1e981bb4e6f56df59_9.png)

We also have an example here。So from your computer， from your laptop， simple。

 a really simple computer， you can already。Remotely manage and do many things with your clouds。

With its clouds， that is aWS， Azure， or Google Cloud or DigitalOcean。

 or some other cloud that has this compatibility。Nowadays almost everyone has it。

 it's very hard not to have one these days。We have many cloud services and not just clouds either。

Virtualized virtual services as well， such as VMO It's also an example too you can also manage it too。

 it is also possible to do this type of management。

 so what are the biggest benefits for us to be able to finish this class here we have do it yourself。

Do self service you call the infrastructure you can do yourself。

You can even encourage and initiate your own implementations that are needed and everything will be recorded。

Speed and security， then you can do it， as I said， when creating the codes。

 everything becomes much easier， everything becomes much faster。

Minimal human interaction as everything becomes safer because the process is automated。

So you can't and don't need to keep repeating it all the time。

 and this obviously gives less chance for human error。As I said before。

 many times everything is documented。So if you have a programmer or an IT area that takes care of this and that person in charge changes。

Change Company What is very common is the so called turnover。

He doesn't walk away with all the knowledge because it's all documented。

Your entire infrastructure is documented， so for a future professional。

 a professional who will take over the position can understand how。

That year infrastructure is through this documentation， because everything。

 everything will be written down， everything， it will be very readable。

So that makes it a lot easier Even people who don't work in IT can understand， A。

 just read it there and with the minimum knowledge it is very readable and very understandable。

So this is also one of the great benefits that we can have。Version control I can't。

 I don't even need to say anything； everything is recorded in the commitit log。Similar to GitHub。

 everything is recorded， what was changed， removed， all of that is recorded and avoids problems。

Avoid problems if you launch a new infrastructure and it goes wrong， you can go back to your。

Previous infrastructure with just a few clicks， because everything is documented。

 the changes in versions。And validation， then for each change。

 you can perform a review of your code and run tests。

Several tests to be able to verify whether it really works or not， to avoid errors。

 it is the famous reuse， so you can when creating an infrastructure from scratch。

It's a bit annoying at first， since you have nothing， you can reuse。

 and you keep reusing and you can reuse， then you can save time， in terms of saving time。

 you can also speed up processes and， as I said。Also on the part of new employees。

 being able to reuse the code left by old employees。

Due to turnover or which is very common and can move forward。So in this class。

 we will see how our terraform works。Let's manage an instance of RA AWS。

So for those of you who already know how Beaut Works， if not， we will create it from scratcht。

 no problem， all step by step， but we will work with an AWS Cloud server if you want to work with any。

Another cloud provider and Azure Google Cloud Digital hosting is at your disposal， we need his API。

 Reote Access， a code。And it's like this image here。Let's manage。

I will use Linux to be able to manage our codes and they will directly access our cloud instances remotely。

Everything is very practical through our API。So it's very simple， very easy。

 and with that we can now work with our terraform commands。Locally through our codes。

Here are our terraform binaries that will now do all the configurations in our clouds。

That's what we want to do。Well folks， that's it， it's very simple。A very simple class。

 it's not difficult， but you need to follow the steps we're going to take here to avoid mistakes。

Avoid any misunderstandings。If you didn't understand。

 then follow exactly the tools we are going to use until the cloud we are going to。Use Sega too。

That's exactly what we're going to do。Oz is the best option。They have。They are leaders。

 or are they one of the most used in cloud services？Some of them are free， some are paid。

 but they have a relatively low cost compared to。The others。So AWS is also pretty cool for that part。

 so guys， that's it。It's ending here， I'll leave you some important links from the official page。

If you want to access the site， we have the GitHub page where the community configures are。Terraform。

We have a help forum him。If you have any kind of problem， we have a forum here in the documentation。

 no less important。Obviously， you can see the documentation and understand things or theory a little more in depth。

That I didn't talk about during class， it is impossible to talk about everything that is important for you to access the documentation。

It's always important to read the documentation and see if everything is okay。So guys that's it。

 I hope you enjoyed this class。Start an introductory class and move on to the next class。

 let's start in practice， let's create our cloud instance here， so you're ready and。

We're going to get our hands dirty soon， so that's it， See you later， folks。



![](img/81a5129b645004a1e981bb4e6f56df59_11.png)