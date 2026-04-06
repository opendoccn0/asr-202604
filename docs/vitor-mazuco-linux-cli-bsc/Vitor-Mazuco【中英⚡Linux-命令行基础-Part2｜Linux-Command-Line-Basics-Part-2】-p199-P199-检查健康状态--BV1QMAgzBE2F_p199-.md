# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p199-P199-检查健康状态--BV1QMAgzBE2F_p199-

Hello students， how are you？This time we're going to work with sanity checking in our pod。

 in our instance here。Why is this useful， this is to provide a guarantee for our application。

 our website， our application， our database in short， is working and really。Is working。

 so how is it actually working， we have to test if that application is working。

 if that login page is working。That that web page is working if that port， for example。

 of the database is working。If the login is actually working， if you log in there。

 it will give you some kind of response anyway。So this serves to test our sanity。The word says。

In other words，  everything has to be working perfectly， that's the logic。

 and in more specific cases， for， for example， dealing with our deadlocks， that would be。For example。

 a deadlock of one or more processes that are prevented from continuing other executions。For example。

 which are blocked。This is a specific problem， so there it is necessary to create。Or the use。

Use the so called Live in our application。Live is a type of concept that I even created an article about。

 an article on Wikipedia was created here。

![](img/9680cb650ade966da88bf2dbaf5fdca8_1.png)

I'll show you here the summary of your concept。Basically。

 it refers to a set of properties of our system that it does。The simultaneous execution part，right。

 which can test whether or not there is some kind of problem。It's a more specific thing。

 a system is a kind of concept that checks some kind of critical session。

 so it is to look a little bit。More detailed， so you need to detail what you want。

 how you will check it。So it's not that simple to create it。So how does this work。

 we need to create our own， our own file， our own archive， that's where we can do the sanity test。



![](img/9680cb650ade966da88bf2dbaf5fdca8_3.png)

That is， let's check， for example， a web page， a web page， a simple page， okay。

 so let's check for example， if that web page is active and if it responds to the code。That we want。

 for example， Staus 200， which is a page that is there with an OK。

 so it's not just our server that has to be active， but our service has to be active。



![](img/9680cb650ade966da88bf2dbaf5fdca8_5.png)

So let's create our file here， whatever name you want。



![](img/9680cb650ade966da88bf2dbaf5fdca8_7.png)

I don't think it matters much； Let me open a new file here calledHe。He can。😊。

And here I will leave some comments here to make it easier for us to locate the。

File So let's create a file that sanity checks HTTP requests。When the person goes to a website。

 for example， a login page。So we need to check if the page is active， not only is the system active。

 but that application is active。So here we go。So far， nothing new， it will be the API。

 the API version version of a card pod， and our name will be the right card。

We will have our container here。So far， nothing new。

 Con is our image that we are going to use in a public image there in Docker。Okay。

 it's quite interesting because it already has a whole bunch of concept tests。



![](img/9680cb650ade966da88bf2dbaf5fdca8_9.png)

For example， one of them is live， so there is already an interesting concept for us to learn herein。



![](img/9680cb650ade966da88bf2dbaf5fdca8_11.png)

Is studying， and now comes the news， so we want to do a sanity test。It's specific to live。

 we need to do what we need to use。Let me copy it here， you can indent it。

 let me copy it correctly here in my file， then the live command。

This is not a concept that is there in Docker， in Kubernetes， sorry。

And we have different types of requests and different types of sanity checks。

Here I even show one of them on the website here。

![](img/9680cb650ade966da88bf2dbaf5fdca8_13.png)

One of them that we are going to use is HTTP write get。

 which we are going to use it's saying there are several here you can go to the official website and basically see how it works。

We have several others here， I already said，One of the most common is a web server。

So let's use this kind of sanity check。Let it be HTTP get action In other words。

 it will see if that page and that page that page is working or not。We have ports。

 we also have schemas， we have headers， the header we have hostst。

 but we need to see if that port of ours is active。If the answer we have is satisfactory， that is。

 if it has status 200， okay？If it's really working。

 then this is just one of the many types of methods we have。



