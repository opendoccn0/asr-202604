# 【Deeplearning.AI】人工智能初学者Python入门-｜-AI-Python-for-Beginners-｜-吴恩达-｜-Andrew-Ng-p17-P17_在Python中比较数据--BV1BpPMz5EKk_p17-

At the end of the last lesson， you saw me allude to a true value variable where we said。

 Tommy is vegetarian is true。In this video we'll take a look at these true false value variables。

 which we call in computerized Boolean variables and see how you can use these variables in Python to compare data with each other。

 ask questions like which number is bigger and then also to use these comparisons to answer questions about data let's take a look。

😊，In the last video you saw me use a dictionary like this one to store Tommy's food preferences。

 I want to use a Boolean variableball to store whether or not he is vegetarian so I'm just going to comment out this line and as run these three cells like so and if I now print。

Foods preferences come。We end up with this showing that is vegetarian is true and we don't need to slow。

The vegetarianism of Tommy under this dietary restrictions key anymore。

 true as was false are special values in Python。If I were to type print true。And print false。

 you might think that these would generate an error because I didn't put true and false in quotation mounts。

 but if you run this this goes Ash valid what's going on here。If you were to check the type of true。

The type of true is boo， which stands for Boolean。 anywhere you to look at the type of false。

 that too is boo or Boolean。 So you've seen integers and thoughtss and strings and this and dictionaries。

 And this here is a new data type called a Boolean variable or boo for short。

 just as integers allow only certain values like negative 1，0，1，2，3， but not 1。5。

 Boolean allows only certain values and those values are either true， or false。

 If you're curious why this is called a Boolean， let's ask our chatbot companion。



![](img/de43c4ba37f2a86b59e01a776da660e9_1.png)

Why is it true of false that I've call a Boolean？Turns out this is named after George Bo。

 a mathematician who had developed Boolean algebra。

 and it turns out Boolean algebra is important for computer logic and designing digital circuits and we'll see later that Boolean values are often using computer programming to hope for computer decide do we take this action or not Yes or no。

 youll see more on the use of Boolean values in decision making later in the course。



![](img/de43c4ba37f2a86b59e01a776da660e9_3.png)

So the recap， Booleions or datat can take on only two values， true or false。

 like the outcome from a coinintass， which can be only his or tails。

 and you can think of Booleions as giving answers to yes or no or to true or false questions So for example。

 if you ask is Tommy my friend， you might set this to true if indeed yes and you say yes。

 he's a good friend of mine。

![](img/de43c4ba37f2a86b59e01a776da660e9_5.png)

In Python will often make comparisons between different pieces of data and when you compare two values。

 the result from comparing two values is a Boolean。

 Here are some Python operators for making comparison So is one thing greater than another thing is something less than another thing and in code this is how you write greater than or equal。

 you write the greater than s than an equal sign。 this is less than or equal and something we'll see later as well is used to equal signs to check if two values are equal。

 So for example， if you want to check if Isabel's age is greater than or equal to Tommymy's age。

 you will write H issabel greater than equal to H Tommy and this expression here。

 we value thiss either true or false that is a Boolean value depending on whether or not H Isabel is greater than or equal to H Tommy Let's take a look at some examples in code。



![](img/de43c4ba37f2a86b59e01a776da660e9_7.png)

I'm going to assign is Tommy， my friend equals true and notice that is capital T。

And is Isabel older than me equals false？E my prince is tell me my friend。 I get true。



![](img/de43c4ba37f2a86b59e01a776da660e9_9.png)

And if I print， is Isabel older than me？I get back the value I has thought in dispooding variable。

This is about older than me， and if I were to ask what's the type of this。

 you figured out this is a bo。

![](img/de43c4ba37f2a86b59e01a776da660e9_11.png)

Now， let's say Isabel， Daniel and Tommy are playing a game and they decide that who as youngest gets the go for us in the game。

 Here are some things you could do in Python to compare these different numbers。

I can check if Isabel's age is greater than Daniel's age。And this expression returns a rule。

 so let me print。Isabel age greater than Daniel age and because Isabel is 20th and Daniel 30。

 this should print out false and yes indeed。That is false。

However I were to print Isel age less than Daniel's age， then it is indeed true that Isel age。

 which is 28， is less than Daniel's age， which is thoroughly。 So I run this hopefully print out true。

