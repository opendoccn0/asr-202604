# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p153-P153-安装与配置TLS（SSL）--BV1QMAgzBE2F_p153-

Hello， everybody。Well， one more class where we will now work on the installation and configuration of authentication in。

509 that contains the certificate self signed by our server， and with that we will be working。

With Open SSL， we will work here with the greatest security in our instances， in our MongoDB。

So let's work with encryption on our instances。Remembering that you can also work with this type of configuration。

 with replicas and with shared， so the first thing you're going to have to do is check if the SL is in the U version。

Then you can use the Open SSL version command to see if we really have theU version。

At the very least it has to be the common version Now let's create our key and the 20506。

 which is the most secure key we have at the moment。8，192 bits。

So it is very safe and it is the most recommended for this。Now here a password is like this 1。

23456123456 okay， we can do our configuration here and we're going to do that。

Let's generate our certificate based on our key。This is our key that will make your certificate。

So open SSL requires XX 509。Let's create here。Through this key， a certificate here Mongo。

In other words， it's fine for us to configure it， enter the password 24，56 here。



![](img/e7b8c44efea4d0ce95a5ad932343cdba_1.png)

Put a BR letter or province here， it's not necessary， just in the name field。

 it's here in the name field part。

![](img/e7b8c44efea4d0ce95a5ad932343cdba_3.png)

The most important。

![](img/e7b8c44efea4d0ce95a5ad932343cdba_5.png)

Here you can put as one， if you want。And that's it。



![](img/e7b8c44efea4d0ce95a5ad932343cdba_7.png)

You can see here， look， we now create the certificate。It's our key Now what are we going to do。

 let's create the certificates for our MongoDB。Both the certificate for the server。

 both the certificate for our customers。For our Mongo Db instances。So how is this going to work？

Let's go to GitHub， I created a very simple bash script called Gem Searchge。You can see it here。

 it's this little file here， look， so it basically creates all the certificate configurations for us to create the certificate。



![](img/e7b8c44efea4d0ce95a5ad932343cdba_9.png)

Create the message for the client and the server here and we'll do all the necessary configuration in order。



![](img/e7b8c44efea4d0ce95a5ad932343cdba_11.png)

Very fast。So how does this work here， let's put the bash command。

The name of the file that is urgent is the name of our instance。The name of our common name。

 the name of our instances that will be used。So 1，2，3，4， anyway。

 all the instances are all the names of your Mongo DB that will。Be worked on。

 so in my case I'm going to create one like Mongo。It's okay， no problem at all。

I'll put a password here， okay， the key here is 1，2，3，4，5，6。

 it's okay for us to be able to do our creation here， and that's it。

 we've created our pen with our world。You can even check here how it works。

You can give a Mongo a pen。So here you go， we have the certificate here， we have the key to。

 we have everything here here， look is our key and our certificate。

So this is what we need to do to authenticate。Now， to be more organized。

 let's create a directory to store all of our certifications。These are good configuration practices。

Let's do a pseudo MK of SSL。Let's move our world file there and let's copy our model。

Is this also our certificate Okay， let's give MongoDB access permissions to this specific directory type and give it full。

Access and change the user permission for that directory。So far so good Now， folks。

 assuming that your MongoDB instance has already configured a username and password。For example。

 the admin has already configured a username and password， for example， you already have it， right。

 it is already configured， now let's see what we're going to do， our configuration。

 we're going to be able to upload our instance lets。Edit the file。

Conference let's see here IE and let's copy a type of configuration that there are several here。So。

 for example， SSL。So let me see here Okay， so the preferred mode here is SSL， the name of our key。

The name of our certificate， the path is complete， how did we create a specific directory for it。

 so here it is， look， the name of our cluster if there is a cluster。

 that's it and what about our key password， 12，3456， it is also important that you created here。



![](img/e7b8c44efea4d0ce95a5ad932343cdba_13.png)

Here we also have to do the automobile cluster as well if you have a placement set up。Cluster。

 replication placement， etc， also put2。That's all。Copy， save and you know。Give it a restart。

And now let's upload our instance， How can we Go Up？Our instance is a bit of a long way off；

 this raised our customers's essence。So it's Mongo。Database admin SSL Aation。

Our Hi certificate has to put the entire full path。Don't you see any error。

 the pen containing the key and certificate must also include the full directory path。

The host also has to put Mongo1， which would be local host technically。

 user admin and the password too。All done， one， two，3，4，5，6。



![](img/e7b8c44efea4d0ce95a5ad932343cdba_15.png)

So there was already an error here， ready。Now yes， so it's already working here successfully。

If you get any kind of error， check your identification。

From your configuration there in your conference， this is a very common error in the indentation part here。

 it is configured correctly。

![](img/e7b8c44efea4d0ce95a5ad932343cdba_17.png)

There cannot be any kind of error， here it is， it has to be exactly below Ned。



![](img/e7b8c44efea4d0ce95a5ad932343cdba_19.png)

There cannot be any kind of error， so as not to cause any kind of problem， well， that's all。



![](img/e7b8c44efea4d0ce95a5ad932343cdba_21.png)

Then authenticate the key here and that's it。

![](img/e7b8c44efea4d0ce95a5ad932343cdba_23.png)

You can see that our databases are all saved here and nothing has been lost。



![](img/e7b8c44efea4d0ce95a5ad932343cdba_25.png)

So that's it， I hope you enjoyed it。It is a very important issue for you to have extra security in your configuration。



![](img/e7b8c44efea4d0ce95a5ad932343cdba_27.png)

In your instances， in your Mongo Db， so guys， so get out， hugs to all。

