# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p16 P16 01_室内照明 [BV1aiAfzCEk2_p16]

Wow， we're already halfway through the class。 Did you realize that damn time flies when you're having fun and you are already doing an amazing job so far。

 Just think about it， you know how to create an awesome outdoor scene。

 and now an indoor scene like this saloon， how awesome is that。 But unfortunately。

 this saloon right here looks kind of ugly。 And that's because it's missing light。

 and that's what this lesson is all about。 Now before we're going to place any lights in the scene。

 we're gonna have to make sure that the sunlight from outside。

 It's not casting its light through my studio to indoor。

 And I've talked about that before we're gonna have to transform the geometry into a mesh in order to do that。

 So I have them right here into my outliner you can see the lower window。

 the upper window which are the cutouts for these two。

 and now we've got the main box or the studio itself。

 So we're just going to select all of these geometrymetries right here head into the detailed panel and right here。

 you should see the option。😊，To create a static mesh。

 So just click on that And we're gonna give that a name because we're actually going to create a 2D model from this。

 let's call that studio and hit create static mesh。 there we go。

 and you can see that the lights now are going out And that's because a mesh does not let light through but a geometry does there we go we learned something new。

 Now you might think Jo it was so easy to work in this environment while we still light took it all away Well no worries we can always go up here to the menu and instead of unlit we're gonna set it to unlit and now our environment looks even more ugly。

 But don't worry it's just a temporary solution so that we can work further。

 So let's start by creating our very first indoor light and I'm going to create one here underneath my bar this right here should be a nice spot to have a light right there So in my content browser I actually already went ahead and download something off from the quicksel megacans library。

 Im just look for static meshes and I should have。😊。



![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_1.png)

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_2.png)

you search for it， it light somewhere right here， there we go。

 so let's just drag that into the scene， there it is。Now， this here is just a static mesh。

 It does not emit any light。 It's just a model。 That's it。 If we look inside。

 you can also see that there's not really a light bolt in there。

 that's because we have to create that ourselves cells。

 But let's start by adding an actual light in this fixture。

 You can go here to the menu on top say at to the project and we're gonna go over to lights here we have a whole bunch of lights that we can work with But most of the time we're only going to work with these tree。

 which is the pointlight， the spotlight and the rectangle light Let's use this spotlight for this fixture right here and let's drag it into the scene on top here of the light。

 where is it wheres going widget it's kind of like going everywhere there it is。😊。

So let's bring that in place there we go as if it seems like it's coming out of this fixture like that。

 And you can kind of see the cone that is where the light is going to fall and it's going to cast its light right here in this environment。

 Now we can't really see anything right now and that is because we are in the unlit view mode So let's change this back now to lit since we actually do have a light right now and there we go we can see the lights being cast it here on the floor and everything on my bar and it sits here in this fixture。

 Now it's still pretty dark。 I can't really see much so let's add a postprocessing volume in here so that we can set a manual exposure。

 like maybe we should have done that earlier。 So let's quickly go here to add visual effects and postprocesed volume。

 drag that into the scene and the first thing that we want to do with this postprocessing volume is make sure that it covers the entire scene So under the unbound option or the infinite extent make sure to enable that we have seen this previously in this class and our outdoor scene。

😊。

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_4.png)

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_5.png)

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_6.png)

And so now we can go ahead and look for exposure somewhere。



![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_8.png)

Right here， we're going to set the metering mode to manual。And the exposure compensation。

 we're going to change that until we kind of like see something here。 Maybe set that to 20。

 There we go。 Okay， we can actually see something now。 that is good。 So this here is a start。

 We have our light。 This here is the arrow where it points to and we have to make sure that it really sticks here nicely in that light so it seems like it's coming out。

 and this is looking good。 we have a light that is casting lights。 So if you look from a distance。

 let me just turn my sun around because it's interfering with my light。 you know what。

 let's make it light there we go。 So this is working。 if I'm going to dislikelect the light。

 we can actually see that light beam coming out， which is， by the way。

 actually read it's with the exponential height fog which we have an our custom atmosphere blueprint。

 if we go over to the exponential height fog right here and play around with the density right here。

 the fog density。 we can introduce more or less of that cone。 if there's no fog。 if we set that to 0。

😊。

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_10.png)

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_11.png)

