# 【全集】加州大学戴维斯分校-使用SwiftUI开发IOS-中英字幕-1080P-p05-Lecture-5---扩展与视图修饰器--BV1SWwkz9Et4_p5-

![](img/6385da8b9a33db3487d2b125ddc7aa3c_0.png)

Okay， so。Yeah， welcome back。 And so there are few announcements here。

 So first thing is the assignment0 is due this Thursday。 Okay。

 and don't forget to submit your reposory link to the Github to the canvas， okay。嗯。And also。

 the assignment1 is extend to this Friday。 So you've got one more day to finish that。

And today we're going to actually to cover some gaps between you know what we have right now。

 so current schedule between the let you know some。

Additional information for you to finish your assignment one， okay。

 and assignment two going to be released， maybe going to be released next week。But let's see。

 So if we can cover all the thing。 you know， this by this Thursday。

 maybe I' gonna release that on Friday。 But if not， I'm gonna release that on maybe next week。

 maybe next Tuesday。Okay。Yeah， that's all and now that's。Okay， let me see。

 let's pick it up from where we left last time。

![](img/6385da8b9a33db3487d2b125ddc7aa3c_2.png)

Actually， let me first change the。Appearance， okay。Okay。悲しい？So also we have a there were typo here。

 So last lecture， I put a maybe something called color background color。 right。

 it should be card background color。 and the name you put here should be consistent with this one。

 Okay， otherwise， it's just gonna give you some， you know， just。A clear color because， well。

 the compiler cannot find the one， right。So yeah， this time we I correct this one。

 This should be called card background color。 Okay， now we have a color here。 right。

 This color is defined our assets folder。But what if you want to do something like more native few。

 So， for example， you want to do something like color， though， maybe maybe we call it as like system。

 background color or whatever， something similar like that。So how are we supposed to do that？

We use extension to achieve that。 Okay， so now let's go back to this one。 Now let's create extension。

 okay。So by creating extension， we gonna use the keyword as extension。 Okay， followed by the keyword。

 it should be a name like what kind of package you want to extend。 Okay， in this case。

 we want to extend on color。Okay， the syntax looks like kind of like that。 And by using extension。

 we essentially add some additional feature into the library or into the package。

 you want to extend on。 And as you can see， the color is defined in Apple standard library。 Okay。

 and usually you cannot just go to the source code and modify， you know， modify the code。

 they provide you。But by using extension， you can add additional feature afterwards， even， you know。

 by adding some feature to the standard library。 Okay， it's doable。

 Now we call we we by using this syntax， were gonna extend some feature on the color。 Okay。

 now we can add additional static static left color。

 And this time we're gonna call this a system background。Color。Bron color。Okay。

 I' gonna go just go with the system background。 Okay， and this time we're gonna move this thing。

 Okay， to here。Okay， so by doing that， we add additional static variable。

 name as static constant variable， name as system background。 Okay， to the color。Now。

 we can use this color just doing something like。The native US syntax by doing color。

 do system background。Okay。Let me actually show you at least one。It should be the exactly a thing。

 okay。And before we move on， let me first show some feature of the。The preview panel。 Okay。

 so go to Preview panel here。You can see there are several buttons here and you can go with this one。

 click on that。 you can see theres a some additional feature you can adjust。

On you can do some adjustments on the preview simulator， okay。Maybe for example。

 if I want to see a dark mode， I can go with the color。Okay and go with a dark。

And you can see it change to a dark mode。 Maybe it's not visible on the screen。

 but the color actually is not like pure dark。 It has some compare like contrast between the background。

Color， okay， now that's。Go below to check the。Actually， it's a little bit mess right now。

 messy right now。 So you can see this is the preview block we have。 Okay。

 and by doing the kind of change the color scheme here， essentially。

 the compiler just throw actually， the X。 just add a additional view modifier on the preview。 Okay。

 so you say prefer the color scheme。 Okay， and this time you go with dark。

 so that's actually how you modify your preview。😊，Okay。

 so there's a lots of bunch of different view modifier can applied on preview。

 So this is one of that iss called preferred color skin， okay。And yeah。

 we're going to talk about more like how to customize your preview and to， you know， like。

Make more sense to your workflow later， okay。Maybe we going to go back with light by default okay？

