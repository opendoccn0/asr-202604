# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p36 P36 材质函数 [BV1SwAPzEEHL_p36]

🎼Hello and welcome back to another episode of five minuteute materialster today we're going to be looking at material functions。

 what they are， when to use them， how to use them， why to use them because I was thinking it's actually surprising that I haven't actually made this video yet because material functions are you know one of the backbones of creating shaders and all that good stuff in Unreal engine so let's dive in the first thing that we're going to do is we are going to grab a right click in in our little window thinger we're going to go to material and click material function。

😊。

![](img/351c923650fc1121ce1f89cd43d2287d_1.png)

🎼We're just going to name this matfunctionked tutorial and we can click on this so we are greeted with basically your regular old material graph however the output is completely different to you know what we usually expect Now what a material function is is a little piece of code or math or whatever you want to call it within a material that gets collapsed into its own little node with inputs and outputs and can be used inside a regular material graph so for example if we had an input。

🎼And this input was a， let's just say its vector 3 and what we're going to do is we're going to add one and divide by two。

😡，🎼And then feed it into our output Now one thing that you'll want to do if you're going to be using this quite regularly is click this expose to library button。

😡。

![](img/351c923650fc1121ce1f89cd43d2287d_3.png)

🎼Bam we save now if we create just a new material， we look in here。

 we right click and we search map Funt tutorial you'll see that we have this fancy little node and if we double click it we're going see okay this is what it's doing so we could have a texture maybe like a normal map and we want to debug what this normal map looks like for some reason so we want to add one divide by two and now we can see our normal map which without our little function would look like this。

🎼Now the other thing about these functions is you can just use them multiple times in a material I'm not really sure if there's any cost saving to using a material function versus just repeating the code you know multiple times however the nice thing about using material functions is that if you you know let's say we were using this thing like you know in a bunch of different places for a bunch of different reasons and you know blah。

 blah blah， something something something and then we realized oh wait the math that I'm using for all of these functions is you know is wrong or needs to be changed if we go into one of them and you know maybe we wanted to maybe like there's some weird stuff about I don't know color space or something that I'm forgetting about so maybe it's like you know something like that now that we've saved that it will be reflected in all of these material functions whereas if we were just you know using a piece of。

🎼Math or a complex function or something and we had it in you know three different places in the one material and or different places in other materials then we' just have to we'd have to go back we'd have to gut all of our materials that we're using this piece of math and it would take a lot of time Now one example somewhere that this is actually saved my hide is in a plugin that I'm working on at the moment I'm doing a lot of shape drawing within within a material that's getting drawn to a render target blah。

 bh blah blah， blah and since I'm drawing these big arrays of shapes what has happened is that I've wanted to add you an extra parameter or an extra you know input or change how you know some of the math works inside these functions and I haven't had to go and get all this code and delete it and copy and paste the code again and blah。

 blah， blah blah， blah。🎼It's just a matter of changing you know if I wanted this to not be one minus we do that then that will be happening in every one of these you know instances of the function now that brings me to another point which is nested functions so for example I'm drawing a a wind simulation and we're drawing these capsules and spheres and blah blah。

 blah blah blah these are a material function but inside the material function there's another material function or multiple material function and so on so on so that's just another really useful way to use material functions one more thing that's quickly worth mentioning while I'm editing this all of the parameters inside a material function you'll be able to see them in you know a material instance and whatnot so they do actually need a unique name and if you are using the same。



![](img/351c923650fc1121ce1f89cd43d2287d_5.png)

🎼function multiple times in the same material If you set one of those parameters it will be getting set inside all of those material functions in that one material now another really handy use for material functions is to create consistent kind of effects throughout your your well so for example I have a wind global which is just like a wind effect thingo and I'm just going grab the debug output we're going to chuck it into the base color and let's just grab some shapes we're going get a big cube cube here and a cube here I'm going tilt it around and I don't know a circle a 3D circle here a cubic circle and if we chuck this material instance onto these and to further the example let's just create a new material so completely different material but you know let's just。



