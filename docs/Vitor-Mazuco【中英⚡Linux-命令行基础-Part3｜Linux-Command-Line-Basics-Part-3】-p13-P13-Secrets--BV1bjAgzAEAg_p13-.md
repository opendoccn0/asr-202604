# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p13-P13-Secrets--BV1bjAgzAEAg_p13-

Hello students。Well guys， continuing from the last class。

 we promised we would do it and it's here in the secret room。Well， as I said。

 it is an object that contains a small amount of sensitive data。

 so you have to use it for that kind of use。Obviously， for its name secret secret， obviously。

 so it is used for OK to store password， store a token， store a security key， among others。

 so this information can be placed in a specific way in a pod or even userza。Container image Okay。

 we'll see， we might be doing this for you。Remembering that there are several types of use in which we can use this type of secret concept。

Well， here in the documentation。There is a very interesting part here where it shows。

 we can use some types of usage here。The most used ones， as I said。

 the Docker Config token is the J basic offth type on authentication or by SSH over TLS。

Or even with bootstrappped token data， it is also a very common type of use。

So these are the main uses for which we can use secret here in our Kubernetes。So as we can see。

 what do we need to do？Let's work with our TLS key。We are going to create a key here， actually。

 we're not going to create， let's download it from Google， from Google Apps。

It provides Google APIs itself， it provides a key a certification， sure you can stay on your Linux。

 here are the commands for you to create on your Linux， but the goal is not to waste time on this。

 we can show you how to use our secret。Let's show you the basics for now。Later。

 we will show more advanced settings。

![](img/60ab21d1ac32ae608f3636a56c9df4fe_1.png)

So the first thing to do is create our key but as I said， we are not going to create it。

 we are going to download it directly from Google and copy the command Okay。

 I'm going to show you here what the command is on Google now on Google， available for free。

Obviously， don't use it for any kind of production， for the love of God， don't use it。

 it's just so we can do some tests， just so we can study and see how it works。Okay。

 but actually you have to if you are going to use it for production。

 you had to create your own key with your own encryption。So just to let you know here。

So let's download a quatz， a certificate and it's key here， these are two commands。

We will use the key in the certificate here。

![](img/60ab21d1ac32ae608f3636a56c9df4fe_3.png)

You can view it here， let me see if it's here so we can see it。Just for you， our key that we showed。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_5.png)

Is there a cat's secret？Here look， we have our certificate here， it's our key。

Click here so we can see the file here。And our file here is a file。As I said， public archive。

 so anyone can download it， so there isn't。It's not for you to use， it's just for us to learn from。

 let's go to the important part， let's create our own， Our secret；

 first then here I create a config to secret。The logic at least to use in a generic way， OK。

 let's not specify anything okay， we're not going to use any specific parameters。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_7.png)

Use it generically OK， it will use opaque mode。We even speak in a generic way。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_9.png)

Later， we can show you other types of use and the name here。For example， TLS。

 I don't know what name you want to use。Let's go here from File， let's now use the files。

From the key and the certificate。CRT。From the bar here from fileile。Key。

 which is the key and was created successfully。We use these two files。

 remembering that it must be in the same directory as our command here。Let's see our details。

 Whyhy don't you give me a kilo of CTL describe？The content， what is the name？TlS。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_11.png)

Look how interesting the type is the OPCW， I told you it's the standard。Okay。

 let's start with the basics。

![](img/60ab21d1ac32ae608f3636a56c9df4fe_13.png)

As I told you， we have several types of views， but let's talk about the basics of OPCW。

 and here we have our name， here you have the name， the namespace， No。

 you have not set up any type of label or annotations。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_15.png)

He just wants to show you how it works， and here is our data， look here at the file。

 the key and the certificate。So with this， we can now create our pot。

We created our secret here and we will use it in the concept of volumes。Okay。

 so let's go to our secret volume so we can store TM and P type volumes in it。

Is managed by our CTL club。

![](img/60ab21d1ac32ae608f3636a56c9df4fe_17.png)

So what is our goal， let's create a folder here in our file called TLS and in it。

 within this directory of ours。Let's save both files， the key and the key we downloaded。

So let's take our room and our certificate here and throw it here in our TLS。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_19.png)

Exactly。So here I am with our folder。If you have any questions， just come here to the TLS folder。

 write TLS。The two files have a PWD there for us to see。So what about our folder？Sure。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_21.png)

Now let's create our manifesto。Let's create a secret room here。Fourth secret。

Let's open it here in our eye。Now let's open it， it's going to be basically the same thing that we saw in the last class。

How will we use volume mounts？So everything is the same here， API， data， containers， image in short。

 what will change here， it will use the concept of volume， shall we assemble a volume。

 so the first thing I'm going to have to do is create a name for it called GTL。

These are our certificates， and let's mount it here in our TLS。And where will it be mounted？

For reading only， so here's the read only security part。Can't run or anything。

Volumes Now let's create our volume Our manifesto will be very simple。

Let's create the name TL secret here。And our name that we created， secret that we just created。

 that we just created here。

![](img/60ab21d1ac32ae608f3636a56c9df4fe_23.png)

I'm going to backtrack here。Here is our secret TLS。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_25.png)

We're going to use this little guy here。Let's save it here。And that's it， it's very simple。

So here is our manifesto。Name where it will be mounted。Read onlyImportant this is security。

 good practices， remembering what are we going to do， let's now apply and then make a port forward。

 but one thing we did in the last class， so here we go CTL applyly minus F quartz。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_27.png)

Let's create in truth， Ours can then give again a strong bearing that CTL Ford， Ford Quad TLS。

 with the name that。We created。So our secret is in the door 84438443。

The port you want is remembering that this is IPV6。A key IPV4。

 let's open my Firefox here so I can log into my machine。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_29.png)

Door 8080， no。

![](img/60ab21d1ac32ae608f3636a56c9df4fe_31.png)

Here we have a change。It's not port 88844384-43。

![](img/60ab21d1ac32ae608f3636a56c9df4fe_33.png)

And it's not without having。It is encrypted。So you have to enter as HTTPS。

 this encryption HTTPS do not enter without security。Press enter then。

Do you see here so with this we can navigate through our browser because we have our certificate。

And ours is our key。So HtTPS， right？So always remembering that， so we can enter encryption mode。

Obviously， the browser will display the risk alert。Because it's not one， it's not one。

A recognized certificate， it's just so we can study and learn。

Come here in advanced Accept the risk and continue beauty Look here。

 we already have our website with HTTPS and now you can see it in your file system here at。

Bottom here of your browser。We have our TLS directory here。Here are our certificates in our key。

Do you see here？Here is interesting see so， folks， that's it， so this is the basics of the basics。

Remembering that there are several others。So， just for the opaque， which is the basics， the generic。

 there are several others， as I said， there is a token， there is a docker。

We have basicOth TLS so this is the basics for us to be able to create in the next class we can create other classes with these types of concepts that are most used。

 so guys that's it， so if you liked it in the next class we will continue working here。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_35.png)

![](img/60ab21d1ac32ae608f3636a56c9df4fe_36.png)

And that's it， if you have any questions or concerns。

 you can ask them on our course forum and see you later。



![](img/60ab21d1ac32ae608f3636a56c9df4fe_38.png)