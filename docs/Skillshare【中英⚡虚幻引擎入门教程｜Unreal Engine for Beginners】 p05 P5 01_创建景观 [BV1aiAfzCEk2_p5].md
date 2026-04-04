# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p05 P5 01_创建景观 [BV1aiAfzCEk2_p5]

Okay， it is time to create that landscape that we've been talking about。

 So let's hop back into Unreal Engine。 I mean， the software， not the actual engine， of course。

 And I'm going to start here within my content browser。

 Let's first kind of like clean this up a little bit because we've got some things going on in here。

 So I'm going to right click and simply say here on top new folder。😊，Let's give that a name。

 call it levels。And I'm going to drag in here all of my levels here that I've created prior。

 And as you drag it into a new folder， it'll ask you to move it there to copy it there。

 we're just going to move it all in there。 Yes， I want to do that。

 know and as we're making these changes here inside Unre Engine when I go back here to my desktop。

 you will actually see in my project folder content that you can find here a folder called levels and in there。

 you can see the levels that I've just dragged in there。 So those two were always in sync。 Alright。

 let's create new level right now and call that one lesson5。



![](img/d143549190734394c44c810b1bc6eb5a_1.png)

I'm going to open it up。Yes， save everything。 And as we know， this is now an empty level。

 but we can drag in our blueprint in here to bring back the atmosphere and the sunlight and all。

 there we go。 we can change the sun with control L to reposition that Look at it Now to create a landscape。

 we actually have to change our interface a little bit change the mode。

 and we can find that option back here on top select mode from that dropdown menu。

 we are currently in the select mode， which is the normal interface to move around object to build a world。

 but we also have a landscape mode right here。 So we're going to click on that。

 And you can see that our interface is going to change a little bit。 we get a new panel on the left。

 but also we get this kind of like grid in our world。

 which is going to represent the landscape size that we're going to create And from that panel here on the left side。

 we can choose how big that landscape needs to be We've got a few presets here like we can make that a whole time bigger as you can see。

😊。

![](img/d143549190734394c44c810b1bc6eb5a_3.png)

![](img/d143549190734394c44c810b1bc6eb5a_4.png)

Or we can make a small landscape like that。 You can also just choose to fill up the entire world。

 but always keep in mind， guys， when you're doing that， that your level becomes much heavier。

 I think that is pretty obvious， the bigger the world the more objects you have in it。

 the heavier it becomes to working And as you' see before you can always change the scalability here on top to something to higher medium if your computer has trouble to render that all in real time。

 All right so from there we can then choose to create our world。

 but we have a second option and that is to import a world or a height map from a something that we've downloaded off from the internet and also show you guys how that works in a moment。

 But first， let's create our own world。 So once we've chosen the size。

 we can hit create and we get a flat landscape Now there isn't even a texture onto it and are just these cubes which show us that there is no texture onto it or actually material。

 we can now go ahead and use the scopeul tools here on top to。😊，Motain to create craters， rivers。

 It doesn't matter。 The normalul tool right here is the one that we see。 and if we click and hold。

 we can actually create mountains， as you can see。And if you hold down the shift key。

 we can bring down that mountain so we're going to create a crater。

 And this way you can kind of like sculpt something， create your own mountains。

 craters and what nuts。 You can also change the size of your brush。 obviously here on the bottom。

 we got brush size so we can bring that down to have like a smaller brush to create smaller mountains and such we also have a strength option right here。

 So if we increase that you'll see that we're going to create much bigger mountains much faster。

 And so this way we can just start sculpting， creating something that we like。

 usually what works really good is to have some kind of mountains here in the backgrounds。

 high mountains back here。 and some more smaller mountains。

 I'm just going to decrease that here in the front。

 that way to get more of a feeling that there is a larger distance and you can always kind of like go down and just kind of have a look at your landscape how it looks from down below。

 So maybe those mountains here in the back could even be bigger。 let me just increase my brush size。

😊，Little bit to do that。 There we go。 This is starting to look really good。

 So we are creating depth here， guys。 We' got a mountain here in the front， one right here。

 one there， one in the back。 So we have multiple layers of height， which is really good。 Now。

 we've got a few more options to make our mountains look a little bit better。

 Like we can smoothen them with the smooth tool right here。

 We get the same options like the brush size and to the strength of that brush。😊。

So this way we can kind of get rid of these heart edges， these hard peaks。

 just kind of like make things more smooth。 We also have stuff like erosion to give more of a natural feeling to these mountains So we can just kind of use that as well as well as hydro like if it range。

 It's also going to shape the mountains a little bit difference。

 So we can use that tool as well and just kind of like go over your landscape like this。

 And you can see here that we get more of an uneven surface as we go over it。

 So that is in a nutshell how to create mountains or a landscape。

 Try to experiment with it because it's nothing more than this。 just go through all of these buttons。

 see what they do。 We also have a ramp option right here。 So if we select that one。

 we can actually like draw more where we want to have a ramp。 Let's， for example。

 create one right here。 So we click and we can drag out where that ramp needs to be。

 We get two points So we can make one higher or lower。😊。

