# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p193-P193-理解服务账户--BV1QMAgzBE2F_p193-

Hello to all students Well， one more lesson here， this time we will quickly learn about the services。

Our server account basically Kubernetes。They have regular users that are managed outside the cluster by as humans and that connect to the clusters。

And there are also service accounts that we will see later， but this time we will see how。

Is that it works， how does it connect， and how does it work？

So pretty much regular user accounts are global and can access multiple namespace types。

In our cluster， if the service accounts are restricted。

 they are restricted to the namespace type only。Specific this is very important because it ensures namespace case isolation。

For example， if you want to work with an API server it receives a request from a Po end。

 your credentials only apply to your own namespace， so Kubernetes manages that。

He manages the service accounts on behalf of each pot we made。So let's see how it works。

We have our cluster up and running。If he doesn't have it， let's see。

 at least the master has to be running。And basically he will manage all of this。

 then he makes an instance in that pot， assigns that pot a service account and account type。

Of service， it identifies every process when it is， when there is an interaction with an API server。

Is basically each service account has a set of credentials mounted in a secret volume。

And each namespace has a default service account which is called defaultult。So when you create a pod。

 it is automatically assigned to a default service account， default unless you specify it。

Let's see how it works， let's create a separate account file so we can change this。So let's go。

 you can give it whatever name you want， but the extension has to be the same。

 just like what we have， already done in past classes。So let's make our insertion here。

 it will be a simple file。In the configuration we have here our API's version version 1 and the typepe card。

Then it will do account is the name server， custom Ser account。That alone is enough。Let's save。

 let's go out for a while。The file is here and we're going to create a QUB CTL create and let's make people be able to create that service account。

See if it was created， you can even view it on QB get out。We have the default， right。

 which I already mentioned。It is created automatically。

 but it already has another one if we want to view it in detail。How does it worked。

 we can give a get count， which is the service we want。It's the name of that。

 of that service that we created， which by the way we created with the same name。

Of the file to make it easier is the name of the extension。Look here， as you can see， his own secret。

We have here its name， the default namespace， its name or when it was created。Your ID and a token。

You can see here the name here will be the same。What will change are these letters？

Let's say endings and everything is shuffled， so it's random。If you want to see it。

 you can use it Okay， just copy this entire name and view that get our secret here。



![](img/b34f3a655c36a7a6531351308d7f9c34_1.png)

So， if so， you will see a lot of information， a lot of information， look here。



![](img/b34f3a655c36a7a6531351308d7f9c34_3.png)

It started here， our archive。We have a key here， a fairly large certificate。

 we have our namespace and it's token。And his type。Like， it's a secret。

 so it's used so we can synchronize all of our pots。



![](img/b34f3a655c36a7a6531351308d7f9c34_5.png)

![](img/b34f3a655c36a7a6531351308d7f9c34_6.png)

So here you have all our services， your ID， and all our settings。

EEO Namespace De here as we didn't change anything， we didn't make any kind of modification。

It will work in default mode and that's it。It's over people there's even the type we configured here。

 which is the Kubernetes Service account token 4。

![](img/b34f3a655c36a7a6531351308d7f9c34_8.png)

People can work， and every time you create a service like this。

 it has its certificate here to guarantee。

![](img/b34f3a655c36a7a6531351308d7f9c34_10.png)

Security so we are showing you more how the security part of our cluster works。

Hear from our Kubernetes。So this is just another curiosity to know how it works in more detail。



![](img/b34f3a655c36a7a6531351308d7f9c34_12.png)

Finally， we already created a service in the last class about doorsors。



![](img/b34f3a655c36a7a6531351308d7f9c34_14.png)

So if you want to take the test， put your name here so you can discover the secret and then give it。



![](img/b34f3a655c36a7a6531351308d7f9c34_16.png)

A get secretcr on it， you will see the same result here。So that's it， just so you're curious。

And let us continue our course， Hus to everyone。

![](img/b34f3a655c36a7a6531351308d7f9c34_18.png)