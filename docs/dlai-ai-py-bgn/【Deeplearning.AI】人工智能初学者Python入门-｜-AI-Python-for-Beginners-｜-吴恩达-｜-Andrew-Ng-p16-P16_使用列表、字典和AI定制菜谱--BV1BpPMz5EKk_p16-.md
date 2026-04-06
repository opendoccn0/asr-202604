# 【Deeplearning.AI】人工智能初学者Python入门-｜-AI-Python-for-Beginners-｜-吴恩达-｜-Andrew-Ng-p16-P16_使用列表、字典和AI定制菜谱--BV1BpPMz5EKk_p16-

As you've seen， dictionaries and lists are both useful ways to organize data In this lesson I'd like to go through with you a fun example about storing your friend's food preferences in a list or a dictionary or a combination of both and using that as data to customize a prompt to an AI to suggest recipes for your friend。

This gives us a more sophisticated way to store data and use that data to customize a prompt that's fed to a large language model to then generate some pretty interesting and hopefully delicious outputs。

 Let's take a look。So。I'm going to define the dictionary to store the food preferences of Tommy remember we're using curly braces here because this is dictionary。

 then the key dietary restrictions maps to the string vegetarian favorite ingredients。

 maps to a list of two favorite ingredients， tofu and olives。This is his experience level as a chef。

Maxum spice level six on scale of 10。 so let me run this first cell and the second cell and you notice that the dictionary has four keys as well as four values and the first values is a string。

 second value is a list strings， the third value is a string and the four value is just a number just as we saw in the previous lesson if you want。

 you can print out the keys of the dictionary and you can also print out the values of the dictionary like so。



![](img/5f6d54b04b4ddbf2827a23be75cf7d88_1.png)

Now， if we want to recommend a recipe for Tommy to try out I could use a prompt like this so this says please suggest recipe to tries for the fine ingredients and then this is an F string so cur braces as usual for an F string and in food preference Tommy which is the dictionary weef up on top square bracket to look up the value associated with the key favorite ingredients so this should plug in tofu and all is recipe should here to find dietary restrictions the look up Tommymy dietary restrictions difficulty a recipe should be this should be pull up the value intermediate and as says experience level and then the maximum spice level on a scale of 10 is6 and to provide a two sentence description。



![](img/5f6d54b04b4ddbf2827a23be75cf7d88_3.png)

So let me run that and if you want， you can actually take a look at what this prompt looks like。

And here's the prompt。And you see that all the values in the curly braces in my F string have been filled in by pulling the right pieces of data from the food prefaces Tommy Dictionary。

And if we now print response。

![](img/5f6d54b04b4ddbf2827a23be75cf7d88_5.png)

We then end up with this。 Try make it， Mediterranean tofu and olive stirry。

 Saled cube tofu with bell peppers。 You know， I know， sounds pretty good。 And this is vegetarian。

 And he notice that this recipe included both tofu and olive。

 So we've got in both of his favorite ingredients。😊。

Feel free to pause a video and plug in your own favorite ingredients and your own dietary restrictions of any and so on and see if this gives a result to your liking。

Now， let me just run through one more example of customizing this a little bit further。



![](img/5f6d54b04b4ddbf2827a23be75cf7d88_7.png)

You notice that all the data we have so far relate to Tommy's food preferences。

 so it made sense to create a variable in this case， a dictionary to store his preferences。

But if he tells us that in his kitchen， he's running low on spices。

 except for these four cumin tumeric orgono Paprika。

 then we can write this prompt and let's run this to set the available spices variable and let's now run this to generate the new prompt and in my F string here。



![](img/5f6d54b04b4ddbf2827a23be75cf7d88_9.png)

![](img/5f6d54b04b4ddbf2827a23be75cf7d88_10.png)

Available spices gets inserted。Over here， which is why the pro now looks like this。

 spices is cumin tumeric oro Paprico。And if I set recipe equals Gi El response and let's printer recipe songs。

Then。This generate a Mediterranean tofuin olive stir fry that uses Cuban organo and paprika and doesn't use any other spices than the ones that he says he has his kitchen right now。

 so that's pretty good In this example， I use mainly short recipes where we also sit to provide the two sentences description so you don't have too much to read。

 I encourage you to change the prompt to have it give you step by step cooking instructions。

 And also maybe try adding a key value pair to the dictionary that indicates your favorite cuisine to see if you can suggest a recipe in your favorite cuisine。

 And the nice thing about writing coat like this is if say Tommy were to run out of another spice。

 say he use up all of his organo then you could delete organo。

 rerun this regenerate the prompt and then with this code， have it generate。



![](img/5f6d54b04b4ddbf2827a23be75cf7d88_12.png)

The new recipe with a different set of available spices。

 So I encourage you to try out different variations with providing different types of data in the available spices or the food preferences tell me。

 or you can change it to your name， food preferences your name and see what interesting recipes you can get。

😊。

![](img/5f6d54b04b4ddbf2827a23be75cf7d88_14.png)

![](img/5f6d54b04b4ddbf2827a23be75cf7d88_15.png)

So you've learned a lot about this and dictionaries and how you can use them to customize prompts as a preview of what you see in the next lesson。

 you saw earlier that we have set food preferencefaces Tommymy dietary restrictions to be vegetarian。

 it turns out that there's another way to store this data。

 which is a were to say food preferencefaces Tommymy is Tommymy vegetarian or not true or false and I can store a value with the is vegetarian key to be associated with the value true。

 and if I do this then food preferences Tommymy now becomes a dictionary with five keys where a key is vegetarian that's associated with the value true。

And for someone else that's not vegetarian we could replace true with false and a computer will know how to handle that as well。

 and it turns out that there are some advantages to storing some values explicitly as true falses such as if you want to make sure you really really keep track of whether or not someone is vegetarian to make available the right food options available to them。

 but to learn about all this and how to compare data。

 which will set us up to let AI help us make decisions， let's go on to the next video。



![](img/5f6d54b04b4ddbf2827a23be75cf7d88_17.png)