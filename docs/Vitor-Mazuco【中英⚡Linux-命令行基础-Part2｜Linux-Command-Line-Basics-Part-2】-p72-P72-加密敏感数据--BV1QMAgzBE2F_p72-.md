# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p72-P72-加密敏感数据--BV1QMAgzBE2F_p72-

Hello all students。 How are you Well guys， we're going to talk about security in our MySQL part。

 but specifically with encryption。And data understanding Okay guys are mySQL。

 we know that storing sensitive data is called plain text， it's not safe， it's in our database。

 even more so if it is compromised or users simply have unauthorized access。So guys。

 to minimize these losses and damages， we have a complete section here just for encryptions。

Normal in R MySQL we have both for binary encryption function。

We callEES or DNS as much as the Hastings functions MD5 and H1， H2 and passwords， among other things。

Okay guys， so My SQL and version 8 from version 8 onwards has increased this range of encryption content。

And today we have two differences。We have a hashtag。What would be hash， Guy， MD5 is a2 reactant？

It is a one way process， that is， once the data is encrypted and you get a piece of information。

Enrys it， it cannot be recovered， so you are practically lost。

In case you don't know what that origin would be。As for binary， binary encryption by AES。

 for example， you encrypt， but you also。Kendndarypt。In other words。

 you can recover once it has been encrypted。You can use this a lot for passwords， credit cards。

 and other types of sensitive information。All right guys。

 so we have these types of logic here in our MySQL。Okay。

 so if you go here to the official MySQL8 documentation website， we have a lot of information。

Interesting okay， it's not very complete okay I'll go， it is only more complete in the table section。

 we have several types of hash encryption functions here。Binary encryption Finally。

 but let's not talk about the most important ones that DBAAs use there。



![](img/b6ba335daefa2c301f291a1377c067b4_1.png)

![](img/b6ba335daefa2c301f291a1377c067b4_2.png)

So let's first work with the MD5 hash， which is the most common。



![](img/b6ba335daefa2c301f291a1377c067b4_4.png)

It's okay for us to be able to work with Hah here， knowing that you can't recover at once。

That you already encrypt unless it is already hacked。We have several sites on Google。

 you search for hacker， MD5， etc。So we have several sites out there that have already hacked various types of MD5 strings。

Okay， so let's first create a table here so we can play around。Let's create a table of type users；

 It's OK， it's normal， standard here。The primary key is the ID we have。

 We will work with email with ID， email and password。The password will be ours。

Today's main column is that we are going to encrypt it。So here we have a common table of users ID。

 email and password， the primary key is the ID and the nickname key。

The only key that cannot be repeated is the email， we have no way of having it。

There are no two emails in the world。Email can also be used as an ID， so let's create it here。Oops。

 let's use the database， tests and now guys， let's do the insertion。



![](img/b6ba335daefa2c301f291a1377c067b4_6.png)

And MD5 hash MD5 very easy， Just use Inst In。

![](img/b6ba335daefa2c301f291a1377c067b4_8.png)

The values are the user at Com。br and the word hash and parentheses and single quotes。Password 1，23。

Very simple， you can select it to see the hash and see how it looks here。It's very easy， right guys。

 are you there yet？

![](img/b6ba335daefa2c301f291a1377c067b4_10.png)

Most likely this type of word without one，2，3 is already hacked。

So if you go to the official MD5 hacking website， for example， hash， there are several websites。

 okay？No， Google。We have several， several sites that already。



![](img/b6ba335daefa2c301f291a1377c067b4_12.png)

If you take this type of hash and put it here on the site， you will be able to decrypt it easily。



![](img/b6ba335daefa2c301f291a1377c067b4_14.png)

Crack crack MD5。We have several sites out there where you can copy and paste the hash and it gives you the capturecha here and most likely。

The hash must have already been compromised， we have several sites that you can use as hash here。

So MD5 is one of the worst。But here it is， it's already hacked， not this one， but many others。

 billions and billions are already hacked， so use strong passwords， right people。

 even with our encryption， use strong passwords to avoid being fooled。



![](img/b6ba335daefa2c301f291a1377c067b4_16.png)

So here it is， our MD5 hash is the weakest in my opinion。



![](img/b6ba335daefa2c301f291a1377c067b4_18.png)

We also have here if we were to enter the official website here from R in R， from R MySQL we have。

Other functions that I consider more secure， which is the shish。

 an attack that uses 160 bits and the shish2。

![](img/b6ba335daefa2c301f291a1377c067b4_20.png)

Which is the safest there is， which goes from 224， which is 224 bits up to 512 bits。

 which is the most safe in my opinion， so we have these two networks that MySQL supports。

So for example， hash is one and Shaw is one which is stronger。

 so insert into users is kind of worthless。The email here， user2， write。

 same type of password password 1， 2，3。If you select it to see how it looks much better。

Haash can see that the number of bits has increased there。But to become even stronger。

