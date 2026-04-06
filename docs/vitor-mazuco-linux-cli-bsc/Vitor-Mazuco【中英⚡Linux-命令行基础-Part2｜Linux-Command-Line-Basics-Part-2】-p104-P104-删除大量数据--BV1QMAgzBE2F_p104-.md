# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p104 P104 删除大量数据 [BV1QMAgzBE2F_p104]

Hello everybody Well in our class today we are going to talk about how you can remove large data from volumes in your MongoDB and obviously we're going to be removing large volumes of data。

 we will also input large volumes of data so for that we're going to create here Let's create a function here so we can create more than 1 million documents in a collection。



![](img/fce75f1240ebbb4694f22991084368d4_1.png)

![](img/fce75f1240ebbb4694f22991084368d4_2.png)

![](img/fce75f1240ebbb4694f22991084368d4_3.png)

![](img/fce75f1240ebbb4694f22991084368d4_4.png)

In our world， in other words， there's a lot of stuff and a bunch of documents are enough for us to play around with。

 a little bit， what about our MongoDB， let's actually create the same type of document。

 but we just want it to be in large quantities。

![](img/fce75f1240ebbb4694f22991084368d4_6.png)

![](img/fce75f1240ebbb4694f22991084368d4_7.png)

![](img/fce75f1240ebbb4694f22991084368d4_8.png)

It could be the same。So if you go and get our file that is available for you to get the codes for this。

Class， let's create the Fvar here。

![](img/fce75f1240ebbb4694f22991084368d4_10.png)

Let's create a document here that would actually be this one， the4 bar， but something very simple。

Here everything is fine， but it will be from 1， from 0 to 1 million6 for us we have to create here and press enter。

It will take a long time， depending on the type of your machine， the type of your server。

 then you can see that it takes a while。

![](img/fce75f1240ebbb4694f22991084368d4_12.png)

![](img/fce75f1240ebbb4694f22991084368d4_13.png)

A little bit because we are going to create more than one million documents。

 so it's a little bit big， a little bit tall。

![](img/fce75f1240ebbb4694f22991084368d4_15.png)

So it might take a while there。

![](img/fce75f1240ebbb4694f22991084368d4_17.png)

And then， guys， let's test it， actually two techniques。

 so we can do the removal and show the time calculation。



![](img/fce75f1240ebbb4694f22991084368d4_19.png)

![](img/fce75f1240ebbb4694f22991084368d4_20.png)

How long did it take for your MongoDB to remove all those 1 million documents that were inserted？



![](img/fce75f1240ebbb4694f22991084368d4_22.png)

There in your database。

![](img/fce75f1240ebbb4694f22991084368d4_24.png)

So， for example， we have one way and we have another command， right， which you will see that。



![](img/fce75f1240ebbb4694f22991084368d4_26.png)

We'll drop the time drastically。

![](img/fce75f1240ebbb4694f22991084368d4_28.png)

For you to compare， what is the best thing for you to use in your daily life？And also。

 this type of technique is also very good for you to see your server's performance from your machine。

 so you can go and see if you can handle it or not。



![](img/fce75f1240ebbb4694f22991084368d4_30.png)

![](img/fce75f1240ebbb4694f22991084368d4_31.png)

A large volume of data， whether it supports it or how long you can mark to enter or even。

Delete1 million documents All done， it was created here， the amount of documents。1 million OK。

 you can even see it here with the F command。

![](img/fce75f1240ebbb4694f22991084368d4_33.png)

See if you found it here， look。So here we have a bunch of document content up to 1 million。Guys。

 that's a lot， so they are basically the same documents， except for the object ID。That's fine。

 but the rest of it has all the same types of content and fields here。So there is no difference here。

Now， what we have to calculate is what and how long your server can remove this。

One million amount of content at the same time but guys， let's create a variable here ourtime remove。

 a function in fact that will calculate。

![](img/fce75f1240ebbb4694f22991084368d4_35.png)

What is the date now So get time， then he will run this command here。

 remove and then the name and then when he finishes doing the。

Removal it will create one we create another time variable here， that is。

 the time difference between one command and the other。

And he will give it to you here in milliseconds What about our MongoDB， okay。

 so it will print you in milliseconds， the less。The less time， the better， What about your server。

 the longer the time， the slower your server is？So this is good for you to be able to calculate your performance。

 so you can do these tests on different machines， on different servers， and see how good。

It's your machine， so you come here， create the variable time remove。

 then you call the variable time remove。Remembering that this is pure JavaScript Okay guys。

 so it's a mix of JavaScript as a DB and here it is， the removal took 3，8001，00ths of a second。

Your name may seem different to you， if it's a number much higher than that。

 then your machine is probably a bit older。Your processor is a little slower than that if it is below that number then your processor is better than mine which I am doing here in our class then。

So you can see the difference。But guys， as we use two types of commands text and text text in one。

If we replace these commands here with the D command。

 you will see how it will make a difference right away of ours。

Removal to see how this value will drop dramatically so this is very interesting for you to be able to optimize the time of removing content in your MongoDB。

 so imagine several types of scripts running at the same time。Using the remove command。

 but if you use the D command， you will how you will be able to optimize。Plus。

 the processing time of your database。So I imagine several types of clients using the Remove command and at the same time using the D command。

So imagine the agility and ease of transaction。Then for milliseconds， then let's create again。

So far the， let's create again Gu， these 1 million documents and let's create this variation again here。

 this team removes， but let's just change the remove point to a drop point so we can see there。

The difference between one and the other， so you can see that it really pays off to use Drop drop much more than remove。

And if we do the removal here， we will even create another code here。

And we reentered the1 million documents。If we can create another type of variation here。

 bar time removes the difference here that we use。

![](img/fce75f1240ebbb4694f22991084368d4_37.png)

The Db drop command。So， we just have a difference from the past command and if we use called again this variable。

Here remove you can leave the field empty right here it will call。

This variable here that we created all this here， then he will see how much faster it is for you to optimize。

 then it only took 12 milliseds of a second， so what we want to show you in this class is that imagine。

gu， millions of queries。Or not millions， but a few thousand queries there for content removal。

So the drop makes a big difference and puts much less strain on your server。

So you can see that you will save time， you will optimize a huge amount of time there。

And that's our tip for you today。