Now， let's see how we actually can。Like organize our code into different file， for example。

 extension here。 Usually we don't want this kind of extension here。

 Maybe we want a more clear file structure so we can create a file。 actually。

 let's first create a group。 So the group is kind of like a folder。But in Excel。

 they call this S group。 Okay， now we gonna call this as extension。Okay。

 just to help you organize your code。 Okay， now inside this folder， I' gonna create new Swif。

Swift far， okay。And this time I'm going to call this as color with a plus sign。

 and I'm going to say utility。Okay。Okay， so there's some naming convention for creating an extension file。

 So usually you go with the library or the package you want to extend on first with a plus sign。

 and followed by the plus sign is the name。 you want to name the。F， for example， in this case。

 I just provide some utility function or utility property to the library to the color。 Okay。

 so I go with color， plus sign and utility。 And let's create this file。

Now let's go back to our group card view and move this thing。Okay， do here。Okay。

 let's try to compile this thing。 And you can see there are some warnings saying like the color cannot be found。

 cannot be found in this scope because the color is defined in swift。

So if you are familiar with the old UIK thing。You're gonna know there's another color package in the old world is named as U I color。

 I believe。And so Apple hasn't put all the functionality from the UI color to the color library。

 But in this class， we're gonna focus on this library， this color library。

 instead of the other thing， okay。So we can go with the。The color phone the swift UI package， okay？

Now， that's how we actually organize your code to different file， okay。

 usually we do this into dealer by using this name convention。

 we create the extension file to hold our extension。Okay。Now， let's go back to the content view。

 So right now， content view is still nothing just simply text。 Okay， but what if you want to。

To create a list of view， to display all the different group card view we created before， okay。

Now that's first trying to， you know hard hardco several different group card view。Gop。

Card view here。 Okay， you go with by name， maybe。Group 1。Al， and you can actually copy paste several。

 Well， actually， we need a container。So first we go with the V stack。Okay。

 we can have multiple group of carview here。But the thing is。

 you usually you don't want to hardle all these things because they may。

 you may want to display their this thing dynamically right， during the wrong time。

 So there's one thing called for each。 Okay， you can use for each。 essentially the for each。

 as I mentioned before， is just like a full loop to loop over a group of data and。

F the data into the your view。 Okay， and create multiple view， okay。And。Now， before actually。

 I show you how to use footageage， let's first create some dummy dummy value for our to use， okay。

Let's take a look at this code block。 This is a new thing。 So actually this one， this block here so。

嗯。Do you still remember the syntax for the computer variable？Or yeah。

 the syntax for the computer variable， they're actually quite different。

So if you still recall the exact thing of compute variable， you should know for the compute variable。

 you don't have this assign symbol here。Okay， so this thing is called closure initializer。

 So it's essentially。When the compiler want to first first time initialize this variable。

It runs this code block。 Okay， I return something。 Then you it use the return value to assign to this variable。

So in this case， I simply generate。You know，10 name， okay，10 like group 1， group 2， group 3， Okay。

 and to app then to a array and I return this array to assign to this variable and remind group names。

 okay， and。There's one more thing to mention is here。 Okay， so this is a full loop in the Swif。 Okay。

 and this thing is unique is quite special in Swif。 Is this called rangech。Okay， by doing that。

 I essentially create a range of value from 0 to 10。 and it's inclusive。

 So it includes 0 and includes 10。 Okay， maybe if you sometimes don't want the 10。

 You want to be exclusive。 You can go with like that。 Okay， so you has to be less than 10。

 you can do something like that。 Okay， but this time I just go with。The inclusive star。And。

 of course， for this thing， Okay， I append a， I create a new name and append the name to the array。

 I can go with three interpolation style。 so I can go with maybe。

A flash and with the just eye inside this。And there are， this is total。This is valid， okay。

Let's go back。So an question on this one is closure neutraltizer。啊， behind the。Aable names。Also。

 after。要方是。W so。To up here。Wai， could you be there。嗯哈。哦。Okay。By doing the closure initializer。

 you have to use this syntax。 essentially， you create a you create a function Well here， right。

 and this one is essentially calling this function。Okay， and for this one。

 is's actually a special syntax for。Constructing an empty array in Swift。So as I mentioned before。

 So this one。The string， okay， this one is essentially equals to。Let me see it should be very。喂。

