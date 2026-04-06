# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p143-P143-创建表空间--BV1bjAgzAEAg_p143-

Hello students， Another class Now we are going to learn how to handle some of our spacetime here in our database。



![](img/ff169e849685c89bd960c7808fb8539f_1.png)

Oracle data， so remember to leave it in startup mode。

 something we already saw at the beginning R of our course。

So first we're going to have to create a new one。We can't use the ones we already have Obviously leave the ones you already have aside。

 let's learn how to create a new one， so let's create a new table space and let's finalize its size。

It is important that you determine its size so that you have greater security that it does not comply。

Make a compromise of our entire hard drive， among other databases in our system。Anyway。

 it's good to set a limit。Let's put here an example of what limit you can choose the size you want。

Obviously， as long as you respect your overall space limits。So what would it be like？

Here we use the createreate Space command。And put the name here， for example， tablespace。😡。

A tiny table。Table space。For example， any name you want。Then you put it here， then your data file。

Where will you stay， what would be the name of our space file？An underline Data Ready DBFO。

 this is a nomenclature that you should use correctly。And put our size here， for example size。

1 mega is too little， it's just so we can test it。You don't need to create a very large space。

All done We created our tablespace， so the name you have to define after the data file。

 where it will be， our file。And its size。So with this， we can also see whether it was created or not。

Here it gives a C。A C s here so we can clean here and use a select command so we can visualize。

I'm going to run this command here， select space Na。Let's filter by name， by the name of the file。

 the data file， and we will show it in bytes so we can view it here on our。

And our data files archive。When you copy and paste， it shows how many lines it was。In this case。

 there were six， just one， out of curiosity，1， 2， 3，4，5，6， it generates automatically。

So here the name is fileile name， which are the two columns that we created in MB。

Remember I told you that you already have it？

![](img/ff169e849685c89bd960c7808fb8539f_3.png)

Space created are these here。

![](img/ff169e849685c89bd960c7808fb8539f_5.png)

System。Of users is the TPM that is not here， but its size is 900 MBbytes and its location is here。



![](img/ff169e849685c89bd960c7808fb8539f_7.png)

Remember the directory we created there， 02 in the daytime， so look at them here。



![](img/ff169e849685c89bd960c7808fb8539f_9.png)

If you want to view it， you can view it here。The6。It has 510 M10 mega。We have TBBS here。

 it's the exact users that we created。Our space1 is also created and placed in different directory than 01。

So this is the the curiosity here。So you can see it， here is the complete path。

If you want to access it on your Linux， go to your system and this one right here。

So what are we going to do？We created our tablespace。 What are we going to do next。

 Let's create a table。Then we will talk about tables， no oracle。

 but we can associate our table with our table space and leave it indexed， let's say。

Like this in our space。So what would this be like？I don't know， L。



![](img/ff169e849685c89bd960c7808fb8539f_11.png)

Scr semicolon。The same createreate tableable command so far it's the same thing from the SQL language Create Table table 1。

 the ID columns column 1 column 2， the type of column you will want to make。

Its insertion and associated with the type space space， a certain name that we created just now。

All right and ready。The table will be created successfully。

 so look how cool it was created here successfully。And let's do a test， let's do an insertion test。

And let's max out his one mega limit here。His size， Omega， let's see what happens if we blow up。



![](img/ff169e849685c89bd960c7808fb8539f_13.png)

Let's do a large insertion of large content here， for example， 10，000 lines。Lines they are columns。

 random numbers。It's here in column 1， it will be numbers only。Inserting values。

 let's create a loop here。Copy and paste this command here。Make an entry from 1 to 10，000。All right。

 then it shows our place SQL procedure completed successfully。Let me clean the screen here。

Two semicolonons， and now let's look at our free space。We created it， 10。

000 lines we see the total size available。How free space is with this command？It's very similar here。

 we use free space and then call it the name of our table space that we created now for us。

Be able to view。Okay， here we have space one。

![](img/ff169e849685c89bd960c7808fb8539f_15.png)

There are no lines selected here for us to view。In other words， there is no space of any kind。

If we were to do another insertion again， it would most likely give an error。

So let's see here to make another insertion here。

![](img/ff169e849685c89bd960c7808fb8539f_17.png)

![](img/ff169e849685c89bd960c7808fb8539f_18.png)

It gave an error， see， it was not possible to insert it and extend what we have already kind of exhausted here。

Ours， our time， the space， what？What would that be like here we have two options either you create a table or you create a table of a time space。



![](img/ff169e849685c89bd960c7808fb8539f_20.png)

![](img/ff169e849685c89bd960c7808fb8539f_21.png)

With the possibility of high income， so to speak。If he does。Reach let's say a limit。

 you can increase it a little， put a margin of tolerance。

Let's say that limit are the Altar table command。So what would it be like here？

It would be more or less this command here， alterder database here。

So the data file configuration and put here a resize of 10 megabytes for example， we can increase。

From1 to10， obviously， or it can decrease two， but it is always increasing。All done。

 it has been changed successfully； if we do our insertion here again， we will see it successfully。屎。

In table 1。So we did it。Now let's insert it again。Successfully。Exactly。Or you can create one。

 like I said。Create a space with a tolerance already in place。

Do you already have a tolerance process that can be used？So what would it be like in this case。

 this command would be create space？Table 2。Here in the file data is our name， I already have it。

Swap Space2 here。It's a mega size， but we can use autoextend。Changing here to ours is a tolerance。

 let's say that it increases up to 20。So that's a possibility here， of increase。

Just a possibility for you to be able to self expand。This is the correct command。

Here is a different version of the auto extend next 10 mega maximum 100 mega correct。

So we use autoextend on。The next 10 mega is the maximum 100。

 the default size remains the same as mega， so this is a way for you to create a term with the possibility of increasing automatically。

Well， folks， that's it。I hope you enjoyed it and if you have any questions。

 you can ask them on our course forum。

![](img/ff169e849685c89bd960c7808fb8539f_23.png)

Hugs to everyone。