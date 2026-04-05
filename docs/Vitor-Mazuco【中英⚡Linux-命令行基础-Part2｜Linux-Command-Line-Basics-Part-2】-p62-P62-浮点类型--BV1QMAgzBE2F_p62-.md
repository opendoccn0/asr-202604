# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p62-P62-浮点类型--BV1QMAgzBE2F_p62-

Hello students Well， in our class we are going to work with floating point types。

 basically floating point types。As described here in our official documentation。

It represents real numbers in our computing； real numbers are useful for us to measure continuous values。

 such as weight， height or even。At speede， and MySQL has two floating point data types so we can store these types of values。

Approximate0 float0 U double。So what is the difference then， to floating point number。

 accuracy is a very important factor， as this obviously defines how important or how？

Need is that our data and no more than that it supports several types of floating point numbers。

With single precision or double precision。Hence， the name flowed or double。Basically。

 it consumes four bytes to store a single precision floating point number， of type floatat。

 it is of type double。It stores about 8 bytes so we can store with double precision。In MySQL2。

 we also have another command calledReel， which is the synonym of double precision。

 which is mentioned。In other types of settings that shouldn't be here。

Here the double precision in the real one。He basically。

 we also have another command which is real floatat， also， if you have it enabled。

 it should be using it too， at least in previous versions。Use this type of syntax。

But basically double is float。

![](img/57bc8396d55bede6b9477522ee35d35c_1.png)

They are similar to decimal， as you can see， it's a bit similar to tenth， but it's not tenthth。

 it's numeric。It can store exact values up to a certain maximum。

Because floating point is not our float with float， for example。

It stores approximate rather than exact values。So that's the big difference between one and the other。

 we saw in the past classes about decimal and numeric to better understand how it works in practice。

Here is the theory part， let's see here in our MySQL database， Let's create a table。

Exemplo create table type numeric idD。Let's set up in it a small values。Float float decimal valor 3。

2。And let's do our insertion by doing our insert into typeynumeric。With our values 1。1 comma 11。

1 comma 1。1 here too。Hum， hum。And the three also with the same type of content。

Ahene USAO NoOSSO select select from type numbers。Our table here， look how he turned out。

And let's run our sum here。A select sum。So what's the difference here you can see that we first create a table here with the columns。

Of type F and decimal， so we can visualize float and thus be able to compare one with the other。

And then we insert the same values into two columns named Old Float and Old Decimal or。

That is floating values and decimal values。As you can see here， old Float and Old Decimal。

 and basically we run a select query。For us to search for the sum of the stored values。

 in other words， it is not the same， as you can see。

 the sum of our float is always an approximate value， it is never an exact value。

Although it's kind of obvious here， if you add it up。

 you will get an exact value here in a very easy way and on the other side， in the part。Deimal， old。

 not an exact value； do you have the decimal places that were inserted here later？Okay。

 so this is the big difference in the precision we use。So it's basically our standard SequL。

It has a provision to be able to specify the precision of our float column and it is in bits。

It is specified for float and parentheses that we use here in our configuration。O， so the precision。

 for example， from 0 to 23 results in the 4 byte float column of 24A20A53， sorry。

 it is of the double type format， which already has a pair of8 bytes。Okay， then so therefore。

 basically if we are going to use a float column， for example， these floating points。



![](img/57bc8396d55bede6b9477522ee35d35c_3.png)

They store approximate actual values rather than exact ones， so， for example。

 different types of CPUUs， three types of operating systems can evaluate floating point numbers differently。



![](img/57bc8396d55bede6b9477522ee35d35c_5.png)

This basically means that the value we are going to store in our column is a floating point value。

It may not be the same as the actual value is represented in integer form。So， for example。

 in the previous case， if you were to use a previous point。

 it becomes essential when we use floating point numbers in comparison。

 let's go through this other example here that we're talking about。Let's create another table。

 createreate table， here is a column a， a double with two。Also with double with similar values OK。

 values here of 5。32。33 minus 300。10 to 10，15 and so on。And this one here。

 we're going to have00 here。And here also 0+ 2。3。And let's do the sum， Let's do a select。

Let's do a select here so we can do the calculation select ID sum， column 1， 1 and column 2。

Since V2 is from our total bank， our table is here。And let's use our Heaven V1 V2。

Look how it turned out here， so you can see what it looks like。

 the first two lines of output may not be， but in this case they are floating point。That is。

 if we want， we can ensure that similar looking values are considered。

We have to compare the difference with the predefined number accurately， so in this example。

 you can see that in this case， if we modify the heaven clauses here for us。Can check our condition。

 our abs V1 and V2， it will return a basically expected output。

So here are our calculations and our differences from one to the other。

If you are going to use the sum of a column from one to another， that's fine。So guys。

 this is a really cool way for us to compare our float and double。

So you can see how different and more accurate it really is， and the other one is a more exact value。

 so that's the big difference if you are going to use these types of commands in our database。



![](img/57bc8396d55bede6b9477522ee35d35c_7.png)