Is that clear， so the type is essentially the same in that swift？Maybe I mentioned like last lecture。

 maybe。I forgot， but so this thing is just a synthetic sugar。From the swift language。 Okay。

 so during compilation， you're gonna compile this thing。To this type， Okay。

 and this thing is generic type。 Okay， I talked maybe last time。And by doing that， So maybe。You。

 okay， let me change the。这屋味。I can go with a array sorry， a array。去。

So maybe that one looks more familiar， right。So you have a array as your class， okay。

 and the generictype for that one to store is string， and you call a constructor on that。Okay。

 so they're essentially the same thing。 Okay， do you need for。You don't So do you still。

Will you initialize that area？What do you mean about parametersesis， like what do you want to。

 where do you want to put the parameters like after they string。喂い。

number15 do you still need app parentheses after a strain？Since you were。Do you call constructor。

 Yeah， you do。 You call constructor on the array Yes yeah。So， that's。Yes， yes。Yeah。

 that's simplified where it's called synthetic sugar。 Okay。

 so there's a like multiple ways to doing a race。 Actually， you can。

 you can also do the type annotation as I mentioned before， like this one。Okay。

 they're also the thing。い。Okay。Now。So you' are clear about these suprem here， right？Essentially。

 define function and call function。Now， let's use the for each here。 Okay。

 so now I have a list of names or list of strings。 Okay， I want to do a4 each on this。嗯 come了。で one。

s see the syntax looks like that。 So for each takes a data， okay。

So the data we're gonna pass in these time is reminder group names。

 which is a list of string or list of names。 Okay， and you can see it also takes content。

 And let's take a look at this type annotation here。 So the X actually provide this type annotation。

 So for this one， actually， you can see is a closure。 Okay。

 you don't have to know about this type like dot element here。 You don't need to worry about that。

 But essentially， it's a closure。 Okay， it takes something。And returns。Actually。

 it returns something。 but use this underscore means we don't care what kind of thing it returns。

 Okay， now actually， we can hit the return to see this form。

 So this form is the trail en closure simplified process I mentioned before， okay。

So the compiler by doing like you hitting the return button。

 the Xco actually can automatically do the simplified process for you， okay。And for this one。

 I'm gonna call this as。Let' see what I gave a name， It's。Just call his name。Okay。So in this case。

 essentially， I create a full loop on the reminder group names。 Okay。

 and the name is the individual name。Individual elements of the remind group names。 Okay。

 now I can utilize this name to create our group card view。So he takes a name， okay。ければね。

Now let's try to compile this thing。 Okay， actually， there's an arrow。Sorry， give me a second。Okay。

 so trying to take a look at this arrow。 It says referencing initializer。 blah， blah。

 blah on for each requires a string to conforms to a protocol name that's identifiable。

So the thing is。When you， when we do a four each on something。 Okay。

 the the compiler actually want the Sw U I want all the elements inside that array。

To be identifiable。To be conformed to identifiable。 Why is that。

 Because later we're gonna go over animation stuff and the you are gonna try to figure out。

 So the order of the view inside some container like inside the for each。 Okay。

 and when you do animation， you want to take a look at this order and see how to actually I can animate this views。

So this identifiable gonna provide such information for the UI。

 like how you actually to identify your view。So the。

 let's see how we actually to conform this into identifiable。 Okay。

 so it says the string has to conform to identfiable。 Okay。

 but the issue is the string is defined in standard library， and we cannot modify standard library。

 right， just as we。The situation is exactly same when we're dealingt with the color so we can create extension to extend on the。

Strering clause， okay？Now， let's actually create a new file here。 This time going go with。

String plus you。听温器。And the syntax， again， is same。With extension。

 This time gonna extend on the string， okay。Now， this time I want to the string to conform to something。

The syntax is like that。 Okay， I want to stream to conforms to identifiable os。

To conform to identifiable。Okay， but you may see before。

 So the protocol sometimes requires have some like requirements。

 So if you want to the view to behave like you want tostruct to behave like a view， it has to。

 you know， provide a body， right This case is exactly the the。

 So if you want the string to conform conform to the identifiable， it has to provide a。嗯。