We， of course， don't have that cone and only the surfaces are being lit up。 but you know。

 that cone is nice， definitely in a saloon like this。 So let's just increase that There we go。

 press G on your keyboard to hide all these billboards or widgets and know from a distance。

 this looks okay。 This is good。 But if we go up close and we're actually going to look into the light。

 hey， we do see light coming out of this light fixture。 but we don't actually see a light bulb。

 So that doesn't make any sense。 Well， that light bulb is something that we have to create ourselves。

 Now in order to do that， we're gonna have to go back here to the add menu and we're going to look for shapes and simply add a sphere in here So let's drag that into the scene and that sphere is going to be way too big So let's decrease the size of that there we go and that is going to function as the light bulb let's also place it nice sphere here inside of the lamp always like ticks'm going back and forward。

 by the way， if it's too hard to see always disable lit and go back to unlit's kind like makes things easier。

😊。

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_13.png)

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_14.png)

Alright， this looks good。 This could be a light bulb。 let's go back to the lid mode。 There we go。

 And it's not really actually casting light。 It's just a sphere sitting there。

 mostly catching light instead of emitting light。 So that also doesn't look really good。

 Well that has to do with the material。 right now， if we select that sphere and go here into the details panel。

 you can see here that by default， a basic shape material has been applied。

 which is just a white color That's it。 But we're gonna have to give it a different material。

 a material that emits light。 Now unfortunately， there's no one click solution for that。

 we are actually gonna have to create our own material。 I don't be too scared。

 It's actually not that hard。 I'm going to disable here my filters and go back to my root folder。

 the content folder。 But here's our studio mesh for if we haven't seen that yet。 anyways。

 I'm going to right click in here。 or again， you can also go to the ads menu that's the same menu。

 And from there， I'm going to choose。😊。

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_16.png)

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_17.png)

Create a new material， and I'm going to name that my light。Material， there we go。

 We can already go ahead and apply that to the sphere by simply dragging it here into the materials option。

 There we go。 It's now been applied， but it still doesn't emit lights。

 That is because we have to change some things about this material。

 We can either double click right here to open it up or we can double click on a material itself in the content browser。

 There we go。 Now， don't get scared because yes， this here is a node。

 The kind of thing that I was talking about if you have to create a blueprint or a material。

 you're gonna have to work with notes， which is kind of like the coding system behind unrealreal engine。

 but the node structure that we're going to create right now is so easy that you don't need to fear and also it's a good introduction to notes actually just to get an understanding of how this could work。

 So we have to input something here into all these properties of the material。

 And you can see here that we have one option called amissive color。

 That is going to make sure that the material can give lights。 So we need to input something。



![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_19.png)

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_20.png)

Into the immissive color。 And that is going to be a color。 So let's right click。

 And that is going to reveal all of the different functions and elements that we can use to combine them together to create a node structure to get functionality。

 But in this case， we just need a color。 And that color node is actually called a constant。

 A constant actually means a value。 If we take the normal constant function right here。

 we can input one value， such as 10 or 20 or whatever。

 But we can also go for something like a tree vector constant。

 which is a thing that we are going to choose。 This allows us to input three values like R GB red。

 green， blue， and together create a color。 So with that note。

 we can simply double click on it to choose any color。 And we're is going to make it white。

 There we go。😊。

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_22.png)

Hits okay。 And now all we have to do is drag here the note into the immissive color。 And that's it。

 If you know， move this window a little bit down and save that material。

 you will instantly see the result， but a， better boom。 Our light bulb is giving light。 Now。

 you might think Jo its not giving enough light， I want more light out of my material。 Well。

 here's the thing。 Ma are not used to actually create light。 I mean， it emits light。

 and if we move it closer here to the to the lamp itself。 you can see that it actually emits light。

 but that is not how we should actually use it。 If you want something to actually give light。

 you use a light， such as a spotlight that we've previously created。 Allright， let's close here。

 this material window。 and let's organize things a little bit better here in the outlineer。

 So this right here is the actual lamp。 we enable and disable that you can see it disappear。

 And in there， we actually want to attach this sphere， which is。😊，That gives light。

 Let's drag that into the lamp。 There we go。 and also the spotlight This way。

 if we now just select lamp and move that around， you will see that everything moves with it。

 these three elements should always be attached to each other。

 It only gives you a better organization。 but again also better to move things around so we can now go ahead and actually make duplicateplications of this light。

 unfortunately， it could not make a duplication of the entire group。

 you actually have to select here。 all of these three layers and then alt drag to make a duplicate of all of them。

 So now we have two lights。 and that's simply what I'm going to do in my entire scene just add a whole bunch of light to give light to the scene。

 Now I want to show you guys one more thing And for that。

 I'm going to go back to my unlit view mode and maybe perhaps go here in the back。

 let's add some sort of a fluorescent light。 If I go back to my mega scans and then turn on my static mesh filter and look for lamp should have something in here there we go a fluorescent ceiling。

