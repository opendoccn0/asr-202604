# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p118-P118-Prometheus安全性--BV1bjAgzAEAg_p118-

Hello everybody Guy， another class this time we're going to talk about our safety and we promise。

So we changed a lot of things， we made changes here on our planet， but we forgot about safety。

Our Prometheus web panel is completely free。It doesn't have any type of encryption。

 so we'll leave it with our security， our SSLTLS activated。Later we can add other types of security。

 but let's start with the basics， the basics of basic， let's say， so it is not encrypted。

 it doesn't have any kind of encryption， it's pure。

So any type of information that is entered here can be captured or intercepted。

So we're going to use our TLS here， which is widely used in the networking area to be able to protect。

Communications between clients and servers， let's use it。

Let's create a selfs spa with our open SSL command， which is a very， very common command。

Here in our Linux command。Okay， so let's start here step by step， we will have other settings。

 but how can we change many things？So let's leave it here step by step。



![](img/23a4de765c3a5e17b18e5cde772fad1d_1.png)

Is everything okay in this class right now， so the first thing we're going to do is go to our Prometheus directory and do an LS。

Here we will create these two files in this directory。Give a PWD， just so you know。

Our Prometheus editing directory is。Let's go then， let's create our command then。

 just copy the command that is there。So you know， this command here is our open SSL Open SSL Rec New。

Here is our command。You just have to copy it correctly， it is a simple certificate for 365 days。

KeyRRSSA 2048 is the local host DNS， but you can create another DNS if you want。

This is the name of your Prometheus server or your host name on your network。

You can change here and here too。Okay， once that's done。

 we create two keys in our Prometheus certificate。CRT is Prometheus， okay？

We also need to configure our file and our file with our activated key。

We need to create a file here similar to our rules file。It looks similar。



![](img/23a4de765c3a5e17b18e5cde772fad1d_3.png)

So let's see here， then use an IDE for that。I'm already alive， I've been talking about it。

Let's create a new file here called web。yMl， it's a new file。It will have our certificate settings。

It's very simple。Salva a key TLS Ser Config。Our key and our certificate is our key。

Only these three lines are saved here， right？

![](img/23a4de765c3a5e17b18e5cde772fad1d_5.png)

Check if the WebYML file was actually created here。



![](img/23a4de765c3a5e17b18e5cde772fad1d_7.png)

Be careful with temptations。So be very careful with this so that there is no error。

So saved here Now let's check if these certificates are okay。

 if they are okay for us to use in our Prometheus， Let's check the certificate first。

 then we'll use our ready made one。

![](img/23a4de765c3a5e17b18e5cde772fad1d_9.png)

We almost never used our command prompt。Well， let's use it ourselves。

We remember that at the beginning we threw our binaries there and our users。

So you don't need to pull the full path， just run it here and it's already recognized。

Well the command is ready， check the web tracing config of our web and ML file so that it can be certified。

Herear the success， that is， the certificates are okay and we can use them in our Prometheus。

So the certificates are suitable。So that's it and the important part now we're going to edit our demo so we can run our Prometheus。

Let's see here then， I don't remember where Bar a system D。

The system Pro Metheus's Service directory is there and in our demo we will edit it because it is given us。

Start up， it needs to call our configuration file。So let's see here。

 be careful to edit this file as well。It's not as annoying as the other one。The identification part。

 those things， but being careful is important， let me see， I'll put it here under the other one。

Just put a little space here。Just follow the same， the same order。

I put a bar here so I can say that it is one。Just one line。

One that has continuity and is here on the web。Webconfig file。

The full path of your Prometheus web file。Remembering that you also need to configure the necessary permissions for these files in ours。

 certificates， because it will run under Prometheus user and group。So that's what's important。

 we created these files as the root user， so pay attention to that。So here it is， the full path。

 save and exit。Let's give， as I said， the necessary permissions to these three files that we created now and three files。

 which is the certificate key in YML。Then run the command。Our command here。And press enter。

Do an LSL to make sure it was really change。The web has been changed。Your owner， your group， Rs， RK2。

And our certificate was also changed correctly， so we can use it。Remember this are permissions。

Now let's reload and edit our demo。Gives a CCTLD to reload， CTL， restart and Prometheus Services。

Prometheus restart System， CTL， Re Prometheus。It's running fine。Active okay。

 we made several configurations， be careful， okay？Everything is uploaded correctly the demo。Great。

 now let's test our certificate now。Let's give the kill command。Very used， actually。

If you get it right， you'll get Prometheus right。Certificate and address。Full HTTPS。Local host。

Point 9090 matrixx bar。This is our Prometheus address。Inside the metrics part that is now encrypted。

 press enter。Now he can see everything， see，Rs worked。Our metrics Prometheus OK。

 so it's working here。All are metrics， see。So great now that we have that configured。

 we also need to configure our monitoring file， remembering that Prometheus monitors itself。



![](img/23a4de765c3a5e17b18e5cde772fad1d_11.png)

Remember this， so let's do this configuration too， be careful with this setting。

Let's edit our Prometheus file and our first job。We created it， Take care。

 let me even delete these comments here， because they get in the way， at least they get in the way。

So this is my configuration for our Prometheus。In the monitoring part it is self monitoring。

 so to speak， so let's set this up here and put in the necessary parameters。

I'm going to copy it here because there's a lot of stuff， otherwise I'll waste time。

But look how it turned out， it ended up like this here， look。I keep it， I kept the same name。

 Sche and HTTPSTLS web Access Config。Let's call ours our Prometheus CRT certificate and our target remains the same。

Put the face， 9090。So this is our job to monitor。For our Prometheus to monitor itself。So here it is。

 look， so be very careful with the spaces here， just right。

Be very careful because he won't be able to fit in any more or less space。It will give an error。

 as you may have noticed throughout our classes， whenever we change this file， there is。

To be careful， it is mandatory to be careful， otherwise it will give an error， All right。

 nothing new， a restart here， and we promise one more restart。



![](img/23a4de765c3a5e17b18e5cde772fad1d_13.png)

See the status active of running。Okay， that's important， all right， so now let's access it again。



![](img/23a4de765c3a5e17b18e5cde772fad1d_15.png)

Okay， now let's test our configuration here。Let's try HTTPS Co now。Slash/lash 192。68。15。1412 points。

9090。This is our setup here now。The now yes， see if we enter in a way that is not security。

 he asks for our application here R。For Metheus， clear your browser cache as well。If you want here。

 at least in Chrome， you can go to advancedance and not secure。He says it's not safe， but is it safe。

 okay， we have Rs， we have Rs， our certificate included。Look here。The certificate details he has。

 it is only self signed， but it is fully encrypted。So don't have any problems or concerns about this；

 Here it is， look。Everyone certified， so guys， that's it。So it's working， that's our class for today。

 if you have any questions or concerns， you can go to our course， so that's it and see you later。



![](img/23a4de765c3a5e17b18e5cde772fad1d_17.png)