A variable named I D。 And the I D should be a unique identifier。 Okay， this case。

 I'm gonna just use the U U I D thing。Okay， I'm gonna just use that as a computer variable。

 I'm gonna just return the U U I D and call construct on this thing。 It retain the U U I D， okay。No。

 there's another warning name that's like， it says I D has to be declare as public。

 There's some constrain when you're trying to。Extend or like you want to conform to Port to a like internal library。

 So in this case just gonna put a public here。 So you don't need to worry too much about this public as you just need to know this is required in this case。

 Okay， we're gonna if we have time， we're gonna talk about the access control in the swift。Okay。Now。

 let's go back to our content view。 So by doing that。

 we already have the string to conform to identifiable。

 So when each time the Sw U I want to check the I D for a string， it go into this function call。

 Okay， it check the I D and it returns a unique universal identifier， okay。

That's trying to compile this thing one more time。Here we go， you can see actually's。Oh， actually。

 I forgot one thing。 So you have to provide a container。To wrap the for each。

 because the4 each essentially， when during the compilation， you just create a multiple view for you。

 Okay， so you have still have a still need a V stack to continue this view， okay。And now it's train。

 And that's actually。Change the frame。That make it a little bit more nice。

 Maybe you' got to always height。Yes， I should let me see what height put the。So。Okay， it's a。150。

Here we go。 Maybe and we also maybe want some padding， okay， horizontally。

So that's how to do things like that。Now， let me see。Actually， we can also give a background on the。

V stack。See background colored or maybe gray。And then you can make like see the layout。

But there's one more thing is now we have a V stack with 10 group of card views， okay。

 but you can see from the preview so they kind of overflow the screen because there are too many views。

And if you're trying to run this thing， you can see you can actually interact with the view。

 because it's just visa that it's static。So how to solve this， how to solve this situation。

 you can have another thing。 It's called scroll view。Do wrap a school view。

Put the B tag into a scroll view。 And this time， you can see， you can scroll through the list。Okay。

 that's how I do that。And you can actually remove this V stack。Cause， well， for every scroll view。

 essentially， you already have a V stack embedded in the scroll view。

 So you don't need to explicitly put this V stack here。Okay， so that's how you。

Use for each and you know， the elements for each inside the for each has to conform to a identifiable okay。

 and that's also how you to make things scalable。Okay， all clear。Do you need to pass another？No。

 you can actually。 But in this case， when the elements。 So first， is， this is a ray of string， right。

And。When， when the footage loop through the array， essentially， he access the individual string。

 right， So it requires the two individual string to conformence to identifiable。

 So when your your elements in this case string， already conformence to the identifiable。

 So the footage gonna just look at the I D。 Okay， gonna fetch the I D。

 So all these things is done automatically behind the thing。Okay， actually， you can provide I D。

So it takes another called ID and this thing。You看看 with self harsh value。Something like that。

So this thing here， this special syntax slash dot self do actually just going to always go with slash the harsh value。

This is this is key pass， is called key pass， essentially it tells compiler whenever you want to use the ID。

 okay。Don look at there's one property name as harsh value。 Okay， it's defined on itself。 Okay。

 just check out this property。 Okay， so you can sometimes if you don't want your stream to conform to identifiable。

 you can do things like that。Okay， so you can specify the I D。

 like tell the compiler where you look at the I。Okay， is that clear？

So the key pass actually is quite complicated。 synt in a swift。

 and we won't cover too much about that so。In this class。

 you can just make your element conform to identifiable。Okay， now let's see。So。Yeah。

 so that's actually， let's go back to the document I send on Sunday。 Okay。

 so there are some hints or there's some gap for you like we。

 you have to know for your to complete your assignment 1。 Okay， the first thing is the shape。

So again， everything is with U is a view。 and it's the same case for shape。

 And the shape is something conformence to view。 Okay， you can use ship just like a view。 Okay。

 actually， let me actually。Write something。Just go with a new group。Maybe必呀。

And let's create new file。Here we go。 I'm going to use this thing。 Okay。

 so there's a lot of different shapes。Defis in the shapestruct。 So one thing is， actually。

 the shape is a protocol。 Okay， so you can you can do like rectangle。 Okay。

 and when you check the documentation， maybe again， holding the option key。 Check the documentation。

