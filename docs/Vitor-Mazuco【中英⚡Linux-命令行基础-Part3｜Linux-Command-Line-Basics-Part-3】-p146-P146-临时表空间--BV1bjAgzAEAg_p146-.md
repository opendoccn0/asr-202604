# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p146-P146-临时表空间--BV1bjAgzAEAg_p146-

Hello， all students。 Well， one more class that we are going to talk about。

Let's continue talking about the other space blog here on Oracle Database。

And let's talk about temporary space， which is abbreviated as temp。

They are temporary because the organ can work better。

He can do this so he can specify the use of this type of space， which is very common for you to use。

Temporary things that are later removed。Several sort operations that do not fit in memory and are then discarded。

Okay， it's the same logic that exists in the Linux tempemp directory。In this case。

 Oracle also works with this correctly， then they are removed。

 the name itself says they are temporary and only last as long as the database session exists。

After that it automatically removes it。He has a pattern。

 in it you can create a standard spacetime temple。You can even change it。

Then you use the Al database default temporaryary command this is the syntax。

I'm showing you default space。That was whatever name you wanted。

So this is the way we can use or change something that already exists correctly。

If you want to view or locate which ones are temporary， we can run this command here。

We use the old and the properties。We have one here， the default space is already created。

 but you can create others。Obviously， but we can change it too。

And we can also view the space that was allocated to it。



![](img/27848eb2d57cbe8d8839fe79028358a5_1.png)

What is this command here select from DBA Temp Free space？



![](img/27848eb2d57cbe8d8839fe79028358a5_3.png)

Then you see how much was allocated。

![](img/27848eb2d57cbe8d8839fe79028358a5_5.png)

The total space here， which was allocated correctly。

 so in order for you to be able to create a new time space and use another one。

 you have to do the creation end。Then make the change correctly。



![](img/27848eb2d57cbe8d8839fe79028358a5_7.png)

So let's show you how it works in this case here。So let's create a new one。

And I'm going to set its size to 500 mega。Create temporary space okay， that's the command。

Name it time2 or time3。Anyway， tempemp file right， the file name is the size allll leave its size at 500 mebytes。

 which is already considerable but if you want more you can add it， no problem。

 let's give it a select， let's visualize its size， let's use bytes here。

 let's divide by 24 then again for 1024 if not it will leave it as kilobytes and then by megabyte。



![](img/27848eb2d57cbe8d8839fe79028358a5_9.png)

![](img/27848eb2d57cbe8d8839fe79028358a5_10.png)

Temp2 here， that's what we created。Here is the right path in the Bara 001 directory。

It was very important for us to create a specific directory for the Oracle database。

 so that it would be。All organized by your version and your product。



![](img/27848eb2d57cbe8d8839fe79028358a5_12.png)

As I said， there are a lot of products， so everything is separated in a much more organized way。

 so here's the full path in case you want to see it there in your terminal you can view it。



![](img/27848eb2d57cbe8d8839fe79028358a5_14.png)

Here is the time that has already been created， it is already created by default。

 so here is its path correctly。And that's our， our status at the moment。



![](img/27848eb2d57cbe8d8839fe79028358a5_16.png)

And now， what are we going to do， let's check what the standard time is。

You have to visualize this from here first， so let's go to the default space or the default time space is time。

So what can we do change this from here？

![](img/27848eb2d57cbe8d8839fe79028358a5_18.png)

So if we want to change or remove it， you can come here and drop it if you want， or。



![](img/27848eb2d57cbe8d8839fe79028358a5_20.png)

Give a drop in time no。In normal time。Let me visualize it here for you。No。

 it is not possible because he was the standard。

![](img/27848eb2d57cbe8d8839fe79028358a5_22.png)

So we have to do what we have to do， change our tablespace time， create it。



![](img/27848eb2d57cbe8d8839fe79028358a5_24.png)

Then change it to another one， so let's recreate our space to time here and let's swap it here。



![](img/27848eb2d57cbe8d8839fe79028358a5_26.png)

![](img/27848eb2d57cbe8d8839fe79028358a5_27.png)

Alter database。Space。

![](img/27848eb2d57cbe8d8839fe79028358a5_29.png)

Time 2。And let's visualize it again， then yes， we will be able to eliminate it。



![](img/27848eb2d57cbe8d8839fe79028358a5_31.png)

![](img/27848eb2d57cbe8d8839fe79028358a5_32.png)

Here the default space temp2。Although we have， right， our other one there。



![](img/27848eb2d57cbe8d8839fe79028358a5_34.png)

Let's see， here we have time and Time。2 and he is our standard now， yes， we can do our own removal。

Then you can use a drop tempo space。

![](img/27848eb2d57cbe8d8839fe79028358a5_36.png)

And select the name T here。That's what we did。

![](img/27848eb2d57cbe8d8839fe79028358a5_38.png)

The correct removal is for you to check whether the time has actually been eliminated。



![](img/27848eb2d57cbe8d8839fe79028358a5_40.png)

Two was what we wanted to remove。

![](img/27848eb2d57cbe8d8839fe79028358a5_42.png)

And if you do a select there in the command， there you will see that there is no more time。



![](img/27848eb2d57cbe8d8839fe79028358a5_44.png)

It was removed correctly。

![](img/27848eb2d57cbe8d8839fe79028358a5_46.png)

So you can't remove the default， but you can create another one and make a change yes without no problem exactlyact。

 so that's it， if you liked it， if you have any questions ask us in our course。



![](img/27848eb2d57cbe8d8839fe79028358a5_48.png)

![](img/27848eb2d57cbe8d8839fe79028358a5_49.png)

Huggs to everyone。