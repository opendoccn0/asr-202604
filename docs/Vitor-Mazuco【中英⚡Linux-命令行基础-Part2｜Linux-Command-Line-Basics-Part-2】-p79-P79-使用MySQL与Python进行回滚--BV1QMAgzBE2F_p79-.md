# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p79-P79-使用MySQL与Python进行回滚--BV1QMAgzBE2F_p79-

Hello everyone， I'm going to talk about the Roback command。

 which is a command just like the one we used in the post。

 it is also possible and highly recommended that you use it in your MySQL。

If an error occurs in your last database transaction， whether deleting， removing。

Change in short in your database， it is important that you use the rollback， which isGo back。

And cancels all operations that were attempted to be performed on your database。

So you use Rollback here and close the connection to the database。



![](img/a92a784265d65d99b826c1fe9a2abe4a_1.png)

Let's open the Under file command here， which you can see here。What we did on purpose。

When you enter the update。

![](img/a92a784265d65d99b826c1fe9a2abe4a_3.png)

Let's try to do an update here and let's change the ID here too， and let's do the name here。

Of the column wrongrong， right， we don't have the name surname， we only have the word name。

Then it will give an error on purpose。So what do we want， we want this rollback to come into action。

He wants not to be executed。This type of are these types of changes that were made in a way that no。

 that no， that will not。To work， which will not be successful for end reasons， then we will print it。

What error did you get， what was the error that appeared in our Python script？Okay。

 and he uses the rollback command on purpose， on purpose。And finally。

 it ends the connection to our database here。All right， guys， so it's that simple， the file。

Let's run it here。Ocommando roll back， dodo my SQL。So let's use Python Ro here， but PY and pressent。

 and it will give an error here， right？In the column。In column C name Y。Because it doesn't exist。

 so a year from now。An unknown column does not exist。

 and finally it ends the connection to the database here。It was a mistake on purpose， okay， guys。

 it was a mistake that we made here on purpose， because doesn't really exist。

 then we did the rollback。

![](img/a92a784265d65d99b826c1fe9a2abe4a_5.png)

And here we close the connection with my SQL。So guys， that's it， always you， you always use it。

 when you work with databases， always work with accept exceptions。If you see an error。

 this way you will know what the origin of that error was。

