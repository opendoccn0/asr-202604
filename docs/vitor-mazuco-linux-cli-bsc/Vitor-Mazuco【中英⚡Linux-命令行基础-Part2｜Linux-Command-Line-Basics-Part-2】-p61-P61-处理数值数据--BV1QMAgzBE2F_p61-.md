# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p61-P61-处理数值数据--BV1QMAgzBE2F_p61-

Hello students。Well， today's class is where we're going to work with numerical data。

 but it basically includes。The integer or exact data of the decimal data types are approximate data and bid data types。

So as you can see in our table here， it describes the storage and the range required for。

Each type of integer。So here's the unit small unit Medi Team， which is the normal one。

EB unit So here is a type of storage in bite。So 1，2，3，4，5，1，2，3，4。

8 bytes is the maximum and the minimum is the maximum， of value that is acceptable。

 so you can basically create a table and define a limit that you want to be worked on。

In this configuration， for example， let's work with a table configuration of an unsigned integer column。



![](img/a4f337962ef1c0294751807526423018_1.png)

And not configured。For example， you create a table here， create tableable employees， for example。

 salary integer 5 unsigned， so here it is unsigned， so the word in it or integer。



![](img/a4f337962ef1c0294751807526423018_3.png)

Here it can be used interchangeably。But consider as an example if you want to create a column of this type here with Create T employees。



![](img/a4f337962ef1c0294751807526423018_5.png)

2 and unit inth 255。So the maximum value our column can store is about 22 billion。



![](img/a4f337962ef1c0294751807526423018_7.png)

Our number here then would be 2 billion46 million。In the case of the signed integer。

 either 4 million or 4 billion in the case of unsigned。So if you don't sign。

 it goes over the maximum amount， if you sign， you will exceed the minimum amount here from our number。

 which can be used if you come to sign up， that's fine。So on the other hand。

 it's interesting that you display the number 12。5 with digits。



![](img/a4f337962ef1c0294751807526423018_9.png)

Here's the numbering。But on the other hand， it supports 10 digit numbers。



![](img/a4f337962ef1c0294751807526423018_11.png)

We see 10 digits here。It's a limit for us to be able to use a value。So in this case。

 it will be converted to int 11， as we did here in the previous case。



![](img/a4f337962ef1c0294751807526423018_13.png)

And we also have the zero fill2 in case， for example， a digit is kept to store a sign， for example。

 we can use a zero fill command。

![](img/a4f337962ef1c0294751807526423018_15.png)

I don't think it's even here in our table here， but it's basically used as a numeric value that should。



![](img/a4f337962ef1c0294751807526423018_17.png)

Be prefixed with zeros if the length of the numeric value is less than the length of R。ColumSo。

 for example， we can use an instruction here with the Cate command。

So let's use the createreate table command with documents and Ze fill。

Then we specify the value to be stored。In this case here it will be 11，1 with 31。

 and it will actually be stored as 0011。So this is the configuration logic here OK， so 0011。

 although we are approaching it as one here in our table using the zero fill。



![](img/a4f337962ef1c0294751807526423018_19.png)

![](img/a4f337962ef1c0294751807526423018_20.png)

So guys， in addition， we also have to work with points， types of fixed points。

 so the fixed point type basically represents numbers with a fixed number of digits after。

The decimal point or origin。

![](img/a4f337962ef1c0294751807526423018_22.png)

So we show you here our doc where it says that。Just for you here， so here is our fixed point。😡。

Here is the documentation， it's not very big， but and in short。

 MySQL has decimal and numeric as fixed point or exact value data types。

And these values are stored in a binary format， and they are very useful， especially。

By storing values in the form of monetary values in multiplication and division operations。

So the value of the physical point data type， for example， it is an integer that is dimensioned。

By a specific factor according to the type that is used， For example， if you have a value of 1。1。

 for example， a value of 1。11 for example， and you can。

 be represented at the fixed point as a tau with a scale factor of 1 to 100 of a 100。



![](img/a4f337962ef1c0294751807526423018_24.png)

So that's our scale factor。So in the same way， this number here， which is 1110，000。

It can be used with four digits， 1 and3， onenaw and 10。This would basically be our initial numbering。

This with a scale factor of 1000 that multiplies and will give exactly the missing numbering here。

From zeros， correct， so basically what would it look like with a demo code？

With decimal data in our post and our MySQL， then we will use our create table rates for our TpeKid rate。



![](img/a4f337962ef1c0294751807526423018_26.png)

Deimal 3，2。Okay， so three would be our precision。And the scale would be number two。

 so an example value could be for example， 4。65， where 4 would be our precision in the month。



![](img/a4f337962ef1c0294751807526423018_28.png)

5 would be our scale， okay， so you could use， for example， 4。75。There you have it。

4 would be our precision value。What about month five？Our scale value is not understood very well yet。

The four， which would be our precision precision， what would she be。

 it indicates the number of digits。Basically， it means the。

Precision indicates the number of significant digits stored for the values。It's the scale。

 it represents the number of digits after a decimal point。Okay。

 so that's basically it okay precision is scale， they define the range of values that can be stored in our column。



![](img/a4f337962ef1c0294751807526423018_30.png)

So， in our declaration， in our configuration， in our， in our texts， here it can be stored。

Values that vary between  99，9 that we configured here， so it can be 99 up to a value。



![](img/a4f337962ef1c0294751807526423018_32.png)

Higher up to 9。99。So this is our scale that we use。

And our syntax to use as decimal in our MySQL is as follows decimal M。Remembering that RM。

 it is a value equal to 10 by default。If it is not provided。

 but also equivalent in case of mySQL as decimal comma0。

So the maximum number of digits supported by decimal is 5， the value 665。

 including our precision and scale。But we can limit the number of digits in the values that can be entered。

For a column using precision in its scale。

![](img/a4f337962ef1c0294751807526423018_34.png)

Here is the link to our documentation。I said everything I said in our class。

 it is written here so you can understand。But this is how our setup works with the decimal or numeric value in our database。

In R MySQL， everything is fine， so that's it， let's continue our class。



![](img/a4f337962ef1c0294751807526423018_36.png)