Here's another nifty thing you could do。 You can set a new variable。

 Is Isabel older than Daniel to be equal to the results of Isabel age greater than Daniel age。

 So what this does is it will carry out this comparison。

 See if Isabel's age is greater than Daniel's age， which is not。

 So this expression I've just highlighted， should give us the Boolean value false。

 And this line of code will therefore set， is Isabel older than than Daniel to be equal to false。 so。

Le。Run this and hopefully this prints how false， yes， it does。

I use greater than and less than up there。 You can also use the less than or equal to operator。

 So this isization less than equal to Daniel's age。Yes it is because 28 is less than equal to 30。

Is Tommy's age less than Daniel's age， no it's not because they're both。30， so this should be false。

But if I to answer this Tommy is age less than or equal to Daniel's age。

 then because Daniel and Tommy are both 30， this should return。True。

If you fill the pulse of video and we do these with greater than and greater than or equal to and see what results you get in addition to testing for less than or less than or equal to or greater than or greater than equal to。

 we can also test for equality So what do we want to check if two things are equal。

 It turns out in Python， the way to do that is to use the double equal sign。



![](img/de43c4ba37f2a86b59e01a776da660e9_13.png)

You've seen we use a single equal sign to assign a value to a variable。

 a double equal sign is a different operator than a single equal sign。

 and it tests if two things are equal， so for example， it can do print。Toonggi age equals Daniel age。

 and because Tommy and Daniel are both 30， this should return。True。

Whereas if I were to see if Isabel and Daniel the same age。

 this should print false and please be careful about single equal sign and double equal sign。

 one common bug and Python is to write the single equal sign like this when you meant to use a double equal sign and this will actually take the value of Daniel's age and overwrite Tommymy age with a value there and just could lead to some pretty unexpected effect。

 So please be sure to use a double equal sign if you're actually trying to test if two things are equal to each other。

😊，And by the way， you can use W equals as well to test for equality of strengths。So。

Is vegetarians equals a vegan， maybe this is not a good way to test that these two concepts are the same。

 but what Python is doing is looking at this string。

 vegetarian and checking if that string is equal to the string on the right in in this case it is not Where is you going to run this is vegan equal to vegan then this would be true and you can imagine that testing of two strings are equal or not equal to each other is an important part of how computers check if a password you just enter is equal to the correct password because that involves testing of two strings are equal to each other by the way。

 if you ever build a high security password checker。

 there are some other steps that are recommended to make it more secure。

 but testing whether two strings are equal really is one of the steps using password checkers today。

Now， let's say I'm hanging out with two people。 Tommy and Isabel， and I have saved two variables。

 This Tommy， my friend， is true。 I is well， my friend is also true。

 And we want to compute it us both Tommy and Isabel。 my friend。 How can you do that。

 It turns out Python has a logical operator called the and operator。 So can ask is Tommy， my friend。

 and。😊，Is。Isabel。Hi friend。And they arerenice。This turns out to be true。If for some reason。

 Isabel didn't want to be my friend anymore， and that were false。

 then this would become false because it's no longer true that both Tommy and Isabel are my friends。

 Wait， I don't like that。 Let we change his stack。All right， much better。



![](img/de43c4ba37f2a86b59e01a776da660e9_15.png)

So these are the most frequently used logical operatorss in Python and is true if both of the inputs are true and always true if at least one is true。

 and this is an example of the and statement that you saw in the code just now。



![](img/de43c4ba37f2a86b59e01a776da660e9_17.png)

Just to illustrate some other examples is Tommy， my friends oh Isabel， my friend。

 this is true and again。Aslow doesn't like me anymore then whether both all my friends is false。

 but whether at least one of them is still my friend that still remains true。

 I know I just went through a lot of brilliant logic here if any of this doesn't fully make sense and encourage you to post the video。

 try randomly close yourself with different true false values and see what you get and also feel free to ask the AI chatbot companions explain these results to you if part of it still doesn't make sense。

Just to wrap up this example， if Isabel， Daniel and Tommy are playing a game and these are the ages we had defined previously。

 then we can set Boolean values to be。 is Isabel younger than Tommy I Iabel younger than Daniel and then to see if Isabel is the youngest so she gets to go first we can say is Isabel younger than Tommy and is Isabel younger than Daniel because if this is true then she is the younger in the three and yes indeed she is so she gets to go for us in this game Now they've learned about Boolean values you be able to in the next video use Boolean values to help AI make decisions where it'll be able to compute whether something is true or false and then depending on that value decide what action to tape let's take a look at how to do that in the next video。



![](img/de43c4ba37f2a86b59e01a776da660e9_19.png)