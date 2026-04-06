# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p128-P128-使用变量--BV1bjAgzAEAg_p128-

Hello， all students。In this class today we will start with variables， let's work with variables。

If you have ever worked with any type of programming language， the logic here is the same variable。

 you can set a default value by calling it value。Default value is our code。For example。

 here at the beginning after our provider and then you can reuse this code throughout your file。

As you code and save time， you don't need to keep changing values all the time。

So the variables here work exactly the same， in the same logic。Practically a programming logic。

 and it's not hard to understand； I created a little file here so we can know how we can work with variables here。

In our terraform files， so it's very simple， use the command， the word variable， its name， obviously。

 and it。Settings， which can be several configurations， can be as varied as possible。

Let's start with our config， they usually use these parameters here。

 description a short description if you want to use a description of that important variable to be able to。

Leave identified， so this is very important， so here we have its type。

 the type of variable that it will use， whether it is a number， whether it is a list， whether。

It's a string， so all of this differs， you need to say what it is。

What type of variable are you using， then you put the word default， is the default key。

 the word default， which is a default value that is。

 a value that will be placed in all the variables that you placed throughout your file from your。

Settings are your code。This will show you， for example， 42 can be the number 10 or any number。

 as long as it respects the type of number。But we don't just have that。

 we also have lists with lists。We also have a certain type whose name is the list sanding type。

Just one example like that cannot give you what you want。

You put your description in the description part in the list type。

Then you put the word list here correctly and work more less like this；

 here's your list if you want to work。If you are working with a list of numbers。

 it is also possible to use the list type in parentheses as number。Okay， this doesn't change this。

 it has to be respected。This type of code， we can say like this。Okay。

 here you have to leave it exactly as it is here。And we also have maps。Map value right， let's say。

 so the code is map stringing， which is basically a map test。

So here you have key1 and its value key2， itss value value 3， value 2， corresponding to that key。

 which is a mapped value。So there are several types of variables that we can be using。Okay， let's go。

 and we also have the Boolean， which is the default， which is the word， which is enable， right？

Which is our Boolean01 truee true， we also have others as well， as age。

We also have other types of fields as well。There are several。

 we're going to work here on the basics in our file， let's go back here to our PDF file。

 where we can use our variable。Here we will change it to port 80。

 but you can work with other types of configurations Okay， let's replace port 80 here。

Let's put here 8080。Creating a variable with the same value as 80。

We will also work here in our file in our bash。Let's put it here inside our file， our user data。

Which is where we use it to be able to initialize our site， our instance。

How we can work with variables here is also interesting to learn in this class here。

So it's quite simple， let's put it here， let's go here to our PDF file here， just below our provider。

 let's work。😡，Let's put our variable here Okay， so let's go then。Variable。Oops。

 the variable name server port or port server is missing here， anyway。

That will be our nameBetween brackets or braces， between braces。Ua description description。

A brief description， a description。A brief description in quotes。The Web server port。

And you are using the type equal to number。Working with numbers is the standard， that is。

 what name will you use？80 close keys here。It's ready， here look。So that's it， look。

 so following the logic of this one。Variable number。Here is a brief description。Description a key。

A brief description I put。I'm terrible at this。That's right De T， webport type number， that is。

 it is a number。It's port 80， which is the same port you'll use here。

We're only going to work with variables in this class， learning how the variable is called here。

We create a variable with your name and your settings。How can we place it throughout our file？

It's very simple， you use the word var dot， it is the name of the variable， so let's do a test。

 so let's copy the report here， which is the name of our variable， copy everything。

Copy it has to be exactly the same。Let's see here in our resources which are our ports that we worked on here on port 80。

On our web door So what would it be like here， Very simple Come here to Class 80。

 put var and here the name of your variable。Okay， it will be Var Report。

Very simple here you will also see the report。Our report is the name we created exactly the same。

