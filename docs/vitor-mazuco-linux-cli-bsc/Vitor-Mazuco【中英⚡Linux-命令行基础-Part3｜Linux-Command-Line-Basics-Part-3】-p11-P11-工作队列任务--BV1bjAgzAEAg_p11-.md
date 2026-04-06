# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p11-P11-工作队列任务--BV1bjAgzAEAg_p11-

Hello to all students。Okay， one more lesson， this time we are going to show you how to create a work。

😡，The thing is， the job is basically a queue of tasks here in our Kubernetes。So basically a cu。

 it is a type of task to be performed。A task that we can process and execute each task until that queue is finished。

So we have several types of concepts of what a queue would be， a cu that has created something。

Then we consume it until it's finished。Until it resets here on the site itself。

 in the website's own documentation， there are even some examples。At Run Jobs we have our work。

 which is our parallel。We have two here， two examples we will use another one here， in this case。

 so we can show you。We will even use the replica set。O replica set， he will take care of our theme。

 our task fair。And it is also what will ensure that the new pod is created in case of our machine failure。

Okay， so do you have it， I'm going to open two terminals。



![](img/8b9ec0121608c4425f05497c9c9fa239_1.png)

Because I'm going to work with a little bit of concurrency。

So I'm going to show you how it will look practically in real time。

So let's basically create a new replica set here on our Linux。



![](img/8b9ec0121608c4425f05497c9c9fa239_3.png)

So let's open it here， I'm going to create another new file here， it will be a standard replica set。

 okay， there won't be any big news。

![](img/8b9ec0121608c4425f05497c9c9fa239_5.png)

I'll call it Rs。Remembering that these files are available for you to download。

There will be our chapter， our lips。Repla normalmal set， Okay， there's nothing new here。

It doesn't matter much， we are going to create a replica set we already did。In past classes。

 even our lips， which is where we will use it。Then at the end of the class。

 we will use this one from now on so we can remove it， you'll see that it will be very interesting。

 let's just wear our necklace， Okay， here is everything standard template our other lips here container has everything standard。



![](img/8b9ec0121608c4425f05497c9c9fa239_7.png)

Let's save it here and let's create our file here。So let's apply。Apply minus F R and S like this。

 okay？Let's create our set。If you want to visualize， you can useDe anyway， but it's not the focus。

 it's our class Now what are we going to do， we will use a portfolio so we can access our interface。

Okay， we can access our image here on our local host。Okay。

 so what are we going to do Let's create a GetPs， let's create a variable here in the shell。

 our Linux terminal Sure， so let's create a shell， a variable called iPod which will actually be our command here what will he catch it will extract our label which has our work metadata and will use it as a variable？

Then use port Ford in this variable of ours here。We will use the strong port to make it accessible。

Port 8080 is the default port 8080， but if you want to access another port， feel free， okay？

But you can use it， it's a standard port for us to use。Hey， let me create our variable here。

Press enter afterwards。Now， yes， we will see our strengths appear。These two parts here， one for IPV4。

And another one for IPV6， so IPV6K， just access here look。

 along with the brackets IPV6 remembering IPV4 is also here。So let's open our browser here。

 open another terminal。

![](img/8b9ec0121608c4425f05497c9c9fa239_9.png)

I'm going to call our browser here and open our local host。

It will open and our room will have the image of our touch so we can use it。

Let's access the MK serverver tab。It's down here， MK works here。Here are all our queries。

 all our cues that were created just so we can。Actually test whether or not it is working。

And here we can see everything okay， obviously we can do this through the terminal itself。

 through the command。

![](img/8b9ec0121608c4425f05497c9c9fa239_11.png)

But leave him here for now。Leave him standing here， leave it here aside for now。

 let's go back here to the terminal and create a service so we can expose our queuee。



![](img/8b9ec0121608c4425f05497c9c9fa239_13.png)

We are not going to create one more file， one more， a manifest called service scale。

Let's create another file here so we can work here。



![](img/8b9ec0121608c4425f05497c9c9fa239_15.png)

And our Kubernetes， so it will be a common service， here's the name。Open your eye there to access it。