And I use 512 people， no minimum， in my opinion， you can never have too much security。

 then use the Sha2 hash， which is the most secure。Okay， guys， it's safer than MD5 and Shaw。

 separate the size you want between commas here。

![](img/b6ba335daefa2c301f291a1377c067b4_22.png)

It's SA2 OK， go with the value or 5120。It will never use zero， the default is 256；

 If you don't want to use any specific value， 512 is what I always recommend it's the minimum。



![](img/b6ba335daefa2c301f291a1377c067b4_24.png)

Then you come here， do the select， look at the size of the hash。Much more difficult。

And a basic password。Very simple，123， so imagine adding this。

 this 512 to one well created and well configured password。

So your database security increases considerably。

![](img/b6ba335daefa2c301f291a1377c067b4_26.png)

So guys， let's talk about other functions too。We have the hash function in script as well。

 which is another one as well。And another one that was also used can still be used。It's in my SQL。

 but it's been removed in version 8 and they obviously recommend using H2 hashes。

But if you are using other types of functions， you can use it here。



![](img/b6ba335daefa2c301f291a1377c067b4_28.png)

You can use it oh insertt In the encrypt function still works on your database if you want to use it。

Here it is， look， it's not very safe。But it is a function and a hashing still used if you want to use it for less important things。

For less secure information than you can use。We know that using a 512 takes more processing time because imagine processing millions of hashes。

For second， so we have to do all these calculations。It is a comparison table， Look how it turned out。

 let's see all of our Hastings here the MD5 Hch2， which is the 512 byte1。And encryptpt。

Did you see the difference as it is the same type of string？What is the password 12，3。

 we have an incredible variable of strength there。And encryption between our Hastings。



![](img/b6ba335daefa2c301f291a1377c067b4_30.png)

So guys， this is already a past matter， let's talk about it now about the script function in the crypt。

Okay， we have Bear A&S。Sorry， it's a  node。What would it be。

 what's the difference you can encryptpt and then decrypt？



![](img/b6ba335daefa2c301f291a1377c067b4_32.png)

Okay， so it's reversible， then you encrypt and then you photograph them。And it's like binary files。

Then it transforms the files to your string。Your， your attitude， your vcher， let's say， your text。

 write in binary， and leave it in a way。Difficult for you to read， this is widely used for databases。

 passwords， credit cards， and card numbers。Credit card in short。

 more interesting things that are widely used by programmers。Hey guys， we have some news here。

Let's create another table here in R MySQL and we have something new here。

When we are going to work with a binary encryption type， we have to specify it here in its column。

That you want， type in the Blob type Passs column。Because， guys， the news is here。

 because blob is the torque code large object， that is， it is large。

Binary object is a field created for storing any type of information in a format。Binary OK。

 so you have to use this in a specific way。Okay， so you're going to store all your information in binary mode。

Unlike the other one， write， the other function， which was a simple vcher。Not here。

 here it will be of Type blob， so all the information entered will be of Ty binary。

 and then we will encrypt it with our functions here in our MySQL。



![](img/b6ba335daefa2c301f291a1377c067b4_34.png)

So let's start with the encodecode function。The simplest in code function here。

Encode function is the simplest function， but it has already been removed in our MySQL version。

 but you can use it like this OK， but they even tell you to use the AES version。

 but it is possible for you to use the encodecode version。



![](img/b6ba335daefa2c301f291a1377c067b4_36.png)

So you can use the word in code anyway。Password 123 secret you can use if you want to view the select。

It will release a binary。A messed up binary， impossible to show here in our kitchen。

But you can use the word thecode to decode。So you encode and decode， then the word password 1，2，3。

The role of Co。No secret。A little secret， so when you use encryption。

 then you put a little secret in there so you can decrypt it。To be able to say hi。So guys。

 we also have the AES function here， which is the most recommended function by my SQL。

 the AES function， the strongest function， it's OK for you to use。

 so if I use the AES encrypt function password 123 secret， the secret is for you。

 and another password， so to speak a password that the user has for you to encrypt and decry your credit card number。

So you use the wordEES encrypt here。Then you use it。

 the same script word with your secret secret word here。

It's okay that only the responsible person should have access to the cryptographic password 123 with the AES command。



![](img/b6ba335daefa2c301f291a1377c067b4_38.png)

We also have people here， one is less used than their function here on the official adss website can also be used。

 although they。

![](img/b6ba335daefa2c301f291a1377c067b4_40.png)

They say it was removed， but you can use this type of encryption。Okay。

 you can use the DS function here。It's just another word DS encryptry and then use the script DSS to decrypt or decode in U。

Encoding and decoding。Here is your hash。All right guys。

 so here's a really interesting lesson for you to use in your columns。

So you understand W is and what is other， What would Hastings be， I would say topography。

I hope you enjoyed it， guys， so that's it， doubts， questions only in the course forum， hugs to all。



![](img/b6ba335daefa2c301f291a1377c067b4_42.png)

![](img/b6ba335daefa2c301f291a1377c067b4_43.png)