Okay that can't be changed， because then he will be able to identify or find it。

 you can have several types of variables in your file。

 it's good to know that we are expanding our archive Our file is already growing more robust。

Each time the classes go by， we are adding more content and more and more and more codes OK。

 you can also use these variables in another way， leaving it in a separate file。But we'll see later。

 since it is only one variable， it is not such a problem if there are many variables， like I said。

It's cool to create a file for it， a setting for it。So here it is， beauty。

 you can put it anywhere here in the part where you have the key value。

And when it's part of a script， in this case user data， how do we use it a little differently？

We have to use the value， the dollar sign， dollar sign between curly brackets。

 so it's a little bit different， so what would it be like？

Shall we put the echoHello world value here？Let's put a post here。Then you fill in the dollar value。

What is the value of money， dollar sign， monetary value？Between keys。

 then you put the word var and the name of our variable in the closing braces。All right。

It's very simple。So this way here you can call our variable here in our user data。

We are working to create our instances。Upgrading our instances。

So this is the way we create the calling。In fact， don't use our variable inside a string。So， here。

 the All right report is this one that is the same as everything。So here we have1， two，3。

 we have three variables， we have three locations， our variable。

So here's our port 80 If you change port 80 here to some other port， it will change automatically。😡。

Obviously， here in these fields that are placed。Let's go then， let's save it here。

 save the file in your I。😡，Save him， well saved。And let's roll now。

 so the apply command is the same thing； There are a lot of secrets， let's see our command here。



![](img/ac95df574b4f24141b0e3fb7ffbba3b1_1.png)

Apply。All set， now we just have to wait for our instance to go up。It will check our terraform here。

How I deleted everything， then I'll create everything again， an instance from scratch。Here it is。

 look our settings。You'll see that we're increasing our archive。We already have variables here。Here。

 where does it show our variables here？We have it here， it's already being replaced。

 do you see Porta80 here？Although we didn't put that。But it automatically detects this。Give a yes。

And that's it， now wait， create the instance there on our site。Then get the IP address it gets。

It's a random IP address， so everyone will have it。

 each instance will have its IP address and then do a cur test here so we can see。



![](img/ac95df574b4f24141b0e3fb7ffbba3b1_3.png)

Let's see here， the pending item is already being created。



![](img/ac95df574b4f24141b0e3fb7ffbba3b1_5.png)

Are you still creating our instance？

![](img/ac95df574b4f24141b0e3fb7ffbba3b1_7.png)

Ready， it's already being done， it's already running， it's already going up。



![](img/ac95df574b4f24141b0e3fb7ffbba3b1_9.png)

Our operating system。Now we just have to wait a little bit to test our desire。

So look how our file looks like this。Just to remind you， do you already use the Git command okay。

 I won't show it again because it's the same command。

 we used it in the last class so that this type of command wouldn't be too repetitive， okay。

 but you've already studied we've already seen Gi add and Git commitm there。Git push pull， okay。

 these configuration things。Then do exactly the Git part so you can show the file changes you made。



![](img/ac95df574b4f24141b0e3fb7ffbba3b1_11.png)

This is important， so have you come up here yet， it's already over here， complete here too。

Let me see an IP address here。

![](img/ac95df574b4f24141b0e3fb7ffbba3b1_13.png)

I copied the IP address here。Let's now do the to killll killll Test。Let's paste it here。Okay。

 everything okay， check out the hellello World Run on port 80。

Our instance has already been uploaded to port 80， so we are already working with our variable。

 so guys that's it。

![](img/ac95df574b4f24141b0e3fb7ffbba3b1_15.png)

I hope you enjoyed our class here， very simple， but widely used。

 which are the variables not only of programming languages。But here in our terraform。

 it is also widely used。All right， so that's it。Any questions or doubts there。

 remember that your code is available for you to download and follow our classes， so that's it。

 see you later。

![](img/ac95df574b4f24141b0e3fb7ffbba3b1_17.png)