There is nothing new， it will not just be a service that will be given on port 8080。No。

 the TCP protocolcol， that will be our service that we are going to create only this。

Until tell our lips， our lips will be the same as we did in our replica set。

Because you will see a really cool tip when removing， we will be able to delete everything。

 it will be very interesting。

![](img/8b9ec0121608c4425f05497c9c9fa239_17.png)

Then save your file here。Let's go back here to our terminal and let's apply it right。

 you already know how to apply CTL， right？Less F services。Okay， great， let's create。

We have already created our service now we do what we have to use， what we can call our main server。

 which is this one。

![](img/8b9ec0121608c4425f05497c9c9fa239_19.png)

Our file here says she can create ours。Our queue is up to here on our GitHub。

 here is a reference of how it works。Okay， it's a kind of open source project here。

 it's okay that it helps us understand how。Our Kubernetes works Sure。

 but for that we are going to create a shell and we are going to create a shell in our Linux and run it。

There will be a strong bond in it。We can do so that we can create without。

No cues at once This will make things a lot easier， so if you missed it in the Shell script class。

 go back to ours。Ontar Shell script session。We are going to use that concept we saw in class about interaction。

I will create test call shish shish shish from。

![](img/8b9ec0121608c4425f05497c9c9fa239_21.png)

Of the shell， we're going to be using it here， Hey， let me open our file here。

So let's create our file here and test it。Let's create a queue， which is the curl command。

If you take this command here and run it in the terminal， you will get the same result。

But we will want to Additionally， we will create 100 items okay。

 let's use the interaction and we'll run the same command until we create 100 from 0 to 99。

Zero counts in this case， then it is 100 in total， but since my machine is a little powerful。

It's a bit fast， so I'll create a 300 row， just run the She command three times。I will create 10。

 I'll create 300， but if I have a weaker machine， it'll only run 100。Just once。Exactly。

 so I'm going to create it without cues here on our server and you'll be able to view it here or at。



![](img/8b9ec0121608c4425f05497c9c9fa239_23.png)

![](img/8b9ec0121608c4425f05497c9c9fa239_24.png)

Own terminal as well， So whatever， we will save both of them。



![](img/8b9ec0121608c4425f05497c9c9fa239_26.png)

And now， let's execute。Now let's do a bash Now bash test。Our shell script and it creates 100 at once。



![](img/8b9ec0121608c4425f05497c9c9fa239_28.png)

Let's open Java here and create 100。Do you see here， I've already created a little screen。



![](img/8b9ec0121608c4425f05497c9c9fa239_30.png)

He will create without cues。

![](img/8b9ec0121608c4425f05497c9c9fa239_32.png)

Let's just say it like that。

![](img/8b9ec0121608c4425f05497c9c9fa239_34.png)

So he will create the password here and then， when we manage to create it， he will。

We will create 100 objects， we can also see this in our terminal。Look here， it was created here。

 it will create more or less this type of message here， C， each of them will have a unique ID。



![](img/8b9ec0121608c4425f05497c9c9fa239_36.png)

You can view it here。Each of them will have a unique ID。

 and it will be shown to you here how many were created here in R。Machine and you can also。

 in addition， see it through the terminal itself。

![](img/8b9ec0121608c4425f05497c9c9fa239_38.png)

So to use aki and see which ones were created， you can see its status here if it really was。

Created or not， here our command is fine。So after that now we're going to create what we've already created here some cues here it doesn't matter what number you have here。

 it could be 300， it could be 100， it could be 10， it could be how many you want。

 it is important that we understand the concept， and now what are we going to do now comes the interesting part Now let's create a job to reduce this cu。



![](img/8b9ec0121608c4425f05497c9c9fa239_40.png)

![](img/8b9ec0121608c4425f05497c9c9fa239_41.png)

![](img/8b9ec0121608c4425f05497c9c9fa239_42.png)

It will consume this queue until it is empty。

![](img/8b9ec0121608c4425f05497c9c9fa239_44.png)

So that's our goal。

![](img/8b9ec0121608c4425f05497c9c9fa239_46.png)

So let's go back here， create another file， call it jobb consumers， which is where it will consume。

