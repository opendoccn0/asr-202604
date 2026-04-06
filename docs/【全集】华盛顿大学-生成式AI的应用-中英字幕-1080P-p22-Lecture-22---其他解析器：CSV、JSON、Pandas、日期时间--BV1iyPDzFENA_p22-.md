# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p22-Lecture-22---其他解析器：CSV、JSON、Pandas、日期时间--BV1iyPDzFENA_p22-

Let's look at Lng chaining parsers these deal with。CSV， JON， Padas， and daytime。

 these are the ones that we're looking at anyway。I assume that you're going to use the open AI。

A large language model like a GP 40 or possibly later。

This code basically reads the authentication key from either the environmental variable。

 or if you're using coab from the secrets that you have here with this little key icon。



![](img/7440a7bb924f22bc6b1050959dcdaf11_1.png)

![](img/7440a7bb924f22bc6b1050959dcdaf11_2.png)

This just installs everything needed， and then。

![](img/7440a7bb924f22bc6b1050959dcdaf11_4.png)

We're now ready to look at the comm separated list response。So this is good when you want to send it。

Or you wanted to send back a list of values， and that's a very common thing to ask it。



![](img/7440a7bb924f22bc6b1050959dcdaf11_6.png)

So here we can see the template list 10。

![](img/7440a7bb924f22bc6b1050959dcdaf11_8.png)

it's giving it the basic formatting instructions， soliciting up to 10。



![](img/7440a7bb924f22bc6b1050959dcdaf11_10.png)

And you have it here， so here I can take what is's listed here and I can ask for say cities。



![](img/7440a7bb924f22bc6b1050959dcdaf11_12.png)

And this comes back to me and a comma separated list of values， whereas it。If it doesn't。

Then you'd get an error potentially， but they've got that prompt lockdown pretty much so that it's going to give you that。

 So the subject， you can ask for really sets of just about anything。

 and this needs to be obviously in its foundation model for it to know。



![](img/7440a7bb924f22bc6b1050959dcdaf11_14.png)

I can ask for programming language and it gives me around 10 programming languages。



![](img/7440a7bb924f22bc6b1050959dcdaf11_16.png)

![](img/7440a7bb924f22bc6b1050959dcdaf11_17.png)

We can also parse Json results。 So you may want it to give you Json back。 And certainly。

 there is multiple ways to do this。 I did something。 I did a similar example to this before。

 but here。

![](img/7440a7bb924f22bc6b1050959dcdaf11_19.png)

![](img/7440a7bb924f22bc6b1050959dcdaf11_20.png)

I am asking for it in JO， and I'm basically taking the input and。



![](img/7440a7bb924f22bc6b1050959dcdaf11_22.png)

I am giving them the language that they submitted to me so that JON contains a language。

 and then we output French， Spanish and Chinese as translations。



![](img/7440a7bb924f22bc6b1050959dcdaf11_24.png)

![](img/7440a7bb924f22bc6b1050959dcdaf11_25.png)

And you can see that the results that I get are very much in a JsonN sort of format。

 We use a prompt template so that we can specify exactly what the prompt looks like。



![](img/7440a7bb924f22bc6b1050959dcdaf11_27.png)

It's also possible to query pannda's data frames。I have to admit。

 I have not had as much luck with this particular feature of lanching。Ideally。

 you could just ask it anything that you wanted to。 What is the average population。

Growth per US state or something like that。 And you would hope that it would go off and create this complex SQL type query。

 get you all this data， roll it up and give you what you asked for， however。



![](img/7440a7bb924f22bc6b1050959dcdaf11_29.png)

That is how it's structured that it could do that kind of thing。

 but I found that often it won't be able to find the functions to really actually affect what you're trying to either change on it or get back from it。



![](img/7440a7bb924f22bc6b1050959dcdaf11_31.png)

So here I just load in the Iis data set， this is a dataset set that I use for some things in my class。

 it's a very， very classic machine learning data set。

 It contains four measures for iriss and then what species the iris was。



![](img/7440a7bb924f22bc6b1050959dcdaf11_33.png)

And here I print out the head of the table， you can see all of the values that it。



![](img/7440a7bb924f22bc6b1050959dcdaf11_35.png)

That it contains。Or at least the top values that it contains。

 And then we're going to tell it to answer the user's query and with the formatting instructions。



![](img/7440a7bb924f22bc6b1050959dcdaf11_37.png)

![](img/7440a7bb924f22bc6b1050959dcdaf11_38.png)

And we are putting in a prompt and L11 in the parser， which is a very common chain sort of format。



![](img/7440a7bb924f22bc6b1050959dcdaf11_40.png)

And then I can ask it， get the mean of the supple length column。And typically this will work。

 but you have to be careful， it doesn't know a wide array of functions。

 and it's very easy to cause an error at this point where you're just using something that it doesn't understand。



![](img/7440a7bb924f22bc6b1050959dcdaf11_42.png)

![](img/7440a7bb924f22bc6b1050959dcdaf11_43.png)

So we can also do a date time。In the daytime。The prompt that is built in a length chain ensures that you're given the date in the format that it's expecting that way it can。

It can parse it properly， because there's a million different ways to format a date。



![](img/7440a7bb924f22bc6b1050959dcdaf11_45.png)

![](img/7440a7bb924f22bc6b1050959dcdaf11_46.png)

And then we basically print out what the prompt actually looks like。



![](img/7440a7bb924f22bc6b1050959dcdaf11_48.png)

And then we build the chain。Very similar sort of chain where you have the prompt part processor。

The large language model is going to， and then the output parser。



![](img/7440a7bb924f22bc6b1050959dcdaf11_50.png)

And we can ask it when。When was the Python language introduced。

 anybody else watching the fall out series based on the video game， I always liked that video game。



![](img/7440a7bb924f22bc6b1050959dcdaf11_52.png)

But I did ask when is the date of the war in the video game fallout and it gives me 10， 23， 2077。

 I didn't remember the exact date， but I remembered it was in October。And I remembered it was 2077。

So that saves you from having to deal with the prompt。Process all that data out of there。



![](img/7440a7bb924f22bc6b1050959dcdaf11_54.png)

Thank you for watching the video， this is how you do some basic parsing。

Of things that are built into the Lang chain library so that you can parse out data that is coming from the unstructured data that Lang chain is giving you。