Let's say that we want to have a ramp right here as we created that。 we click here on at ramp。

 and it will actually sc a nice looking ramp for us。

 So maybe if you're creating a skate park or something you can use the ramp tool。

 So that is actually a whole lot of work to make your own landscape like this。

 you also need to be talented not only to technically know how to sc and such。

 but also you need to have an artistic mind and how landscapes and all work。

 So that is definitely not easy to do。 So then there is the second option which is used the most often and that is to work with hide maps maps are basically preset files that you can download off from the internet。

 if you look forap， you can find numerous of hyp maps on Google or on any other search engine。

 need to be purchased， but there are also many hypnas that are completely for free。

 So what'll do is go back to my select mode right here so that I can actually remove my landscape as you can see here it has been applied as a layer or as an actor inside andre。

 So I can just delete that to remove the landscape。😊，And start from scratch。

 I'll go back here to select moat and from there choose landscape。

 And what I have right here on my desktop is actually such a height map。

 And you can see that it's actually just a P and G file a photo an image file that can sits out of dark and bright areas。

 And this is a way to tell unreal engine what should be higher or what should be lower。

 The black areas are low areas。 and the whites are mountains。 these are higher。

 And of course we get all of these different gradients here in between。

 you can kind of see these stripes right here and that is gonna make sure that we get nice mountains。

 So yes， you could also just go into photosshop and create your own height map and see what that turns out to be in unreal engine。

 you can definitely experiment with that For now， I will actually place here this height map。

 let me just open up my unreal engine folder to make sure to go back into that content folder so that everything is kind of organized the right click in here say new。

Folder and coal that。 I't know， like assets or something。

 And let me just drag in my height map in there。 There we go。 All right。

 Let's go back to Unal engine。Right there And in my content drawer。

 I should find here the assets folder back and I don't see my heightmap in here。

 and that is because Un Engine needs to reload if we're going to move new items into the project folder。

 but it actually does de that。 you can see here a pop up that says a change to source content file has been deed。

 Would you like to import。 and we're gonna say yes。

 import it and you'll now see here in my assets folder that we have a heightmap And so we can go here now over to import from file from the landscape modes。

 and here we have to specify which file that needs to be used。

 And so we click here on a three dots locate that file into my content folder assets here it is heightmap and hit open and you can see here automatically now we get these mountains created from the heightmap。

 We can then just hit imports。And there we go。 Look at that guys。 We got a realistic mountain。

 as you can see this one here looks a whole lot better than even with skilled one or cells。

 definitely with the fog and everything， it's looking really good。 All right。

 we can now go back to the select modeats to move around。

 look around into our landscape which looks really good guys。 maybe the fog is a little bit too much。

 if that's the case we can always go into our blueprint here。

 select the exponential height fog property， it kind of bring down the density that we can see some more mountains Look at that。

 Allright， so we still don't have a texture onto our landscape。 How do we do that。 Well。

 we know that we can go over to our starter content right here because in there we can find a folder called materials and there should probably be something in here called grass。

 Here it is。 And like before we think that we can just kind of like drag it onto the landscape。

 unfortunately， that's not gonna to do anything And that is because materials need to be applied to。

😊。

![](img/d143549190734394c44c810b1bc6eb5a_6.png)

Differently to landscapes with the landscape here selected in the outlineer， we go to the properties。

 And just like any other mesh or model， a material is also a property from it so we can always change that from here。

 you can see here landscape material And if you open up the dropdown menu。

 we can actually see all of the materials which are already inside of my project which are all coming from that starter content so we can just go ahead and just search for grass and it will locate that grass material so we can just click on it。

 which will be applied now to the landscape look at that we got grass。

 we could also go back to our content drawer and just kind of look for a material that we like like the bricks here and just going to dock the content drawer for a moment which is gonna make it a little bit easier and I'm going to drag the bricks material onto the landscape material property like this is a second way of also applying a material of course this is kind of weird to have a brick landscape。

Unless someone really wanted to put effort into that。 but let's go back for grass。

 So let me just take that again。 It's right here。 just drag that onto the material。 And by the way。

 guys， let me just go ahead and create a shape real quick。 let's create a sphere。

 drag it into the scene。 This works the exact same way。

 we select that sphere head over to the details from it。

 we can also find again a material option for that as well。 I'm just have to look right here。

 So we could also change the material of that sphere。

 but also going into this option and just browsing through all the materials that we have such as this kind of brick wall thing like you don't have to always drag it to your actual mesh。

 right looking good。 I'm going to delete that because that was just a demonstration。

 Let's make this landscape a little bit more vibrant now with some foliage， some plans。

 but that is for the next lesson。😊。