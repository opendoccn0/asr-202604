# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p54-P54-使用密码--BV1bjAgzAEAg_p54-

Hello to all students。Guys， another lesson here， this time we are going to talk about how we can deal with the passwords we use here。



![](img/4256f8946c260b81ab22eda259ff9ff3_1.png)

So to recap in the last class， we created a file with it。

It has all the variables and here we leave our password here as a sample。And obviously。

 this sensitive data， password， credit card numbers， these things have to be。Very well kept。

 you can't leave it exposed like that for anyone to see。Even more so if it is in production。So。

 for us to be able to store any and all types of sensitive data in a more secure way。No credit card。

 anyway， something you need to save。You can use a Volult ensemble。

 which is a tool that is already installed。Come on， come on now， when we did the installation。

 it already came with it， it's with it， you can encrypt and store sensitive data as variables。

 which is in this case ours here。Password， password and files referenced in our playbook。



![](img/4256f8946c260b81ab22eda259ff9ff3_3.png)

Well， it's important that you review the documentation， it's a very large file。

 a very large documentation， so there are many things here where there are limitations。

It is important that you see what type of file encryption is and how you can edit， configure。

Among many other things， it's a lot， here is the documentation。I suggest you read it later。

There's a lot here， it's well explained， it's very succinct， here you can understand well。

 but let's get to the practical part。

![](img/4256f8946c260b81ab22eda259ff9ff3_5.png)

Well， to summarize what we will have to do here so that we can do our encryption。



![](img/4256f8946c260b81ab22eda259ff9ff3_7.png)

We have our file here。Passwords change 1，2，3 which is stored in a separate file。

 here in the VAarRS group， which is a file where our variables are。We have three ways。

 we can encrypt in three ways。Well， the first thing is to save the file about web servers。

 O web server。So you come here and encrypt the whole file。So that's one way。We have a second option。

 which is to encrypt only the password variable， so you're just going to record this part here or this line here。

And a third option is to store the password separately in a protected file。

So you're going to create another one， create another file。

And it contains all the passwords you have。So which one is the most viable。

 so we have to think about which one is the most viable， imagine one being a cloud server。

 Cloud server， they charge per CPUU per Ram and the more you use， depending on your plan， anyway。

 the more。Cloud servers generally any type of resource more or less changes in value， depending on。

Of the plan you have， obviously， but generally every type of resource consumed changes the values you pay for。

Monthly fee。So we need to think before we can create。If we choose， for example。

 why record the entire file， which is our web server if we， could there be an overload on our data？

Because because he will have to encrypt other things that we are not interested in。For example。

 username， but it's not important。😡，Or other type of data。So you will consume more CPU in RA。

 which you will have to encrypt and decrypt all the time。

So we will consume resources unnecessarily and thereby increase your expenses。So out of option。

 the second option I said is to encrypt only the password variable。

It would only work for a single line， which is the case here。

But obviously you won't just use a single line， I will use many lines。

 imagine a production model with hundreds， and why not， thousands of lines with different concepts。

So， not just yes， but any other type of data， like credit card， for example。

 so we have to think about that， so if you increase it too much。

 you'll have a lot of password variables to deal with。And if you generate your own spelling。

 you will have the same problem。You will have to encrypt and decry something that is not necessary。

So it's going to get a little difficult here， the third option， I think。

 is more ideal for you to store your password separately。In a protected file。

So then everything in that file will be protected and ideally it will be just a single photograph。

And a single decryption will be performed。Then yes， it will only be a one time thing。

Then we will have more security。And we will be able to save CPU and ramp consumption as much as possible。

So that's our goal。So choiceice made， so what are we going to do。

 let's create a password file here that we're going to create。😡，He will add。

They will have this content here that will basically have the same syntax as the web server。

It will be inside the Ansible directory okay， so it will be inside our directory that we are in。



![](img/4256f8946c260b81ab22eda259ff9ff3_9.png)

![](img/4256f8946c260b81ab22eda259ff9ff3_10.png)

And here we will create a new password file。This is the name of our new file。

It will have the same syntax， the same logic of the web service has here the name three dashes and R variables。

For example， Web user two spaces word password change 1， 2，3。Exactly。



