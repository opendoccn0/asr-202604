# 【Deeplearning.AI】人工智能初学者Python入门-｜-AI-Python-for-Beginners-｜-吴恩达-｜-Andrew-Ng-p21-P21_在Python中使用文件--BV1BpPMz5EKk_p21-

Data is often stored as files on your computer， such as your documents or your to do list or your notes that maybe you've jotted down in an application like Microsoft Noteepad or Mac T editit。

I actually use an app called Obsidian to store my own to do this。

 and it turns out Obsidian stores my to do this in basically text files。

 technically something called a markdown file， but more or less a text file。

And it turns out you can use Python to read the data or read the text from these files so that you can write code to use AI to process the text in your own files。

 Let's go see how to do that。In the previous two courses。

 you worked with data that was created and assigned to variables right there in the Jupyter notebook。

So you saw how to create multilined strings， how to create lists and dictionaries。

And you saw how we can create a list of food ingredients In this code snippet。

 There is this new line from iPad to display import display markdown。

 Don't worry about this for now and then create a prompt using an F string to ask a large language model to create a recipe using those ingredients and then sort the response in a variable called response and then print it out。

 Let's run。

![](img/406f5ee82c03292318d21551056fb0a0_1.png)

These two code cells。It turns out that instead of typing all the data into the notebook like this。

 chicken broccoli and rice。

![](img/406f5ee82c03292318d21551056fb0a0_3.png)

You can load data from a text file or maybe other sort file stored in your computer。

 Let's start by loading an email stored in a text file to command with users F equals open。

Brackets and then quotation mouse， email dot text。 that's the name of the file I'm going to open and read the text from。

 and then in quotation mark are our sensor read， so this will open up the file email dot text for read mode。

That email is a variable。I'm going to store the text from the email。

 T in and then when you're done reading a file， close it because this will free up some of the memory in your computer。

So by running this code， this just took all the text in file email dot text。

 read it and saved it in the variable email， so if to now print email。

 it prints out the value of that variable， which is an email from Daniel to me about his incredible journey around the world。

 this sounds like he had a lot of fun。

![](img/406f5ee82c03292318d21551056fb0a0_5.png)

![](img/406f5ee82c03292318d21551056fb0a0_6.png)

If I open up the email dot text file using text editit， this is exactly the file that is saved。



![](img/406f5ee82c03292318d21551056fb0a0_8.png)

And this is what？Python has read into to the Jupiter Note here。



![](img/406f5ee82c03292318d21551056fb0a0_10.png)

So let's go through in detail what this code does， so the file name was emailed that this is slot was a plain text file。

 and so this command opens up the text file， a reading mode and it assigns this open file to the variable F。

Next， email equals F Thought read， reads all of the text inside that file。

 and in its stores it did a string variable called email。And then when we're done。

 we close this file and just as a reminder， if you are wondering what this code does exactly。

 you can always go to a friendly AI coding companion to ask and it can give us this description and if you're curious。

 what happens if I don't close a file。

![](img/406f5ee82c03292318d21551056fb0a0_12.png)

Denni can also give you a sense of what might happen。



![](img/406f5ee82c03292318d21551056fb0a0_14.png)

Now that we've loaded this text into Python and saved it in this variable email。

 we use a large language model to pullproive。 So for example。

 I'm actually happy to read of the fun Daniel is having。

 but if I want a AI model to summarize it for me， I can write a prompt like extract bullet points from the following email and include the send information here's an F string to include the email text here。

😊。

![](img/406f5ee82c03292318d21551056fb0a0_16.png)

![](img/406f5ee82c03292318d21551056fb0a0_17.png)

And so this is a prompt。

![](img/406f5ee82c03292318d21551056fb0a0_19.png)

And then if I generally a list of bullet points to summarize this email by get on response on the prompt and then this print to bullet points。

After that。Then the AI model summarizes。

![](img/406f5ee82c03292318d21551056fb0a0_21.png)

Daniel's email for me。You notice that this output has these double asterisks。

 which corresponds to this word in both ways。This is a type of formatting called Markdown。

 You can also friendly the AI chatbot what Markdown means。 If you want to display this。

 you can use display。Mockdown。Bullet points。And this causes Python to print all this text in this nicely formatted way。

 and that's why at the top of the notebook I previously imported display and markeddown because I knew I was going to run them later。

 You learn more about this from an import。

![](img/406f5ee82c03292318d21551056fb0a0_23.png)

Commands in the fourth and final course， but for now。

 just remember you have to run this line of code before you use the display and the markdown functions。

 You don't need to print it out in this nicer format。

 but if you were to ever show it to a friend or if you want to read over it more quickly yourself。

 you'll just just makes it a bit nicer to read。So in this video you saw how to load one specific file email dot text in the next lesson we'll see how you could do this with your own text file let's go on to the next lesson。



![](img/406f5ee82c03292318d21551056fb0a0_25.png)

![](img/406f5ee82c03292318d21551056fb0a0_26.png)