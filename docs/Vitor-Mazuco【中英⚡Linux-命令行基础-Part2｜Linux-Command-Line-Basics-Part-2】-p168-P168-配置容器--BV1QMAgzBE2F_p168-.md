# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p168-P168-配置容器--BV1QMAgzBE2F_p168-

Hello to all students。 How are you all Look what we are going to do some configurations in our container。

So sometimes a configuration， for example， might allow a container to run in environments。

Very different， such as in development environments， testing environments or even。

Preparation or even production environments So we already studied Linux in our course。

We have our environment variables。That is within an application when it is executed within a container in this case。

It is completely protected in our host environment； however。

 some environment variables can be changed within our container。So how can we see this from here？

Open your Linux terminal and run the export command。Just run this command。

 here you will see all our variables that we have here on our machine。For example。

 what is our user that we are configuring？Which user is logged in？What would our character setup be？

The default UTF8。Sorry about the directory we are working in right now in the route。

 among many other things。What is our shell， We are working on bash。If we are connected with SSH。

 then in this case here we have some SSH information here。The terminal is not ours。

 our terminal has Y。So we are here in position Ze， our directory that we have here， our data between。

Some other things that are our information that we have。This is on my Linux， on my real machine。Okay。

 our Docker is not very different from that。Let's see how it works here。

Let's get into ourish and our alpine。We can see how it works here， and let's run the same command。

 sports so you can view it。So here we have some of the same information， like our local Ro directory。

 the directory that we。Is working on the know in the root directory。Then run the OpPAPWD directory。

You can see the root directory here。LSL Here you will see all the directories of a Linux。



![](img/77bf4a2771f00c3ff21afc05c2d85c1c_1.png)

![](img/77bf4a2771f00c3ff21afc05c2d85c1c_2.png)

Among many other things， so this year calls our environment variable。Okay， to connect here。

So let's exit our Docker here， a control D here， so we can exit it。

Now let's define some environment variables for our containers， how can we do this？Well。

 what we can do is use the ENF parameter， which is this one。

This one is an abbreviated form of EM or less as just。And with this。

 we can make a different type of configuration of our variable。

So how would it look here and practice with Docker？So it would look like this。

 let's set up our Docker Run command。So， so far everything is the same。

 but let's change our variable， making our log from our directory。From our log， that is。

 from our records， so here we use a different variable than the one in the standard。

And we change Lo log here。Then we call him again。Linux there are Alpine， and we enter the key。

 then we'll press enter here。And let's go back to our sport。You can see our sport here。

He obeyed this time， our directory there in the looks Auditorium。He's here on the blog。

 precisely the director we defined before， so he obeyed。So this is how we do it。

How do we configure a variable？Let's go out here with more D and let's define other directories here。

Then you can define what the type of other environment variables are， OK， not only that。

 but for example， the maximum logs。The maximum size of logs so you can do it too Let's drive an eco sport here see here。

So we defined our directory here， where will our logs be stored？The maximum log size。

Or the maximum size of log files is maximum 5 as the maximum size of our log as 1 gig。Okay。

 this is a little different information。But you can handle it here， not just logs， but like yours。

 for example your PWD， how far your current directory goes， among many other things。

 it is also possible that it will be changed。So this way we can do many more things， so for example。

 let's get out of here， let's create a Docker， let's define environment variables from a file。

Let's go to the directory and create a directory MKDIROD full text。Let's go into our directory。

Let's create a file here called development Config， which is a file that will define all of the。

Arrc configurationration variables。So you don't have to call all the time。

This type of variable creates a file with all yourOPPA， with all your variables。In this case。

 here we will define our log directory， the maximum size of our files and the number。

Maximum of them Okay， so let's go here， let's go out。

 so this way we can run our Docker without having to stay。

Making those a bunch of definitions variables。Just call the ENV file。

Ours is a file variable and so we can have many more configurations here， much more。Lean。

 so imagine you want to make a bunch of variables。So then it becomes unfeasible， so with this。

 we gain a lot more time to develop。

![](img/77bf4a2771f00c3ff21afc05c2d85c1c_4.png)

Let's run our sport， We already called here to save time and saw that everything went well here。

 look。

![](img/77bf4a2771f00c3ff21afc05c2d85c1c_6.png)

We have already managed， in fact， two， let's say， save time on our variables。



![](img/77bf4a2771f00c3ff21afc05c2d85c1c_8.png)

All right， so this is one way。We also have how you can also create a Docker file。

 our Docker file as well。We can do it too let's create a document file here with other settings。

 like our Alpine F as well。We can do this in the same log file variables。The log directory the size。

The best of him，1 gigabte is the maximum number of files， then also you can work with Docker F。



![](img/77bf4a2771f00c3ff21afc05c2d85c1c_10.png)

And you can call it much leaner， so you also save more time。



![](img/77bf4a2771f00c3ff21afc05c2d85c1c_12.png)

Look here， we upload our Docker here and with our variables correctly here our predefined directory。



![](img/77bf4a2771f00c3ff21afc05c2d85c1c_14.png)

The maximum number of files is 5， maximum size number。One gig and it's okay with success。

So we can do it too。We can also replace some other several of them。

So we can also replace our parameters using our ENV in defining。



![](img/77bf4a2771f00c3ff21afc05c2d85c1c_16.png)

Other types of settings as well so even though you are using a default configuration。

 you can change it when you go up。A docker。So this is a way for us to configure it here。

Our Docker is our Linux。If we want， for example， to replace a special image， for example。

 for testing purposes。We can also do this too， including a specific version that we want。

 for example， Docker Iaging building， this time we are going to change the version of our Alpine to 12。

17。Obviouslybous， check if this type of image is actually available and we can also do it here。



![](img/77bf4a2771f00c3ff21afc05c2d85c1c_18.png)

Can do our configuration of our alpine。

![](img/77bf4a2771f00c3ff21afc05c2d85c1c_20.png)

This is a way for us to also work and build a different image if we。



![](img/77bf4a2771f00c3ff21afc05c2d85c1c_22.png)

Please in any way， for testing purposes only。

![](img/77bf4a2771f00c3ff21afc05c2d85c1c_24.png)

So guys， that's it。So I hope you enjoyed it， so our class here we can create several types of environment variables。

 our containers。So that we can finally change or， if necessary， change something， so guys， that's it。

 hugs to everyone。

![](img/77bf4a2771f00c3ff21afc05c2d85c1c_26.png)