And let's go to the bottom and see the relationship section。 Okay， you can。

 you can see the rectangle conforms to a shape。 Okay， and the shape conforms to a view。Okay。Now。

 that's how you do rectangles。 You can also do circles。 as I mentioned before。

 You can see the rectangle actually automatically expand the entire screen。 Okay。

 you can also do circles。は对。And this shape， you can change the color for the shape。

 But instead of using the for foreground color， in this case。

 you're gonna use another view modifier called fill， okay。So in the field modifier。

 you can pass some color。 Maybe you gonna go with red。 and you can see the change to red。 Okay。

 that's how you use the shapes。 And in the assignment， you may want to use some like circle。

 you know， to achieve some。Vio you want， okay？Now。That's another topic is about the layout。 Okay。

 so we have talked about the vertical stack， the V stack and horizontal stack。 We have another stack。

 Its name as Z stack。So the Z axis is from， you know， let's take a look at this simulator here。 Okay。

 so the Z index actually is。The access from the， you know， out of screen to into the screen。 Okay。

 so it's kind of the depth。And whenre using the Zt， actually， I'm gonna put the Z stack here。

It puts things。On top of each other。 in this case， I' gonna go with another rectangle。

 You can see you put the circle on top of a rectangle。 Okay， that's how you use this stack。

 But there's other ways to lay out things on top of each other。 One another trick you can do is。

By using the background view modifier。 Okay， So for example， again， I have a copy this thing。

I have the。Circle here。Okay， I have circle here。 Okay， so what if I want to put some。

 put a rectangle， you know， at the top at the bottom of this circle， I can go with the background。

 Okay， the background。Take can takes a view。 Okay， take a look at this method。 Okay。

 the signature here。It takes something called content。 And content， you can see is a closure。

 So that closure takes nothing and returns a view， okay。Again。

 you can see the auto completion is something like that。 And you can。

 you can see the content actually is a trade closure。 Okay。

 so you can expand this thing to like that。 Okay， now in this case。I can put the rectangle here。

 Okay， now that's， that's， that's how you're using the background to lay out things like。

On top of each other。 Okay， and another thing is overlay。 Okay， by using overlay。

 essentially put something。Onto another thing。So you can have a rectangle here。And I want to overlay。

A呀 a。C口。😔，S。Actually it's it's not visible here， they're all black， I don't go these colored are red。

You can see you， you overlay a circle on top of a rectangle。 Okay， there are。

 So there are three major ways how you lay out things like in depth， okay。Let's see the next one。

Next is the if L statement in Sw UI。So as I mentioned， maybe in the first lecture。

 why we want to use the Sw UI case the Sw UI is built with Swift and the same text is exactly the same as swift language。

That's why you can actually use the E L statement， maybe just a year。

 or you can also use switch statement inside a swift U I view。 Okay， actually， let me show you。

 actually， I'm gonna copy this。Okay。Ting to please。Its more。oos。Here we go。Okay。

 so take a look at this code block。 You can see I have a flag。 I have a variable。 It's a boolean。

 Okay， so I is false。 and this is the view I want to define。 Okay， in this case。

 I can see if this thing is true。 I'm gonna display this S F symbol。 Otherwise。

 I'm gonna display this S F symbol。 Okay， so the if L statement is exact is totally valid in this U I view。

 okay。Now， maybe I can take a look at the preview here。 I can change this to true。

 and I can see the change。I resumesum this。Preview， you can see the change。 Okay。

 that's how you use if else statement， or I can see。 maybe I want something more。Complex。

 maybe I'm gonna go with just a text here。 Let's see hello。Is a V stack。Yeah， these two things。

 And I can just get rid of this else。 Maybe I see if this thing is true。

 I'm gonna display additional element。 You element。 or if this is false， I can just show the text。

Actually。Resume the same。You can see， I just show a text。Okay。

 that's how you use the if L statement in the U I。So you can use if else if， and you can use switch。

 they are also valid， okay。Now， let's take a look at turnernary operator。

 the usage of turnary operator in the suit U I， okay。Now， this time， I have a button。In this case。So。

 the button。Can be used to toggle this boolean。 Okay。

 so you can see this special function called Taggle。 Okay。

 so the tagggle actually is automatically generated for every boolean you have in the swift。😊。