![](img/4256f8946c260b81ab22eda259ff9ff3_12.png)

So this will be our our archive just for you to see。Here we will show the tree。

Here the password will be below the directory。So you can create the file here。



![](img/4256f8946c260b81ab22eda259ff9ff3_14.png)

So now we have a file with all the passwords， so it will keep our password a different file。

Then we will encrypt it， so there is very strong encryption。

We will choose here or use the default as also enough， but is there a way to change that？

Let's use the default for now， so here it has already been done， so what are we going to do。

 we'll have to remove it here you can't even leave our password here， a comment common user。

 for example， exchanges this line here for our common user。Here in the web servers。

So we will remove our password from here， which is not secure， and leave ours in our passwords file。



![](img/4256f8946c260b81ab22eda259ff9ff3_16.png)

So this logic is more or less the logic of Linux shadow。If it's from here a cat。Shadow。

 we have a file here with all our encrypted passwords。Look here。

 So this is the same logic that we are applying in Anible， it is already used by Linux。

 here the root user is your encrypted password stored here。Do you see everything mixed up。

 here it's exactly the same thing。Exactly。So this same concept is what we will apply to our file with our encryption。



![](img/4256f8946c260b81ab22eda259ff9ff3_18.png)

So let's save it here Web Server savedve Password has been removed and now we will do our encryption on the other files。

We don't need to touch anything。

![](img/4256f8946c260b81ab22eda259ff9ff3_20.png)

You can leave it exactly as it is。Let's go back here to our terminal and use our anible。

Go back remembering that the command has changed， is no longer playbook and go back to encrypt。

So we can encrypt。Or encryptrypt here。And our password， our password file。Passwords that we created。

Then you put a password here， this password here is so you can access it。So you can view or edit。

So create a password that you have to remember。One23456 No， it won't weak passwords， 1，2，3，456。

Exactly， so it's a password for you to remember， and the file is already properly encrypted。



![](img/4256f8946c260b81ab22eda259ff9ff3_22.png)

If we can access it again here， our Id is all messed up， okay？Seeing。😊，He uses two，2，5，6。



![](img/4256f8946c260b81ab22eda259ff9ff3_24.png)

I'll give a CAT here too。Cat so we can visualize。

![](img/4256f8946c260b81ab22eda259ff9ff3_26.png)

But the result， obviously。So it's an encrypted file， if someone were to pick it up and open it。

 they wouldn't be able to see it， so the person won't be able to clearly see it breaking。Anyway。

 there are ways to break it， but it's not that simple if it's something very extensive， well。

 it's not that fast。

![](img/4256f8946c260b81ab22eda259ff9ff3_28.png)

Depending on the machine， it depends on the person。



![](img/4256f8946c260b81ab22eda259ff9ff3_30.png)

So what are we going to do， let's go now， we've already created our file， right。

 which is already encrypted and we can do what we want to do editing it。



![](img/4256f8946c260b81ab22eda259ff9ff3_32.png)

Okay， so let's do it here， let's put ours。We will be able to visualize it。What are we going to do。

 let's visualize first。Let's go for a spin。Let's visualize， didn't you see it here？The file name。

 passwords will he ask for the password 1，2，3，456， to be able to view the file he signed？

So you are viewing to edit the word edit， it will also ask for the password as well。He always asks。

Then open your default Linux text editor on your system and open it here so you can。

Do the editing correctly。So that's it， folks， so it's a way for us to be able to do our own。

 our own file， and if you want to encrypt it again。Your protected file， you use the wordre。

Will he record？He will change。This part here is really cool。It will ask for the password， 123，456。

123，456，123，456。

![](img/4256f8946c260b81ab22eda259ff9ff3_34.png)

All done。If we can visualize it， try to see here that it will change。

Let me take the last three numbers here 804。Let me open it again， half30。

 So you changed gear successfully， no， that's more， almost everything practically。Okay。

 so we managed to change our password， our file。And encrypt again。Look how cool it turned out。



![](img/4256f8946c260b81ab22eda259ff9ff3_36.png)

And that's it， folks， in the next class we will continue talking about this and some other executions and topics。

 so that's it and see you later。

![](img/4256f8946c260b81ab22eda259ff9ff3_38.png)