😊。

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_24.png)

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_25.png)

WNow， of course， we don't want to use a directional light in this case， because this thing is long。

 We need a rectangular light， and we've got that as well。 Go to the a menu and top。

 go to over to lights。 And from there， you'll find the rectangular light。 drag that into the scene。

 There it is。Now the rectangle or light we can rotate this， by the way。

 is going to emit light here from this inner rectangle and the outer rectangles are going to be its flax。

 just like a film light。 so we can go ahead， go into the settings of this light we can actually change the barn door angle here as you can see There we go。

 making it more focused。 We can also change the height。😊，And the width。

And what you want to do is make it kind of like match with the light fixture。

 So as we're putting this light here into this fixture。

 we want to make sure that its size is also matching with that fixture。

 So don't make it too big or too small， but make sure that it fits that it makes sense that maybe there are two fluorescent tubes in there emitting the lights。

 Here we go。 This is looking good， I guess。😊，And my barn doors are not the exact same size as you can see here。

 So maybe I want to close those as well。 there we go。

 It's always a matter of going back and forward and seeing how it looks。 All right。

 let's turn on the lit view mode again and see what it gives。 There we go。

 Plen of light we got right here。 Maybe I want to decrease my exposuresure a little bit from the post processing volume。

 Let me just look for exposure right here， set that to like 15 or something。 Okay， it looks better。



![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_27.png)

Al right， let's select that light again。 Let's scroll down。 We have some more options here。

 like the indirect lighting intensity。 and also the volumetric scattering intensity。

 These two options mean how much it's going to interact with the fox。

 that means that also you can set that individually per each light。

 You don't have to increase the global fog to get more of these cones。

 but you can also set that for every individual light by increasing here。

 the volumetric scattering and perhaps the intensity of that scattering。 mean just reset these two。

 And of course， we've got the normal intensity like how bright should the light be。

 we can change the color， maybe to something more orangey or to even be more precise instead of the light colored。

 you should also have like a temperature setting somewhere。 And let me just look for temperature。😊。



![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_29.png)

There we go。 So instead of a light color， we can also choose a light temperature。

 which resembles more like the real world。 should it be warm or should it be like very white。

 more bluish。 I mean， most of these settings really speak for themselves。 And I would to say。

 go through them and see what else that you can change to make them fit more into your scene。

 Allright， one last thing that we have to do。 And that is again。

 make sure that there is a flure tube in that light this time， not create a or don't create a sphere。

 but a cylinder。 So drag that into the scene。 That is a way too big cylinder。

 So let's decrease the size of that。 There we go。 Str it out。😊。



![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_31.png)

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_32.png)

Rotate it around and put it into the light fixture。



![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_34.png)

Again， set it to unlit， sometimes that's just easier to see what you're doing。



![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_36.png)

And I want to scale that a little bit more like that position。

 I see that we can actually insert three tubes in here。 That's interesting。 Alright， one。2 and three。

 they don't give light just yet。 Let's go back to lit mode。 So let's locate our material again。

 I'm going to deselect my filter。 go back to my content root folder。 Oh yeah。

 remove my search of lamp right here is my light material。

 And I can actually go ahead and select all three of these tubes and then apply the light material to the material option right here my details panel。

 there we go and better but boom， we get fluorescent tubes。

 And it's important make sure to attach these to that ceiling light this one right here there we go。

 me just collapse some of there we go。 So this is now my entire light。

 All these other actors are attached to my light fixture。 and this looks way more natural。

 If we look into the light that are actual fluorescent tubes and they are really cool。

 And I think this looks great。 If we now go out of this coier door and look through it from the saloon。

 We kind of have this whole way where we have some light。😊。



![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_38.png)

But I might want to make that a little bit more dirt。

 maybe give it more of a green tint or something I can just change that with the light color of course All right and that is how you can light out in interior。

 What I'm going to do next is just kind of place a bunch more lights in my scene and in the next lesson we're going to fine tune the look of my interior a bit more by working more with the post processingces volume as well as the f to really make my scene stand out and make it look cinematic。

😊。

![](img/ce8e809d1d9f3c9be1def9d8b7e69eb1_40.png)