![](img/351c923650fc1121ce1f89cd43d2287d_7.png)

🎼I don't know， invert this output。🎼So that the colors are around the other way and we'll put that on I don't know one of these they will duplicate it or something so this is a pretty silly example but you can see that all of the wind lines are lining up between all of these different objects and all of these different shades and that's because they are all executing the same code albeit independently so this function isn't getting processed somewhere and transmitting all of its data to everything else they're just all coincidentally using the same math to you know do the same effect now obviously if you have input parameters and they're different between thingOs that might change it and that kind of brings us to another example which is using like a material function as like a color palette in a way so we could have multiple outputs so function output function output blah。

 blah， blah。🎼Let's just call this grass color and this could be dirt color and this could be stone color or det color apparently de tone color so we can say grass is green and dirt is brown and stone is gray grayish gray gray blue right now if we go to our our material let's grab our matte functorial thingo you can ignore the input for now I could have remove the input but let's just say okay this is our grass thing now we've got the grass color or we could say this is a stone material blah blah blah so let's just say oh this is grass and maybe this one is dirt and for example maybe we I don't know have a different material that has like a slope blend so we're just going grab the vertex normal we're going mask in B and we're just going use that in。



![](img/351c923650fc1121ce1f89cd43d2287d_9.png)

🎼allerp and maybe we're going to alert between the grass color and the stone color so now we've got three completely independent materials none of them are derived from the other however they're all referencing the same material function so if in the material function we decide you know I want to change the color of you know the default grass that I'm using for everything to you know like a kind of autumn color then you know we can just switch it out in the pelleette and it's going to change everywhere else。

🎼Now one thing to keep in mind is that you can't change the values in a material function at runtime so I can't say oh I want to change you know the grass color in this function to green when it know is spring or something that would be something that you need to do with a material parameter collection which I do have a video about however you can funnel your material parameter collection value through this material function so we could say okaylah blah blah blah。

 blah you know we've got our current grass color and put that into there and bam this is actually fog color but you get the point and that way we could change you know the color of the grass at runtime and that would just save you you know having to get collection parameter collection select the collection select。

😡，🎼grass color blah， blah， blah blah， blah you just kind of have it all in this nice little spot Now the other thing that is handy about kind of using this this kind of palette method is if we wanted to say okay well our grass is now going be using like a kind of worldspace texture so we'll go world position X Y divided by I don't know 200 we're going to 500 we're going get a texture just a random cloud noise or a pear and noise or you know whatever suits your fancy we're going get this one we're going to add a bit of contrast and then we're going to use that in a lurp between this color and this color and then put that into the a grass output so if we have a look。

🎼Now you can see that the grass is now using this kind of world space nonsense even when you know it's being used in another material which is doing its own kind of blend and whatnot and this is also you know consistent in like the actual tiling of it so anything that is now sampling the the grass color from the material function is always going to line up you know texture wise so you can see that like this bit of the noise is。

😡，🎼Always。🎼In line etc， etc even if it is a different material so you could be doing this independently in all of your material so you know we could grab this and say okay well this we're gonna do you know alertp now with the green and the thing and then you know when we've got the one with the with the kind of slope blending going on we'd have to do that same thing and blah。

 bh blah blah bla， but then if we wanted to go back and change it and be like oh actually you know I feel like these patches of color too small while then you'd have to go through every single material and or you know landscape layer that was using or it was kind of relying on just having the same magic numbers to like look nice I forget where I was going with this sentence so I think you got the point material functions they can be very handy for getting consistent results between completely different materials Now it's probably worth telling you guys about some of the the common I don't know errors。

