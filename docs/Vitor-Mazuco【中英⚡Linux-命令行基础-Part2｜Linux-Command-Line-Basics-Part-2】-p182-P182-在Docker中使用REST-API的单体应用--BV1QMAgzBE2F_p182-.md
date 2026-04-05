# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p182-P182-在Docker中使用REST-API的单体应用--BV1QMAgzBE2F_p182-

Hello to all students。 How are you guys Well， in the room we are going to work as a monolithic application in our Docker。

So basically we are going to use a simple application with simple code here。

 you're using Python 3 here。It's flask。So we can implement a public RE API here in our system。

 obviously using Docker。Like our container。No， it's not very complex， it's not very difficult。

 but you can tweak it later， later allowing for reformulations and changes。Later， OK。

 so let's download our GitHub。

![](img/35536135fa82c5487577189cfce6eb66_1.png)

R Shop app。We have several files here， we have a folder here called Traffic and Cata Monlithic。



![](img/35536135fa82c5487577189cfce6eb66_3.png)

I'll show you guys too， so let's give you a clone kit here so we can clone our repository here on our Linux and download it。

He later。So in Linux we will go into our directory， we have our EHP， we go to the EHP editor。

Here and here we have our monolithic directory， so here we will start working with it。First。

 we will install Python and Pip installs， which today will work with Python。E Flask。

 so let's go into the directory here。Let's do a PIip installs R to be able to install all the configurations。

If you don't have Python 3， just run it here installst in the center if I'm not mistaken it is already installed。

 it's Python 3， but if you need to just do an apppt install Python 3 Pip， is that okay？

Let's install our requirements with our requirements。Basically。

 flask is basically what we're going to do in our installation。

 install flask and then run this application here on our machine。Well， here's a brief pause。

It took a little while to install， I think it's the Python servers， but that's okay。

 Just have a little patience。But here's the Flask download installation。

 everything was done correctly， and we can now run our application。And like I said。

 it's a simple application， okay， let's export here， export Flask flask run here。

 so we can run our application。It goes on port 5000， but you can change that。No problem at all。

 so you can run a 92000 of 0。20 on port 5000 here。

![](img/35536135fa82c5487577189cfce6eb66_5.png)

![](img/35536135fa82c5487577189cfce6eb66_6.png)

So we can see the configuration here so we can run it。You can also run it via curl via local host。

You won't be able to access it through the browser。

 but we will be able to open another terminal here。It's light curl here。

 so you can view on port 5000。Make some kind of data catalog here， for example of products。

In this case， here are some bikes， their type， name， ID， and price。So it's here too。

 with IDId 12 and ID3。It's just to simulate， you can see that it is in JO type format。

 so it's JO type information and what can we do with this configuration？

Let's change our hosts file so we can use this configuration here as if we were going to use。

A website， so let's edit here via TC hosts to be able to enable our configuration here。Our machine。

Let's add any domain here。Let me put it here。Here is also a website。

Let's see if it pings local host and it will look for local host。So we can simulate， for example。

 a website with a domain。So， for example， if you want to test our application。

 we can use curlR as well。So we can see。So how it works here is using the curl command and our domain。

 but let's start our application。Here and there in our Python。Let's visualize here， shall we close。

 there will be a file here。It is a main file where the names are。The data we entered is on port 5000。

 which is the default port here。We're rolling， let's give a Python here。A Python 3。

 so we can run it here in our file so we can configure Python 3 here。To run the same thing。

And here is our folder in our monolith， here in our Eshop。We have a Docker file， as you can see here。

 inside it we have some settings that we will use。Everything comes ready。Okay。

 basically our Alpine 3。7 which we'll use as Python 3。7 we're going to use basically the same things。

 the same commands， he will give the request， he will install Pip install， which is number3， right？

That Python 7 will run on port 5000 and will execute Python。

