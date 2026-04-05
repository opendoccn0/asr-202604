# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p63-P63-处理位值--BV1QMAgzBE2F_p63-

Hello students Well， in our class today， we are going to work with bits and we are going to deal with bit values in our MySQL。

So the type of bid data that we can see here is binary bits or a group of bid values。So basically。

 guys， for those of you who don't know what a bit is， bit is basically Boolean values。

 is it yes or no， true or false，01。That's what works and it doesn't and will never change。

So just 201 numbers there in our bid type column。You can work with this type of configuration as follows here。

 for example， the column name bit。

![](img/9e8f361f430b99aff73c9bc62fc795c8_1.png)

Or bit column name with M。In parentheses here， M where the M。It is the number of bits to be stored。

So this is the main logic that we use in our SQL。So for a given data type M。

 it can range from 0 to 64。Providing M is optional， but the default value is always m equal to 1 OK。

 let's create an example here so we can create it here。



![](img/9e8f361f430b99aff73c9bc62fc795c8_3.png)

Let's use a table here， our Create table， the working days。

So let's create a year and ink the week as well。The value of the week2。

 integer value and day as bitet is primary key， year and week。So after this declaration。

 the column of data type byte and then store bid values in。

A column and the bid values are a combination of zeros and ones。That's basically it。

 it's the old B notation that we use to specify bid values。It can also be used。So for example。

 below we will store 1155 in a bit column， for example， createate T bootot。

We see here is set and we will store our value here。V in quotation marks， single quotation marks， 10。

 11 in hour B。In single quotes。10111 yes， so basically what happens。

 the value stored in the bid column is less than the M bit， so basically my SQL will fill it in。

 automatically forms a leading0， in this case here， then we will use， for example。

 a table in our Boolean create to be able to。Visualize that bit for one。

Or you can use our command here。For you as a bit， OK so it's one in quotes or just bit。

 the same thing， it's the same logic， let's go here。

 we're going to create our table and we're going to insert here a table of0 and AB equal to0 and1 insert B for1。

And let's visualize how it will look so we can understand how the values in a table work。

We also need to understand what Bi literals are， which is another topic。



![](img/9e8f361f430b99aff73c9bc62fc795c8_5.png)

We've come here a little bit about bid tables， but we need to understand about bits。

 lital or bits or or bit literals or literal bid values。So as we saw。

 bits can be written in our notation B or our B value B。In single quotes B。

And also like0 is also another type of note，0 B。So basically this type of notes。

 it is always a capital letter。Like B， but it doesn't matter it can be capitalized too。

 it won't make a difference， so in this case here， he's always like this。

So we can use the lowercase B or the Barrisco BA leading lowercase 0 B could be like a。Capital 0 B。

 so it doesn't make any difference here in our case。Well， so the Bi literals。

 they have these kind of values here。

![](img/9e8f361f430b99aff73c9bc62fc795c8_7.png)

What we can use， which is B10 or 11 is 0 B10。And the illegal bit literals that we never use would be these ones。

B3 write，N， this does not exist because 0 and 1 are the only binary digits that exist；

 it is0010 that 00b is not a valid value， then it would be 0 b。So as default。

 a bit literal is always a binary string， okay， but we can still use this in our MySQL so you can see it。

So let's do a select here so we can visualize it by doing a lowercase select B。



![](img/9e8f361f430b99aff73c9bc62fc795c8_9.png)

1010。110， like our chaet。I can see how it's going to turn out， here it is x0x56 as a binary file。

We also have another representation as well。Here it is also a bit similar。

 only without the quotation marks here， without the quotes and00b in front of each one。

It will also be the same thing， so the result will be exactly the same， just without a single quotes。

 plus the result。It will be exactly the same， but let's go to a more practical part here so you can understand a little better。

 for example， a table of business days from our the weekend Day value Week。Anyway。

 let's use it in practice for example， our goal is to store weekly information of working days per year。

So we're going to come across a very interesting configuration That is。

 let's specify that Monday through Friday of our week is the fourth， for example。Of the year 2017。

 for example， are not working days， so what happens， what would this look like from here。

 let's insert our insert into working days here， which would be working days and old days 2017401。

11011， we make our insertion here。If this appears， which is very common in your MySQL。

 we have to change， fix our SQL modes。Okay， I'll leave you the link What is this SQL modes？

But you just need to run our select Global SQL modes and see if our configuration will appear here。

And redo our configuration insertion here， Let me get out of our table here。Here。

 let me see how we can make our insertion easily here。Now it worked if you get any kind of error。

 you can use our command here as the set Global will also work too。If there is an error for you。

 then our command。If you have any kind of error， but continuing here， we are with our insert。

Now we are going to look for， for example， the records of our configuration that we have。

Let's take our select year week Day。Our table here， so let's run our select year week。Look。

 it's the year 2017 week4 and the data is in binary format， so you can see that the days go by。

 it came out in binary format， it shows integer values OK。

 so how can we show bid values in our output， for example， we can understand。

 so let's use the select command。The select command， but in the end we use a bean。

Some binary days and days， so here is the power to visualize。

And in case you can see the leading zero。They are removed from our value and in order to perform an output representation beyond our function。

VIM our binary function we can also use our LPAD。We can also use it with binary as well。

 so our function， our command is this。Today， the days here。

 you can see that the same result will also come out。So guys， that's it。

 so in our class today we worked a little with binaries， how does My SQL itself handle binary files？



![](img/9e8f361f430b99aff73c9bc62fc795c8_11.png)

And leave our correction page here in case there is an error in the binary page。

Here are some other examples that you might want to practice reading。



![](img/9e8f361f430b99aff73c9bc62fc795c8_13.png)

There are other really cool examples here so we can work well， so that's it， doubts。

 questions only on our course forum hugs to everyone。



![](img/9e8f361f430b99aff73c9bc62fc795c8_15.png)