And by calling the tole on a boan， essentially， it changed to the， it changed the boolean to false。

 if it's true and vice versa， okay。So in this case， when I toggle this thing。

 when I click on the button， it change this booleion to false。Or change it to true。

 And I can use this。Turary operator here by changing the image。 Okay， so if。That bullying is true。

 I'm gonna display this thing。 I can use this thing。 Okay， if it's not， I' gonna use this thing。

So instead of using the if else， you can just use train operator inside a view modifier， okay。

 actually， you can see。The live action here。 So it's totally working right now。Now呃。Yeah。

 so you can use the turning operator inside any。ViewMoifier。 okay。

 and it's quite powerful when you're trying to modify things on the fly， okay。那。

Let's go to the next topic is about like how to achieve a tap behavior without a button。 So so far。

 we can have a button to， you know， to do some action or run some code when we tap on something。

 okay， but what if we don't have a button。Actually gonna me copy paste this。うん。Here。So in this case。

 now I， again， I use the E else statement to display two different。Icon， okay， and this time。

 I don't want a button。 I just want to type tap on the image or the SF symbol。

 so I can define I can add a view modifier name as un tap gesture。 Okay。

 and un type gesture takes a closure， which is the function want to execute when somebody tap on the element U R elements。

 in this case。So as you may expect， when I click on the image it changes to the field one okay if I click on one more time it go back that's how you use this view modifier to achieve to monitor the tap behavior okay。

Now there's one more thing is you can see we have two un tap gesture。Here， okay， and theyre repeated。

 Okay， Sometimes you don't want that kind of redundance in your code。

There's one more thing you need to know is。Group。So group essentially， can group different。

U element into one U element。 And it does nothing， actually。 So it just kind of a。

A swift UI view to help you organize your code， but you can use this thing to achieve some。

Special thing， for example， you can just apply one。On tap gesture。 on this entire block。I' the group。

 and you have to steal the same behavior，And you can even， let me see。

 can change the foreground color。 Yes， and you can change the foreground color， maybe to。Red。

You can see， so。When you apply a foreground color， some you like that on the group。 Okay。

 the group will propagate。This view modifier into individual elements inside the group。 Okay。

 in this case， during the compilation， essentially。

 you apply this view this for color view modifier to both image。 Okay。

 Thats how the group work behind thing。No， let's take look at next thing。 Okay。

 the next thing is how to， how to scale an image。 Okay， so as you can see here。The actually。

 I' be trying to copy this。So in this case， I， I have two image。 Okay， two SF symbol。 Okay。

 as I show you before。 in this case， I'm trying to modify the frame。 So essentially。

 I' trying to scale the second U R elements。 maybe make it a little bit bigger。 Okay。

 but you can see the image doesn't actually scale。So by checking out this blue rectangle。

 you can see the f actually expanded。But the scale is not。

 So the reason is by default for all image in Sw U I， they cannot be re， reized。Okay。

 but you can bypass this constraint by holding if you modify a name that's reizable。

 You can explicitly tell the compiler this image。Cant be reized。Okay。

That's how you want to do things like that， okay？No。

 I think that's all you need to know for you to complete your assignment 1。Of course。

 you may need to know additional information about how to apply shadow。

How to to do a strike through on the text so you can check out online or you know。

 to take a look at the document They are here， okay。Oh， actually。

 there's one more thing I want to mention is。The image。Actually， it's a button。Okay。

So all the thing I show you before， you can do button button like that with a label can and do something here。

 okay。Like how will do something here。 So there's another way to define the button with U I。

 Actually， you can define the explicit view of the button。

 Let Take a look at the constructor it provides。So take a look at this one， this constructor。

So this should shall have two arguments。 First one is take a action。

 which is kind of the behavior you want to achieve when you type on the button。

 And second one is a label。 label is a view you want to use on the button。

So maybe this time I' gonna go with just。あ。AndIn this label， I can go a little bit， maybe。Fancy。

 maybe I can just put the image here。So you can take a look at this， so this one， this one here。

Is a button。 Okay， and this time is， it's not just a text。 Okay。

 you can provide some a complex view to the button。 Okay， you can maybe also even put the text here。