It's basically the same thing we did here via command。It will be via Docker。In that case， here it is。

 so let's go to our terminal， let's create our build so we can create our build and R。Python。

 let me close here， finish here。Let's go back here to our Python。

 so it will run the same commands Okay， it will run， it will execute the copy。

 it will run the Python main command， and then it will run here R Docker。Let's see our meeting here。

Let's run it on Port 5000 and we'll have basically the same result。If we are going to give curl here。

 our curl file on Port 5000， in this case here， we will。

Get the same results Look here the same ID or the same information。

And let's kill the checkout as well。It also has the same start checkout command。

 so you can see that it's working through Docker in this case here。

 so you can see that it is already working。What we have another type of code， if we want。

 for example， to implement a catalog with products。So we have another folder here。

Let's go back here to the catalog directory we also have here， in this case， a node。

So we will work with nodede， so we work with Python， and let's work with node。You can view it here。

 our Docker file。You can view it here， I'll put it here。😡，So in this case。

 a node with alpine as well。It will run the same command on Port 3000。

 in this case it will do an NPM install on package， Jason， which is our file here。Jason， OK。

 our main file is a JS server。You can even view the same results。

Same products here In this case I was using Flask Now I'm going to use a node， yes。

 that's what JavaScript is for， so here it is。It will be the same data in the same settings。

And we will use it with our Docker， so let's go into the catalog directory。

Here we will create our build， our Docker image building， we will be able to build our image。

From our Docker， and then we will also run it on Port 3000。The same thing we did with Flask。

 we'll do with note here this time。Docker Run name catalog We want to run on Port 3000。

 we can configure it here。Let me see it's already in use。Let me see who's using it。Well。

 I finished there on Port 3000 Docker， I finished， now you are running again。So it's running。

 you can use the command again， okay， you can run the same kill command， including the same domain。

Just change the port to port 3000 in this case here。Let's do a test here。Door 3000。Exactly。

 RAAP worked correctly。But if you want， for example， to do port forwarding。

 remember we work with this type of configuration。We can do that too。

 we can redirect the port and the default port 80。So we have here。

 including another one called traffic to be able to redirect our traffic。

So it depends on our setup here。So let's run our command。

And let's configure some settings in it here， like for example， here。

Let's run our container with our catalog。And let's call our traffic file here。

 which has several configurations。First， here we have some labels。Here we have enabled Trurue。

 which says our traffic。This container must be included in our routing By default it always sets port 3000 to false。

 here it would be a type of routing that should forward the call to port 3000。In this case。

 here in our node， the priority is 10， that is， the maximum maturity is very high。

 there we have our router rule catalog。It would basically be our host name。

 which is our domain name and the catalog path which。We'll start here， our catalog directory。

 so basically this is more or less what will work here。Our command。

Let's run our command here and then you can run yours， your Docker。

Let's run our Docker and then let's give it a run。We've already done our Docker run here。

Now let's run it on port 8080。And on port 80， which would be the default port。

 the default port of our configuration。This way you will see that the same configuration will run。

If we run a command again， this on port 80 will give the same result in both bytes。In the data。

So on the website， look here， the checkout is also working correctly。

So in this case here you can see that everything is working， our file is redirecting to port 80。

 which is where it is listening for configurations。All right。

 so this is a way for us to work with files。In this case， we are working with Flask as well。

 we can work with Python。With node。So with Docker we can create roots， create domains， in short。

 create an entire application。Here very useful using a RE API， so we have an API using Docker here。

How is this possible， that's fine， you can do this with other types of apps。

With Django you can also work with node in short， with several other types of frameworks。

You can also work too， so guys， that's it。I hope you enjoyed it。

Questions can be asked on our course forum。Remembering that if you have any kind of problem。

 our file is there on our GitHub for you。You can view our configuration here and exit here。

Let's remove our application so you can removeR our routing。

 let's say orMF so that it can be removed。Here are traffic so guys， this one。

 so let's move on to our next class。

![](img/35536135fa82c5487577189cfce6eb66_8.png)