🎼You'll run into when you're using material functions and also what all of the kind of inputs outputs blah。

 blah， blah mean so input is function input but if you just search input it'll come up you can only have one of these actual red input nodes per name so if this was the input and this was also input then it will get angry it'll saylah。

 blah blah blah it has to be unique so you know if you wanted to use this in multiple places could just draw big lots of big noodles you could also use the new named reroute feature and be like oh this is the input so this is just like a local variable if you've ever done programming so this bam input and then recall our named rero node and then that can go there and it can also go here and it can also go there the other thing is the function output I don't know why tangent output。

🎼Comes up first but function output is what you are looking for again this has a name so we'll call it I don't know out I always give my you know functions like a debug color out so like if I'm doing like a wind function or like you know water waves and that kind of stuff I'll always just chuck in a debug color out and you know remap all of the things to something that's within the0 to one range just so we can kind of see what's going on now these outputs don't have a type they are wild cards However the inputs do have types so you've got scalr vector 2 vector 3 vector 4 vector texture 2D texture cube blah blah blah boolean material they do have to be set however I think if you've got like a vector 3 input and you plug。

🎼In a scalar value， the scalar value will just automatically use up all three channels kind of like when you add a scalar value to a vector it just adds it to all three of the of the float in the vector Now next is the the preview pin on the input as well as the there's a button here use preview value as default so if we had you know this then doing that but we hadn't plugged anything into it into the into the input。

😡。

![](img/351c923650fc1121ce1f89cd43d2287d_11.png)

🎼Then it will throw an error because it's missing a function input so you know there's nothing going in here。

 it doesn't know what to do it's gonna throw an error you could solve this by just putting in you know a value or what we can do is going to here there's a preview value constant here that we you know we can set we want this to be red and if we click the use preview value as default and we go into here and we get rid of that then it's going output the red meaning it doesn't need an input and the other thing we can do is actually you know do stuff outside of the thing so maybe we want the preview to be you know like a text coordinate blah blah blah rather than just constants and then when we plug。



![](img/351c923650fc1121ce1f89cd43d2287d_13.png)

![](img/351c923650fc1121ce1f89cd43d2287d_14.png)

🎼That in and we go to here nothing's plugged in there but we still get our preview you know whatever it was so sometimes it can be good to like you know do a texture as the preview but yeah I mean it can be really handy to not tick the use preview so that you know whoever is using the function probably you is like forced to put something in there and it'll bring to attention when it doesn't doesn't work right one final thing before we wrap up the video is that you've probably seen these blue nodes a lot before we've talked about some of them on the channel before like you know heightLp and the thing about these is that you can actually dig into them so we can actually look at what is a heightLp doing well it's getting the height texture subtracting one it getting the input transition phase multiplied by two adds them together contrast that gives us the heightLp so you could even make you know your own kind of light versions of these。

🎼I know personally for a heightLp I only ever use this output and I don't actually do like the you know A and B and get the results I only ever do transition phase height texture contrast Al and then you do my stuff over here so if you've ever wondered what you know some nodes are doing under the hood and they are blue it means they are a material function and you can just look inside and see what absolute monsters there are in this engine this one just makes me sad I I hate the default grasswin no offense no offense to any simple grasswin enjoyers you know the simple grass wind dance。

🎼Clasic all right that's gonna wrap it up for this video I hope that you learn something about material functions how useful they can be I'm not usually like a big proponent of you know functions and I like to have everything just out in the open and I love all my little spaghetti lines but when it comes to math that you're gonna be reusing a lot and in a lot of different places it can really help to have a material function so that if you need to make a change to I wanted this to be like 0。

9 instead of 1。1 you just have to do in one place and then it will automatically be changed in every single material that was using that piece of math within the function so thanks for watching I hope you join us next time to learn more about the materials and the particles animation the thing with the stuff and the sch Thank you very much to all of the patrons who support over at the Patreon page if you do want to support monetarily you can do so for as little as $1 per month but with that。

😊，We say goodbye。Goodbye。

![](img/351c923650fc1121ce1f89cd43d2287d_16.png)