![](img/9680cb650ade966da88bf2dbaf5fdca8_15.png)

So our problem will be which method will be the HTTP get， that is， which path will we want？

Which path do we want to monitor？The path we talk about is the elf。

The Elf is a directory within our website that we will show you， since that is where。

He will check our sanity in the door He will turn。It is important to specify which port it is。

 Port 8080， port 403， which would be the HTTPS port。So you need to define that。

You need to put the details， what type of doors will you use， now comes the sanity part。

We have the path here， we have the door， we have what we want to get， which is the HTTP get。

And we have some optional ones here， EO De seconds， What would this be like here？

The delay is centuries and where we define the value we define it as5， that it is。

 in it it will be called。It will be tested every five halves after all containers。

After these containers here that we defined have already been created。

 they are already okay and working。And then we have a timeout and we're going to put one here。

One place here in the part， so there is no indentation problem。

Be careful with the identification OK and cool with Python if there is a space here or arrows。

 that is different。Be careful about this。Indentation。Open an eyed for this， use an IDE for this。

So the timeout seconds。Here we are with one， you can use any type of value， that is。

 it must be answered within one second， he has to have a quick response。What about the status code。

 it must be greater than or equal to 200 and less than 400？Or 200。

 which is the HTTP status called OK Sure， to be considered a success。

 this is all already in practice here it is。

![](img/9680cb650ade966da88bf2dbaf5fdca8_17.png)

Here you already have everything here in the configuration section。

 you have to take a look at the documentation here to know how it works in this part。



![](img/9680cb650ade966da88bf2dbaf5fdca8_19.png)

And now， after that， what are we going to have to do， we will have to define our profile。

So let's define our second profile here。We have it here for 10 halves。In seconds。For our probe。

 our problem is this， our problem here that we created our hard。That is。

 we have 1 halves to be called， and there must be a maximum of three tolerance attempts。

We have to keep trying to be tolerant。That is。Let me copy the entire line here， this line here， look。

In other words， I have a tolerance of three attempts。If it goes beyond three attempts， he will。

 it will restart。Is it our， he can； that is， he will stop in our room and wait。Then it will restart。

 we will see that in the logs。We'll see how this turns out。

 everything will be recorded right there for us to see。So in short， we have delay seconds here。

Five halves， which will be called every five halves。He will test， okay， so it's one。

 so it's a relentless test。So every five halves he is there testing our application。Of a second。

 that is， the time it must be answered within one second。It can't be more than that；

 It is the status code， obviously it must be less than greater than or equal to 200。

 and less than 400 to be considered a success； If not， it restarts No， so in the second part。

1en seconds for the test to be called and within that time。

 there must be a maximum of three tolerance attempts。If it doesn't respond， that is。

 if it stops on the third attempt， ours can and will restart。

So this is the logic that we define here。Now let's define our ports； you see。

 this has nothing to do with this。This is the door where ours will run。Ours can be。

This is within our context， our。So this here is one thing， this here is another。

 although it is the same number， this here is where it goes， rotate。Our door。

 then we have to make the port forward on our machine， we can access it， that's it。

That is inside an indentation。So this is within our live in this probe。

So all this here belongs to this type of configuration。What about the doors here。

 this port belongs star container？So it basically belongs tar guard control。We can run others here。

 but our guard will run on Port 880。And we will use our TCP protocol。

 which is the standard that we have already used in the next classes。So that's it。

 now let's do the tests， now let's save it here， be careful with the identification Okay guys。

These spaces that you have here， so the key is R and the space key is with the arrow。Does it differ？

It is the same as Python's orientation logic。So be careful with this important。

Now let's save and test。

![](img/9680cb650ade966da88bf2dbaf5fdca8_21.png)

Well， I need two terminals， there is a terminal here that I will use。

 that I will go up to Port Ford and another one I will test and see Rs。Logs。

We're going to do it here， so if there's any code open or coming up。In this case。

 here and closese it。Deletd because we are going to create another instance here with the same name。

Then delete it， remove it。Check if there are any of these types of bots。

 that's right and let's raise our pot。According to our file that we wrote here。

