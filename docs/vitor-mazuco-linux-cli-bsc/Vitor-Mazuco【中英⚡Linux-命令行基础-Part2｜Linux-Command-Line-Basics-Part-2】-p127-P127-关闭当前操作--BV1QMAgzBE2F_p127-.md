# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p127-P127-关闭当前操作--BV1QMAgzBE2F_p127-

Hello to all students。 How are you all？Well， our class is very interesting。

 let's see how we can kill operations in our Mongo DB。

Operations would be to kill a type of execution being done there and then， in your MongoDB all right。

 guys， one type of data insertion， one type of remote connection， one of， in short。

 a type of content removal， creation of an index， in short， you can manage all of this。

They all have separate operations， not even Linux。Each one has its own operation and you can kill them according to your needs in your MongoDB。

So this is very interesting to be able to better manage our database， so what are we going to do。

 are we going to use it here or are we going to do a test first， let's use the test database。😡。

Let's insert a collection of 10 million documents here， so let's insert 10。

Millions of documents at once here in our current collection。Okay， it's just one， a test really。

 okay， we're going to do it， so do the tests。PressEnter it will take a long time。

 you can do it depending on your CPU or depending on your computer processing。

So we're going to do the creation here， I have already created this class previously。

 so I'm just going to do a find so we can see it here， look。Give a find， we have more than 10。

 we have exactly 10 million documents。Okay， so we put a lot of content。

And now our goal is to do what？We create an index。We can create an index。



![](img/0c37e8608750590fca504b4f839f1cbf_1.png)

We can， obviously， open another little key here in our MongoDB and view this operation。

In progress and be able to kill her as per your need。For example。

 let's come here and use the Test database。Let's create a type of index， a common background index。

Let's see here createreate Index。And leave it ready here， use the other command。

 which is the new thing in this class。If the current Op command。

 which would be a command to be able to view what current operations are occurring。It's our Mongo DB。

 so let's create the index here and use the top op。



![](img/0c37e8608750590fca504b4f839f1cbf_3.png)

So you can see here， here， there is some information about this type of operation。

 date and time here。

![](img/0c37e8608750590fca504b4f839f1cbf_5.png)

The current Op time。Here we have the type of command that we are doing here。

 the creation of the current index OpP Test， to see that it has already ended here。

 so we managed to catch it right away， but if you have a slower machine， let's say。A slower machine。

 so it will take a little longer to create these indexes。

So that's what I wanted 10 million so here we have the name of the command that you created。

 so that's it folks， all your operations at that time， have your ID。

 which would be your unique identification for that operation。So if， for example。

 you wanted to kill this operation， you just need to get the command that will do it。

What the app is putting this exception， your number。This is your identification in MongoDB itself。

 so I'm going to look here at the type of operation that the database is。



![](img/0c37e8608750590fca504b4f839f1cbf_7.png)

Here is the test， the type of command you did here， look。



![](img/0c37e8608750590fca504b4f839f1cbf_9.png)

The insertion。Creating an index。Message here， what did your result hear？So here it is。

 the message Inex beyond background progress。

![](img/0c37e8608750590fca504b4f839f1cbf_11.png)

It gives you the progress right away， so we have all of this here for you to see。

 separated by commas。

![](img/0c37e8608750590fca504b4f839f1cbf_13.png)

![](img/0c37e8608750590fca504b4f839f1cbf_14.png)

Another type of operation is the log operation。The operation I am here logged in from the admin database。



![](img/0c37e8608750590fca504b4f839f1cbf_16.png)

Well guys， this is a type of operation that he always shows and if you want， for example。

 kill this operation here of creation， right of our index。So you come here。

 get the numbers here from the Opid 81，237。So you memorize the number here。

Paste this type of debug command here。The number is here。

 so we have to change it to this number here。The op of all。All operations have a unique ID。Okay。

 so you come here， you want to delete all the numbers and insert the operation and press enter。

Then he deleted it。So he actually killed that operation since the operation was already done。

 there was no time， but if you want to do some kind of operation， it gets stuck。This is very common。

 a type of operation in your MongoDB has blocked your client's connection， it has stopped anyway。

 so you need to kill him because he is very useful。

In some cases you need to kill that operation so you can unlock or unlockblock it。

Your own MongoDb on your server。All right guys， so this is an important tip for us to be able to visualize Okay。

 a very interesting part， you can use this in any type of operation of yours。

 take the tests and let's move on to the next class here on MongoDB administration。



![](img/0c37e8608750590fca504b4f839f1cbf_18.png)