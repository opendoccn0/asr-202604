# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p69-P69-创建强密码策略--BV1QMAgzBE2F_p69-

Hello everybody How are you guys Well， our class today is going to talk about creating a strong password policy。

So this is another very interesting lesson here about security in our MySQL database。

 which would be what？Let's create a strong password in our database。

We know that without the weak ones， as we warn throughout our course， it is not a good thing。

It is important to have strong passwords in our database to prevent access by intruders and curious people。

To your database。So what are we going to do， let's first enable our password policy plugin。

That's what a plugin is， My SQL has several plugins to be enabled and you can consult them in your directory where。

They are。You can run the command select at at pluginin Underline to see the pluginins directory。

Where are your database plugins？In my case， on my Linux on Uuntu here， Uuntu server there。

 it's there in LibB。So you can go out here and there in the pluginins directory。



![](img/3a9f0757cae87683816451c22941583d_1.png)

We have some readym ones here， but you can install others， of course。



![](img/3a9f0757cae87683816451c22941583d_3.png)

![](img/3a9f0757cae87683816451c22941583d_4.png)

We have several interesting plugins here， such as token， Pass validation。

 connection and connection control。

![](img/3a9f0757cae87683816451c22941583d_6.png)

![](img/3a9f0757cae87683816451c22941583d_7.png)

As engines do in ODB。Anyway， we have several interesting types of plugins here and we're going to use some of them。



![](img/3a9f0757cae87683816451c22941583d_9.png)

So here we go， No SQL。

![](img/3a9f0757cae87683816451c22941583d_11.png)

Let's go， in the end， we will create a plugin in here。



![](img/3a9f0757cae87683816451c22941583d_13.png)

Let's enable some password validation plugins here， for example。



![](img/3a9f0757cae87683816451c22941583d_15.png)

Let's save it here， let's do a MySQL restart。Go into R MySQL， obviously。

Let's now see our plugin in action show variables like password validation and the name of R。

Plugin So guys， how does this type of plugin validation work here， It is when you create a password。

Except host user rootot user ignores any kind of policy。He is a superus。

 but ordinary users I am talking about here。You can create a password policy；

 That is you will allow a strong password with， for example， if you want。

Here we will create a password policy that must have at least minus 10 characters。

 uppercase and lowercase characters。We can create at least minus1 password policy with two digits and have at least minus1 special。

 non alphanumeric character。Okay， so this is the basics of creating a password。



![](img/3a9f0757cae87683816451c22941583d_17.png)

So let's exit our database here。Let's go back to our plugin and let's enable other plugins here in ours。



![](img/3a9f0757cae87683816451c22941583d_19.png)

My SQL。

![](img/3a9f0757cae87683816451c22941583d_21.png)

Size plugin。So here the ten characters is at least 10 characters。

It is a mixture of uppercase and lowercase two numbers。Okay。

 it must have at least the number two and at least minus one special character。Okay guys。

 this is the minimum security that all your users， if it is。

Remote access must be available so you can obviously change these values here。Then you can put 10，11。

Finally， one more type of special character。

![](img/3a9f0757cae87683816451c22941583d_23.png)

In short， you can handle all of this without any worries。All right， let's save and let's exit。

Give it a SQL start and let's enter our common user。Because the root user will not respect。

 let's say this password policy let's enter the application user。

 so we can see that he is a common user。

![](img/3a9f0757cae87683816451c22941583d_25.png)

![](img/3a9f0757cae87683816451c22941583d_26.png)

And let's see there in the show variables valid passwords Look here， it's already changed。



![](img/3a9f0757cae87683816451c22941583d_28.png)

Maximum size 10 must have at least minus1 uppercase， lowercase。

 two numbers and the password is medium。Here it is not as strong as it should be。



![](img/3a9f0757cae87683816451c22941583d_30.png)

So let's set up our own password。Let's go， let's set the password for our application user。

So let's give a set password， a command here for us to change our own password。In this case。

 the MySQL password of our application user。The word weak password， he won't let you， why。

 because it does not satisfy the policies we have created。



![](img/3a9f0757cae87683816451c22941583d_32.png)

But if we create a stronger password like stronger passwords which contains uppercase， lowercase。

 letters and numbers， here is at least one special character， non alpha numericate， at percentage。

 dollar， etc。Then he will be， obviously everything is fine， it's okay， everything is fine here。

So guys， that's it。When you create a password， always create a list of strong passwords。

And you can also use the select validateidate password command so you can validate if the password。

Is strong or weak， from zero weak without strong， for example， select validateate Pass string ABC。

 a password with the wordsABC is0。It's very weak。Password string week password， for example 50。

More or less average， it's a stronger password， strong password with upper and lower case numbers。

 upper and lower case letters， and special characters。



![](img/3a9f0757cae87683816451c22941583d_34.png)

Then yes， it accepts 100% validation。

![](img/3a9f0757cae87683816451c22941583d_36.png)

So it validates it so you can use this type of password on your user， for example。



![](img/3a9f0757cae87683816451c22941583d_38.png)

So this is a simple way and another basic lesson on security in your MySQL， which is mandatory。

Should have everything fine in all your databases。And let's go to the next class here in our course。



![](img/3a9f0757cae87683816451c22941583d_40.png)