We've already done this in previous classes， so it's apply minus F， we'll see if our pod will go up。

Let's see here， let's look here at our place of power to see if it has already left， already gone up。

 already gone up。Excellent。Now let's define your Ford size。Sure， it will crash our terminal here。

Port Ford 8080 so we have to access local hostst and IPV6 as well。Remember this is there for IPV6。

 obviously it is already activated。I opened my Firefox here。



![](img/9680cb650ade966da88bf2dbaf5fdca8_23.png)

So we can open it here， then Do 8080 127001 IPV6 it works too IPV6 you have to use brackets here。



![](img/9680cb650ade966da88bf2dbaf5fdca8_25.png)

![](img/9680cb650ade966da88bf2dbaf5fdca8_26.png)

Let me open at VIPV6 so you can see how it will look。V IPV6。It will take a little while。

But open here。

![](img/9680cb650ade966da88bf2dbaf5fdca8_28.png)

Okay， now let's see how it works。

![](img/9680cb650ade966da88bf2dbaf5fdca8_30.png)

So I've already opened it here， I already have our connections here。

Now we have to do some tests here。Let's test our failure。That's it， let's open our event log。



![](img/9680cb650ade966da88bf2dbaf5fdca8_32.png)

Let's open another terminal here。From the same machine again， and let's run our describe。

Put we want to see this one here。What are the events， that's what we'll see。

 so it shows the latest events we created here。We define our image here。

She was created and she successfully roset。Everything normal。Now let's do a test。



![](img/9680cb650ade966da88bf2dbaf5fdca8_34.png)

Let's give it an ugly， readymade image for this。You can see it here。

 it's already an interesting image， that's why I say it， it's for testing， so we can really learn。

 let's use our live probe concept and let's click on the little button here。

You can see that it is permanently successful， but let's simulate an ugly one。In other words。

 we're going to simulate a failure， then we're going to make a mess。



![](img/9680cb650ade966da88bf2dbaf5fdca8_36.png)

The ugly one is gone， we will update our event here。You'll have to wait a little while。Look here。

 already， it's one health。He's not here anymore， he already has a problem。

 problem with requests via HTTP， then you'll have to wait a little bit。Here is the code I received。

 Code 500， so remember I said it has to be less than 400， it's greater than 200。

 so I already gave a wrong code。After a few seconds， then you have to wait a few seconds。

It's quick and it adds a touch of charm。In other words， he saw that something was wrong。And then。

 he killed。In other words， he killed that one，Wow， you can， our container。And it will restart here。

 will restart， then it will restart， in other words， it will reboot our machine。



![](img/9680cb650ade966da88bf2dbaf5fdca8_38.png)

And if we go in here， it's already a success。He already updated he was so ugly， so ugly。

But quickly it will be considered a success， I'll keep it here on the page for you to see。

So he will make the three attempts。Then he will restart our prod。In our and our container。

And are you going to update here？Let me。Have you changed yet？



![](img/9680cb650ade966da88bf2dbaf5fdca8_40.png)

So here's the succeed， in other words， he has already restarted， let me see here again。

Nine halves ago。It was the most updated here， then he did a restart。

 so if there is any kind of problem in our container， it automatically。

 according to the our policy that we wrote here in our live in this post。

 he has already updated our system。

![](img/9680cb650ade966da88bf2dbaf5fdca8_42.png)

![](img/9680cb650ade966da88bf2dbaf5fdca8_43.png)

And it is already working successfully Well， here is the status the code 200。

 which is what we want OK， this code here is the web server code。



![](img/9680cb650ade966da88bf2dbaf5fdca8_45.png)

He is sure that he is responding successfully， So guys， that's it。So I hope you enjoyed it。

 this is just a little test。Remembering that there are other types of checks， such as databases。

 other APIs that we can use， port checking anyway， so we can test all of this here in our containers。

 our Kubernetes。So that's it， if you have any questions or concerns。

 you can ask them on our course forum。Hugs to everyone。



![](img/9680cb650ade966da88bf2dbaf5fdca8_47.png)