Hello。Like that。 Okay， you can see by T for plus a horizontal stack between different elements inside this block。

 Okay， that's how you。You know， to define the button in a different way。Okay。No。

 we have  seven minutes left。 Okay， now let's go back to。Our cold before。 let me check。

 So it should be group card view。Yeah。So。Minimmin this thing。 Okay， so right now。

 you can see in the preview window， we cannot re the boundary of our card。 Okay。

 so you can modify your。Your preview to achieve that。I remove this thing。Okay。

 this time I'm going to apply a a background。 Okay， as I mentioned before。Of course。

 you can just apply a background here， okay。And like。Well， actually。Instead of doing background。

 so we can do this step here。 Okay， and put a color。 Maybe not gray。At the top。

 at the bottom of the group card view。 So right now。

 you can see more clearly the boundary of a group card view。 Okay， of course， you can also do the。

 the， the background thing。Again， I'm gonna go with pray。 Okay， as how use the background。

 But this time， you can see the background actually is not really visible。 The issue is。

The this stack， actually， just as big as our card view。 Okay。

 so the this stack or the these stack or the edge stack or the container。

 they just take the space they need。Okay， in this case， you can see， oh， the inner。

 the inner group card just need that much space。 I so I won't just grow。

But you can explicitly to tell it to grow， Okay， by using。The， the frame will modifyifier。

 in this case， I can see the max width to be infinite。 Okay。

 and the infinite actually is defined in C G float。 C G float do infinite。 Okay。

 but due to type inference， you can just get get rid of the C G float。Okay。

 so by applying this trick， you can explicit to let this stack。To take all the space is available。

On its like on its the X axis。 Okay， of course， you can expand the height to the max height because again。

 infinity， and you can see expand。Okay， that's how you do this thing。

Of course you can actually to apply this free view modifier。Tice。This time you can just go with。

Do something like that。 It's also the exactly same syntax， okay。No， actually let's see。So。

What if I want to apply our own view modifier， Because actually， when you're developing your own app。

 you can see again and again， you may sometimes want to expand your view conveniently。Okay。

 so how we supposed to do that。 So maybe we want to combine this two thing into our own define our customized view modifier。

 We can do that。 Okay， now actually， let's first create a new group。 maybe just call us view Mo。

Fi earth。 So this time， we want to define our own new modifier， okay。I'm gonna go with a。Swift file。

This time I'm going to call that as I see。Maybe必。Go is。Expand， okay。Maybe I won't call that a expand。

 okay？So。Now， I want to change it to swift U I。 Okay， I want to definestruct。Name as expand。Okay。

 and this thing has need to be conform to one thing called view modifier。 Okay。

 to define our own modifier。 We can do something like that to declarestruct。 This time。

 we call this expand。 And it has to conform to view modifier。 Okay， so again。

 there is some constraint to be something behaves like a view modifier。 In this case。

We have to provide a function， named body。Okay， body essentially modify something。

 So the content passing is the view。 you call this view modifier on okay。

 and you can use this content and apply some view modifier on that。 In this case。

 I maybe I want to go with Max with。Infinite or max height， again， infinite。Okay。

 so now we have our own view modifier， which can expand on both direction。 Okay。

 now let's go back to our group card view。 Let's try to apply this thing。 Okay。

 get rid of this two thing。So we can call another view modifier named as modifiers。 Okay。

 inside this。Modifier， we pass the expand structure we defined。Okay， now again。

 let's trying to resume this thing。And you can see the effect is the same。Okay， so essentially。

 it goes to this one and apply this view modifier we just created。 Okay。

 and this view modifier essentially just expand entire。Like in both direction。 Okay。

 that's how you define your own view modifier。But we want， we may want to take。One more step。

Cause it's kind of ver， right， you can say dot modifier and press another thing。

 Maybe we want to something more native。 We， we want to say dot expand。 Okay。

 how we actually achieve that。 So cause we are running out of time right now。

 we're gonna show you guys next time about how to actually define more native version of view modifier。

 okay。Any question？ok。All right， then see you guys on Thursday。I do want。



![](img/6385da8b9a33db3487d2b125ddc7aa3c_4.png)