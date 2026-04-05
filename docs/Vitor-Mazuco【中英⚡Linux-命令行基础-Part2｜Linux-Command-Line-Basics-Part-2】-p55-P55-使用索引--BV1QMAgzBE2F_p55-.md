# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p55-P55-使用索引--BV1QMAgzBE2F_p55-

Hello to all students。Well， in our class today， we are going to work with indexes。

People who would basically be some indexes in a database。

These are information structures for you to improve， to save time when executing your queries。

All queries of some value， queries of some data。This allows us to organize much more。

 save much more time， and optimize much more because it's like making an analogy to the index of a book。

 for example， that you have there。An index of a book or a table of contents。

With all the information on one page so you can go straight to it。

So you can go to page XYZ directly without having to flip through page by page until you。

Find what you want， so this is a very well applied analogy or why to use indexex in a database。

And why too？And what are they so here we have one of the most used in MySQL， which is the Beary mode。

You can come here to the official website link， we have what is most common。

The default for all my SQL index types。Then he can do it too， all engines support Windows Btri type。

Okay， we also have the hash type which is much less used。

The hash type is only useful for differentiation and equality。When you want to use the equal signs。

 the operators here are equal to equal equality。There we have others two， index types 2。

 like ours is the Test index。They are now used much less。But guys。

 what we basically need to know is how to place an index， how to create an index。

In a table and how can you locate them？So how can you work with them？Basically。

 how to work with indexex。

![](img/03ebb973b4dff766c1f7153060d6d035_1.png)

You must have Al table permissions on a table。So the user you created must have permissions to alter the table。

So， for example， let's make the database text show tables。

Here we have some tables that we created throughout our course。

 let's create another table here with an NODB engine。So let's create a table here。Books， for example。

 that contain what the ISBN， the author title as the primary key will be the ISBN， which。

It is a unique number in the world， which is the International standard book number。

 which would be a unique number in the world。Entirety of that book。

 then all books must have the ISBN。So， since it is a unique number。

 nothing more than creating a primary key for it， however。

 let's create an index with the author's name and the title， because it is also very useful because。

There are also no identical titles by the same author of different books， unless it is Edition 1。

 editionition 2。Like these updates， but it's really cool。

It is very useful to use an index for these two types of columns。

So it's very simple and very easy for you to create an index。

 if the Al table command is for you to alter your table which is index books， that's fine。

The word index will already add a B3 type index by default。



![](img/03ebb973b4dff766c1f7153060d6d035_3.png)

Then it will automatically add a Bitcoin type index to the name。



![](img/03ebb973b4dff766c1f7153060d6d035_5.png)

Everything is fine here， underline Oor， so it's an index of the author type in parentheses around the column。

So in this case here， my author will be the column will be of the index type。

The index name is the IDX under author and parentheses the column name comma。

If you want to add more than one index and index， the name of your index is DX underline title that will。

Be the title column。So you can see how it ended up with the word index to show from books。

Look here we have it。We have here the ISBN column which would be the primary key。

 which is actually already a type of index because it is a primary key。

 so every primary key is also an index， so we always have two other indexes as well。Look how cool。

 in the author， column， author and title。

![](img/03ebb973b4dff766c1f7153060d6d035_7.png)

And in this title， column， title， then you can search。When you use the selectware command。

 you will use these words where。Then you put the column that has the index。

To make searching easier and save time， it is essential that you create an index。



![](img/03ebb973b4dff766c1f7153060d6d035_9.png)

You can create as many indexes as you want， that's fine， you can create indexes for all columns。

 so there's no problem at all。Okay， but this makes it a lot easier save a lot of time。

 so imagine a table with a few million rows。In your table。

 so this will make creating an index much easier。For each column type。

 this makes it much easier to save a lot more time。

 for you to be able to remove the index is also easy too。

Is it okay if I use the command Altar table tablebook Drop indexex？

So you put your name and the name of the index you created there。

You can also create or remove more than one。It's very simple。

 Al table the name of your tableDrop index separated by comm's Drop indexdex。The index name。

 for example， is DX author and another index you want to remove。For example。Then you use show Index。

 you can see that they were all removed successfully。Only the primary key is left。The ISBn here。Then。

 very simple for you to do here， look。The index change， but mySQL compared to Postgress is poorer。

 let's say， in terms of number of indexes。

![](img/03ebb973b4dff766c1f7153060d6d035_11.png)

So we only have the try， which is the most used and for comparison purposes， the index。

So it would be interesting for example， to use an index to compare passwords to hashes。

 for example MD5 hashes， so it compares， for example， the two and two character hashes。

And then it's good for you to use an index with a network。Furthermore。

 only tree is the most used in my SQL。So that's it， it's very simple for you to work with indexes。

I'll leave you some links with references about In if you want to know more about what an index is and how it works。

 what the differences are between one or the other。Other， it's here on the official website。

 How are you， guys， so that's it， Hus tall all。

![](img/03ebb973b4dff766c1f7153060d6d035_13.png)