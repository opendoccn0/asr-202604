# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p52-P52-在Playbook中使用变量--BV1bjAgzAEAg_p52-

Hello to all students。Another class， this time we will talk about the variables in our playbook files。

So variable， since you already have some programming knowledge， it's much easier。

 you can provide a much more flexible and versatile model of our files to work on。Our files。

 because we can reuse the code from our files and in a vary。More practical。

 without having to change all the parameters that come next。

Just a single change already changes several lines at once。So， for example， if we， in this case。

 want to create many users our file。

![](img/facd4f6b76c744066f3930ffd15f05a4_1.png)

Would grow a lot， so imagine if we had to create each task。

Here username web user then web user1 for example web user2， then it would be very unfeasible。

 so Rs is variable as it is applied in many programming languages。Here it's exactly the same thing。

 you change， for example， the web user parameter。It's a variable。

 it creates a variable and only after giving that variable a name will everything be executed。

Autoomatically， saving code saves time。So it's just benefits practically。

The bad part1 consider as if you get the variable wrong and execute it wrong。

 it will change everything too。So I think you have to be a little careful when creating or removing something。

 but。Otherwise， it's pretty quiet。Let's reuse the code， create a user here so we can work。

Let's reuse it， create the user， and within it we will change our variables。



![](img/facd4f6b76c744066f3930ffd15f05a4_3.png)

Remembering that I will change our files， create the user and do the removal。

 but available to you all previous versions of each。



![](img/facd4f6b76c744066f3930ffd15f05a4_5.png)

![](img/facd4f6b76c744066f3930ffd15f05a4_6.png)

Fileles say you can learn and not get lost in each one。Well。

 let's see here or you can also create another file， but to save us time， I'm going to reuse it。

 the same file and change only it， well we can create a variable， it's very simple。

 here it's not good to leave it between brackets， double brackets， so for example。

 let's change what here is our web username。What are we going to do， the change。

 because later we can give a name to this variable and it is executed？Way。

 without the need for us to change all the lines that will come later。So， for example。

 here in double brackets， the word web user puts here a variable with a。Name username， for example。

So this one will be the name of our variable that we will execute。

Then we change it here and change it here too， because it is a variable that will be executed。

You have to leave it in double quotes，Okay， so always leave it in double quotes。Username。

Dole quoteIt's double double bracket， Here is our execution。

So when we go to give a name to our username variable。It will automatically change here and here。

And among other parts that we will carry out our execution。So we have a hierarchy。

We have our global variables and variable hierarchy。

We can create a global variable which is done by creating another directory and file here。

In our ensemble and within it we create all our variables。We created a directory with only variables。

 we have group variables， which is a variable， a bit local， a directory。

We will show it in the next classes first On top of this we have the host variables。

 which is a variable within our own host in our local directory。

And we have variables inside our files， which is in this case here。

So we have several types of hierarchy， of variables that we will show you soon。

But let's go to the next class then。Our variable is a local variable， that is。

 it only serves our file， only for this file create user only it is applicable。

So we're going to make our change and then we're going to do our execution here。

But before that we need to define the variable， as I said， it is a local definition that is。

 only for this file there is only one variable。For this file。

 other files may even have the same name， but with another name with another variable width。

Another variable name， why is it a local thing？Well， where do we put it here。

 we're going to put the wordvas， vrs under the word becameca。It's not very intuitive， right？

Variable varrs。Let's create here he is a hierarchy， Father so。Hierarchy， Sun， two spaces。

So what are you going to do， put the name of our variable username？😡，Exactly the same thing。

 copypy here and paste here。It has to be exactly the same name as it is here。

 it's the same name that's here， so let's give names to this variable of ours。Username， right。

Two dots here will put web user。Use it correctly so you can replicate this variable in several parts of our code。

Our code grows， gets big， use variables and just change this one line here。So it's the same logic。

 the same concept of variables that we use in programming languages， in bash in Shell script， anyway。

 it's the same logic， it's the same thing。So our web user will be replaced here and here automatically。

That alone is enough。Be careful with the spaces here so you don't have any problems and save。

Let's save it here Create userr has already been changed。

 and let's do our execution the result will be exactly the same thing we did in the last class。

 it's the same thing。

![](img/facd4f6b76c744066f3930ffd15f05a4_8.png)

Let's go back here to Tracing your Playbook， the name of our file。

Create User the name of our complete file and pressentter。As I said。

 it will be exactly the same result， nothing will change。

 nothing will alter because we only used one variable here， the web user。

You see here Web user was replaced by the variable because initially we are using the variable。



![](img/facd4f6b76c744066f3930ffd15f05a4_10.png)

Username， but it was changed to the word web user。What if I want to change Web user One save here？



![](img/facd4f6b76c744066f3930ffd15f05a4_12.png)

Change and save， and let's run it again。Let's clean up here， just run the same file。

Look here at Web user1， so it has already switched automatically。So guys， it's the same thing。



![](img/facd4f6b76c744066f3930ffd15f05a4_14.png)

So with this you can create multiple users at the same time， saving time。

So we will have other ways to create variables， but that's basically it。In the removal part。

 we will also use the same concept。We will change。 Let's go back here to our remove user file and what are we going to do？

Change the word web user here and use our variable here。So let's do the same thing here。

Leave in double quotes。Web user lets always leave it in double quotes and we also make the change in our variable。

So let's see here how the word vrs colon is the name of your web user。Let me leave to here。

 there are two spaces okay and save。You don't need to change anything else。

 just create the word username here， which will be our variable， and give it a name。

Remembering to leave the same name。

![](img/facd4f6b76c744066f3930ffd15f05a4_16.png)

And save it here and let's do our execution。😊，So let's come here and do our creation and our removal。

Playbook Removeve user and see our result here being done。

So here we have our tests first to do the web communication tests and our web2 and it will。

Delete the Web user account。Look here， it worked here and it worked here。



![](img/facd4f6b76c744066f3930ffd15f05a4_18.png)

We change this to our web user1。

![](img/facd4f6b76c744066f3930ffd15f05a4_20.png)

Let's save the same thing here， the same logic and run the same file。

It will do the same thing and the exchange has already been done automatically， correctly。

Will it change， here's one go removal is here too。Exactly。So guys that's it， I hope you enjoyed it。

 if you have any questions， ask them on our course forum and we'll have more classes and see you later。



![](img/facd4f6b76c744066f3930ffd15f05a4_22.png)