Our file。A manifesto， sure。So here we will create our job， it will have our labels。

There's no big news here。Even our lips have our consumer name。

 our label chapter that we will use to remove。After， there we have our fifth parallel。

We will use a maximum of five pots for this。And the rest， I don't think there's anything big。

 any kind of news。Our template metadata templates are not available here。Our lips。

 which in this case， would be our labels and our arguments。

These are arguments that we have already used in past classes。Let's create our Keegan。

 you can view it here。So here we have Archkegan， it will come out when it is completed。

 he's going to take the path we used here， which is what it is and 8080 doesn't even work。

And here comes ourQ， if you have any kind of problem， it restarts。If necessary， OK。

 so let's go with a maximum of five posts， this will be our resource limit here。

The competition field was ignored because we are going to leave it at the door of our worker。

It's true， so that would be our big news in this class here。



![](img/8b9ec0121608c4425f05497c9c9fa239_48.png)

So with that， now what are we going to do， let's create this job where CTL Apply F is the job consumer command。

We could create our own work， and now let's look at our get posts。Let's see that we created5。

 we created5， 1，2，3，4，5 posts you can see that it is running and it is removing our configuration here。

 we have five pods running at the same time in parallel and it will work until our queue is empty。



![](img/8b9ec0121608c4425f05497c9c9fa239_50.png)

In other words， this number here will start to decrease on its own， so it goes to 57， 56， 55， 54，53。

 it decreases until it reaches0。

![](img/8b9ec0121608c4425f05497c9c9fa239_52.png)

You can view it here or you can view it from the status itself。

You can see here which ones are actually being consumed， which ones are being reduced here。



![](img/8b9ec0121608c4425f05497c9c9fa239_54.png)

In fact， RQ is 0。

![](img/8b9ec0121608c4425f05497c9c9fa239_56.png)

You can see that it was quite fast， it was already created， it was already completed。

 it was already finished。

![](img/8b9ec0121608c4425f05497c9c9fa239_58.png)

![](img/8b9ec0121608c4425f05497c9c9fa239_59.png)

You see， even very quickly， today there will be more lines created， but anyway。

 just to show you that our jobs ended successfully。



![](img/8b9ec0121608c4425f05497c9c9fa239_61.png)

![](img/8b9ec0121608c4425f05497c9c9fa239_62.png)

It has already been reset here and our status has gone。You can see it's from our running。

 then he will wait here， our container will successfully complete our five jobs。So guys， that's it。

 it's been successfully completed here。So guys， that's it。

 so you can see that it's a list that we have here。



![](img/8b9ec0121608c4425f05497c9c9fa239_64.png)

![](img/8b9ec0121608c4425f05497c9c9fa239_65.png)

It has already been successfully completed， here is our list。So guys， that's it。

 so you can see our get pods， which has been completely reset and we can delete the most。Interesting。

 what can we use， the KIB CTL Delete command？Then we will remove our reapply set， our SVC service。

 our job。Let's delete our three files at once。So be careful， delete the file。

 do not delete our objects， here we will filter by chapter， by the chapter label equal to jobs。



![](img/8b9ec0121608c4425f05497c9c9fa239_67.png)

This chapter of oursHere is here。She is in our service。And it's in our job consumer。



![](img/8b9ec0121608c4425f05497c9c9fa239_69.png)

So that's why we'll be able to remove them all。Come here and we'll delete everything at once。

It's a very interesting tip， we can remove them all， that's why it's important to create a label。

It's important to work with labels so we can remove everything and delete everything。

So folks that's it okay， so if you want to recreate， just recreate the files here， recreate our cues。



![](img/8b9ec0121608c4425f05497c9c9fa239_71.png)

![](img/8b9ec0121608c4425f05497c9c9fa239_72.png)

See it here in real time， on the website itself， on the web itself。

 or using the query command itself。It is also possible by command。

 this status command here for you to view。You will visualize everything， so guys， that's it。

I hope you enjoyed it and if you have any questions， you can go to our course forum。Hugs to everyone。



![](img/8b9ec0121608c4425f05497c9c9fa239_74.png)