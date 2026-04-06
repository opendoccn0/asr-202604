# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p51-P51-更改MySQL引擎--BV1QMAgzBE2F_p51-

Hello to all students。How are you guys Well， our class today is another very interesting class。

 We will work with our MySQL storage engines。And for people who don't know what a storage mechanism is。

 training is the way or the way that。A MySQL stores the information of the data you put into MySQL。



![](img/db55f5186e468066e917e1338d350175_1.png)

We are not that simple， we have several types of engines， so to speak in English。

 I'll even leave you the reference link here for you to study later。

Because it's a slightly complex subject。Okay， we have several types of engines in R MySQL。

So we have several types of MySQL engines。

![](img/db55f5186e468066e917e1338d350175_3.png)

All right， so we have several types of mechanisms。And the main one is InODB。

It's okay that it supports transactions， multiple transactions。The input output， so to speak。

 and we have the plus1， which are the two most used we have several others here of engines。

But the two main ones， and this here， okay， and what about them EO N ODB？And the biggest one。

 the big difference， we can say it like this NODB is Saner than N ODB， it's the default。Okay。

 the default， my SQL A onwards。What about the storage mechanism？Or the default engine。Okay。

 so it's the default， okay， I'm more of a MySQL8。And it supports all types of transactions。

 input output indices， cluster Uados。Common queries with primary keys。There is the key。

 which are the foreign keys。We'll see later。It has confirmation， rollback， failure recovery。

 and so on。And the standard is the sest。Its big difference is that it is used more for reading。

So it is not used much for Read and writeite， it is more used for workloads only。

Reading and is obviously most used for web reading， for websites and data warehouse。

So that's the big deal about wanting to use one。But one or the other is NODB。

It is always when you create a table in my SQL by default。

 it is always created through IndoDB and you that。Later， after it is created。

 it will change the table to this。Obviously， depending on your needs， we have others here。

Other tables that are not used much， such as memory， which uses a lot of RA， are not vary。

Interesting， the CSV for the comma separated contents section isn't very interesting either。

But we have it here， the active record example。So we have several types of engines that mySQL uses。

So it's interesting for you to study and know which ones are the most interesting。

 but let's get to the practice here， let's find out how what do you want most。

 does your MySQL support it， then you can use show table status like。

The name of your table backslash capital G。So you can see what your table's engine is。Chances are。

 if you haven't changed anything so far， it's going to be in ODB your engine， In other words。

 it is the standard， okay， that's in version 10。

![](img/db55f5186e468066e917e1338d350175_5.png)

And it's not， so there are multiple versions within NODB itself， All right。

 so it's a kind of feature that's quite up to date as well。So it's kind of。

It is a type of storage resource that is also widely used。Then everything is fine， it is also GPIO。

 he is too。Version 2， So it is a type of NODB2。

![](img/db55f5186e468066e917e1338d350175_7.png)

It's free too， okay， it's also free software too。So let's change our table here。

Half stopped like that。So how can we do it， Let's have a chocolate table in the middle。Backslash G。

 he will get all their columns。The primary key， anyway， all that， let's use the Altar table command。

Half the name of your engine table is the same。

![](img/db55f5186e468066e917e1338d350175_9.png)

But what is the name， what storage mechanism do we want to use？



![](img/db55f5186e468066e917e1338d350175_11.png)

Well， but the same name exactly。So that change。Exactly， can you put on a show again。

 the show table status like and correct has been changed here successfully。Here is the table。Well。

 obviously， if you have a table with a few million contents， you want to。

Move this only later it will take a long time then he can Obviously it can take a long time depending on your machine。

 depending on its power， it might take a while， right guys。

 depending on and it can take a long time from CPU and input output Okay this will change line by line Okay so the more there are here。

 obviously the bigger they are。So， this directly affects performance when you change the structure of a table。

Okay， so be very careful when you're going to mess around， create tables， clones， create others。

 types of temporary tables in short， for you to change so that there are no errors， and folks。

 that's it， I will leave you the links to the references of these InODB storage engines that are healthier for you。

Study and read it， it is very important。

![](img/db55f5186e468066e917e1338d350175_13.png)

And if you want to change to some other type of mechanism， just use the same commands as。

We used it in our class。Using the word here correctly。If it's capital， capital， lowercase， lowercase。

 so it's case sensitive， so guys， be very careful with the change， otherwise it will give an error。

 obviously， hugs to all。