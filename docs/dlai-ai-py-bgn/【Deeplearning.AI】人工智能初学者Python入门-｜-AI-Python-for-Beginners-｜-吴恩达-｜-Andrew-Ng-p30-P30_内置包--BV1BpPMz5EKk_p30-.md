# 【Deeplearning.AI】人工智能初学者Python入门-｜-AI-Python-for-Beginners-｜-吴恩达-｜-Andrew-Ng-p30-P30_内置包--BV1BpPMz5EKk_p30-

Python itself has a lot of different tools， a lot of different functions。 For example。

 you've already seen some of the functions for reading CSV files Python also has a lot of math tools。

 for example， don't know if you've ever seen or use an oldcho calculator like this one for a long time I was using a calculator on my phone。

 but now these days if I need to do some math I pretty much always just do in Python。And beyond that。

 Python also has functions to do statistics or to draw simple graphics and much more。

 These builtin packages are maintained by the team that supports the Python programming language。

 and you won't need all of these packages at once in most programs you might write。

 So you can choose which tools to import based on what you need for a given piece of code in this lesson we'll see how to import code that can help you with math and statistics and will also introduce randomness that is desirable randomness into your code。

 The concepts and code examples in this lesson will create a foundation for the next one to come and which will then look at thirdpart packages that you can download and install from the Internet。

 Let's take a look。Python comes with many packages that built in and preinstalled for you to use。

 You can think of each package in Python as akin to book and so Python comes with a lot of different books on different subjects just as if you're doing research in the library。

 you may not need to use every single book for every single piece of research you' are doing when you're writing a specific piece of code you may need to use only a subset of the packages available let's start by looking at an example of using Python to do math。

Here I'm going to import from the math package the functions cosine sign as well turns out this is just a number。

 the floating point number pi in Python's terminology。

 sometimes you hear the words module package and library and these terms aren't used completely consistently and technically you see online people call this the math module but for the purpose of this course I'm going to use mainly the term package if you want to know the exact definition of what's a module versus a package versus a library do ask the AI chatbot and give you a clear definition So when I run this line of code I'm importing cosine signine and pi from the math package technically the math module。

 but let's not worry about that。And if I print pi turns out this is just a 14 point number。

 there's a pretty accurate value for pi， the ratio between a circle circumference and diameter。

 and if I now set values to be equal to zero pi over2， which is 9 degrees pi， which is 180 degrees。

 270 degrees and 3 or60 degrees， then you can now do something like this where you can use the cosine function that we just imported to compute the value of the cosine of different angles。

And just for fun， feel free to rundico and it changed this to print out the sign of these different angles using the sign function that we had imported up here。

 Now， one more example， it turns out Python also has a function for rounding numbers down。

 So if we want to take the number5。7 and round it down， this should be 5。

 you can use the floor function， which is also part of the math package or the map module。

 But runs this one work because with now you imported the floor function。😊。

But if I were to say from math import floor。And run that and then run this now。

 then toor this rounds it down to five。In addition to math。

 Python also has a built in package for statistics。

 So I'm going to from the statistics package import mean and standard deviation。

 And if I have a set of friends whose heights are given in this list， these are height centimeters。

 they can compute。The mean of my friend's heights or compute the。

Stand the deviation of my friend' height。 The Python statistics package has a few other functions to compute the median to compute quants of data and a few other things that you might find useful。

 if you're doing simple statistics on data。 Lastly， here's one fun thing。

 There's also a Python package for introducing randomness into your code。

 So I'm going to from random import the sample function。That sounds like chatbot。

 how to use the function sample from the random module in Python。



![](img/7aaabb4b822b0151b08e462ee65c3555_1.png)

Okay from random important sample， given the list， you can say what's the sample size。

 random samples equals and so on。 You can pause a video and read through these instructions in detail of you want。

 So'll say AI chat about yourself。 but let me show you how you can use the sample function for a fun application of creating new recipes。

 You might remember one of the early examples you've seen was if you have spices。

 vegetables and proteins we could feed some list of ingredients to a large language model and have it created recipe。

 but what if you don't want to pick the spices and vegetables and proteins。

 I'm going to say from the spices， let's pick a set of random spices。

 I'm going tell you sample from the list of spices that we define on top let's pick two spices and then similarly let's pick a set of random vegetables I'm gonna look at the list of vegetables that we define on top and let's pick two vegetables and lastly from the list of proteins we define here。

 let's sample one。

![](img/7aaabb4b822b0151b08e462ee65c3555_3.png)

Andandom protein and if I run this， I actually have no idea what I'm going to get。

So that where to print。Random spices。Okay， we got Perpika in oro。They's now print random vegetables。

 broccoliling carrot， That sounds pretty good and protein beef。

 And so for these randomly chosen ingredients， let's use a large language model to suggest a recipe that uses the spices。

 vegetables and。😊，Proteins。 so this is a prompt。 and now。

Let's call the large language model get Elm response to prompt print recipe It turns out if I've actually run this it won't work because in this notebook we've not yet imported get El response so to actually make this work we need to run from He functions。

 import getelm response and then run this then it'll take the random ingredients we just generated and create。

 you know was pretty plausible， pretty interesting recipe。When you run this yourself。

 you probably get a different answer than I will because。

Importing the sample function from the random package allows you to write code that generates a different random result every time you run it。

So here we are a paprika oro beef stir fry with broccoli carros。 In fact。

 if I were to rerun this cell again， I now have a different spices， vegetables and proteins。

 and if I were to，Gener a new prompt and rerun the response。

They end up with a spice10 pair thats is wrappeds totally different recipe because we got different random ingredients this time。

 So the sample function from the random package is a nice way to inject randomness into your code so that it can generate a new results every time。

 So that's how you can use built in modules or builtin packages in Python。

 And I hope you have fun playing with these recipes and with these co samples in the next lesson will go beyond Pythons built in packages to thirdpart packages so you can download and install off the internet。

 This will significantly open up the space of what you can get Python to do for you。

 I'll see you in the next video。😊。

![](img/7aaabb4b822b0151b08e462ee65c3555_5.png)