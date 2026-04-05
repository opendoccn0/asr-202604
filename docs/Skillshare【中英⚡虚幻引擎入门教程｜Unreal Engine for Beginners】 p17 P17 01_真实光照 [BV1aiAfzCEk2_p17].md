# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p17 P17 01_真实光照 [BV1aiAfzCEk2_p17]

Oh， hi， I was just calibrating the engine。 You know， it' was telling it that this here is the mesh。

 that this right here is the shape that we created with the emission material onto it and。😊。

Here's the actual light。 All right， we get the point。

I went ahead and just put my entire interior scene full with lights as you can see。

 I've done nothing else than just doing that。 Let me just set that real quick to unlit so that you can better see what's going on in here。

 So here are all of my fixtures。 actually you don't always need to work with fixtures。 Of course。

 definitely in places like these here， you can just have your lights stand there because if you're making shots like this。

 you don't really see the fixtures。 So keep that in mind as well。 always think about optimization。

 the less objects that you need the less lights that you actually need to use the better turn net light。

 let me just set that back to lit because we are running into a couple of problems。

 even though it's starting to look better， it's still not looking great。

 And that's because it's missing fine detail。 So locate the custom atmosphere blueprints that we created in the beginning of this class。

 and we're gonna go over to the exponential height fog right here。

 there are a couple of settings in here that we can change to give a drastic different look to our interior scene。

 We know what most of these。😊，I think already do。 like the fog density just simply adds more fog。

 Let me just set that to something like 10 to really give you an idea what that does。

 But this doesn't really make it better。 So let's have a look at some other options。

 I'm going scroll down。And I should somewhere find this option right here。

The immissive and theextinction scale。 Let's start off with the extinction scale。

 So this option right here is going to make sure that the lights are going to interact more with the fog in the atmosphere。

 So by increasing that， you instantly see here that we are just getting much more illumination across the entire room just by increasing that value。

 And you can also see here that the lights are getting these strokes。

 as they interact more with those fog particles。 And this already looks a whole lot better。

 let me just remove all of the widgets or the billboards by hitting the G on the keyboards to get a better view。

😊，Let me just reset that value again and set it back to something like 10。

 just see the before and after how much better that is。

 And definitely for a scene like this like this old saloon。

 this fog really helps maybe this is a little bit too much set that to like something like 6 or 7。

 There you go， much better。 Keep it subtle。 And then the next option is themissive color。

 click on that to change the color of the fog。 Now I would never really go and really change the color like this。

 because that would really make it let's say artistic。 what I would do is really keep this simple。

 So I'm just going to keep my color white， maybe like a tiny bit of orange in there。

 but not too much and really bring down here the brightness to all the way on the bottom。

 And then maybe like a tiny bit up not too much。 This is just going to brighten up your scene a little bit more。

 definitely if you think that it's way too dark， this is a great way to just make the exposure in general and those shadow parts just a bit more clear。

😊，Okay， mean again， let's have a look at the before and the after。 I'm going to reset that value。

 This is the before control Z to undo my action。 This is the after。

 So that's up to you as how bright you want to make your scene。

 But these two settings from within the exponential height fog are super important for interiors。

 If we take a look at the shadows like here with a chair in a table， these shadows are pretty hard。

 The same thing with the stairs over here as well。 and at my bar too。

 basically any shadow is very hard。 So we want to soften those shadows。 How do we do that。 Well。

 for starters， let's select all of the lights in the scene。

 I'm going to go here into my outliner and simply search for lights。

 which is going to bring up my folder lights。 And of course， in there show all of the lights。

 And to be even more specific， I'm going to search for spotlight。

 So I can very easily like select all of my spotlight individually。😊，There we go。

Make sure that I have all of them selected。 I cannot make changes to all of these lights at the same time because these are the same as。

 They are old spotlight。 So they have all the same properties。

 We're gonna look here in the details panel for source radius and it should be right here。

 This is going to make sure to get more softer shadows。

 And let me just zoom in a bit more for example， here on my staircase。

 And if you don't want to see all the cones here in your scene that ising you just press G on your keyboard。

 we still have all of our lights selected。 we just don't see the wire frames。

 the billboards and everything。 So might be better to work with let me just increase the source radius to something like around 30 and see what that does there we go。

 We can now see that we get way more natural softer shadows。

 And this is occurring everywhere since weve got all the lights selected the table is also looking a whole lot better and as well here at the bar。

 you don't want your shadows to be too soft because after all we're still working with spotlights and nut anddirect lighting but this is starting to look a whole。

😊，Better and when we think about soft shadows， let's have a look at the sunlight coming through the window。

 These shadows still look pretty hard。 Now， this is a sunlight doesn't have a source radius so there's a different option in there to also get soft shadows。

 Let me just undo my search here on top。 and I'm going to go back to my custom atmosphere and' select my sunlight。

 which is a directional light。 So instead of source radius， we're now going look 40 source angle。

 it's a minor detail。 but it is a difference。😊，Alright， let me just increase that to， I don't know。

 like 30， perhaps again。 There we go。 This is maybe too soft。 Let me just set that to the 10。

 All right， this is starting to look better。 You can see now how much of a difference this is doing to my scene。

 definitely with all of this fog and everything with the low sunlight。

 we shouldn't have these hard shadows。 this is making much more sense。

 And we can even choose the angle of the soft lighting。

 And this is really going to have an impact here on reflections like the chair and everything。

 Here's that option underneath the source angle we can find source soft angles。

 Let me just increase that to something like 10 or something。

 You can see here what that does here to the reflection of the chair。 It's much less heart。

 it's much softer now。 So these two settings are definitely something to play around with in your sunlight。

 The source angle and the source soft angle。 All right and that is almost it actually。

 you can see how much better the scene is looking right now which is these minor settings Now the last thing in terms of look that I want to talk about and that is more in terms of the color of the light。

😊，What I always like to do is to work with color contrasts or a difference and color。

 As you can see here， we have three different colors going on in my scene。

 even though we have this overall warm tone。 is does not per se have to do something with unreal engine。

 but just with cinematography in general。 Now what I've done basically is creating three different layers of lighting。

 We have the warm lights here on top， which you can see here。

 these illuminate the room in this interior。 and then we've got this balcony here on top。

 and have worked a little bit more colder lights。 I actually used the color temperature Let me just have a look at what exactly that I worked with if I select this one here。

 look for temperature， you can see that I said these at 3800 while these here in a normal room are set to 2800 which is a lot warmer。

 And that way we're getting some sort of a contrast with the foregrounds and the backgrounds and to break that even more you can also work with practical lights。

 practical lights are lights that are visible in your scene such as this。😊。

Standing lights right here And what I did with that light was actually set to the color temperature even warmer。

 set that to 2300。 And that way we're creating even more contrast between the global lights。

 the balcony lights in this practical light right here And to tip it off we have this separate room here in the back。

 which actually doesn't have to do anything with the normal interior。

 the saloon itself like this here is a corridor in the back。

 this could be like a filthy storage room or something。

 So we have this ugly fluorescent light set up there， which we created in the previous lesson。

 I made that green。 that filthy fluorescent lighting color and that is giving me this color contrast over my entire scene。

 which is really great。 if all the colors of the lighting would be the same then the scene would be pretty flat。

 Now do make sure not to mix too much colors with each other。

 You don't want to mix pink and blue and orange and red whatever together that is just going to make it a clown show choose a particular look like in my。

😊。

![](img/cc749a2e7dd0cb3dfed17ec63b336e4c_1.png)

That warm look and try to work with that work with colder and warmer light to retain that same look and feel。

 Allright， so that is it for lighting。 that should give you a great looking scene Now let's talk about。

 So two problems in the scene which need to be fixed The first one here is you can see some of these lights have actually these red crosses through them we need to fix that and I'll talk about that in a moment but first let's have look at a second problem that we have and that is this wall。

 you can kind of see the green lighting coming through and that is because this wall right here is a geometry and not a mesh。

 the same problem that we had with a studio in general where the sunlight was casting its light through walls of the studio because it was a geometry and not a mesh。

 So also for this back wall here I'm going to select that's right here upper wall back let me just delete my search and the details panel and locate the create static mesh option right here click on that。

😊。

![](img/cc749a2e7dd0cb3dfed17ec63b336e4c_3.png)

This name is good。 hit create static mesh。 And you will now see that the light here is kind of like fading away。

 It's not coming true anymore。 and that is good。 You don't per se you have to transform every geometry into a static mesh。

 But if you are running into problems like these， then you do have to。

 So go around in yourre scene and see if there are any light leak somewhere and fix that by creating static meshes。

 Allright， so the second problem are these red crosses。 Now。

 in order to start with explaining what's exactly going on in here。

 I have to explain lumen a little bit。Essential， lumen is the new thing with an unreal engine 5。

 This is making sure that we get real time reflections， which was not possible before。

 let me just showcase that better to you guys。 I'm going to create a new shape right here just a cube is fine。

 plays that into my scene。 There it is。😊，We just bring that to the front there we go。

 and I'm going to kind of like shape this as a bounce board。

 which we could use in the real world or something。To rotate that a little bit， there we go。

So if we now bounce light into this shape right here， it will also be reflected onto my metahu。

 And let's do that。 I'm going to take like a spotlight。Bring that into my seam。 There we go。

 I'm going to rotate that so that it points against this bound board。

 I'm going to make that cone a little bit smaller。To get this hard lighting， there we go。

 It's being cast onto that bound board。 So as you can see。

 the light is not interfering with the metahuman itself。

 It is casting its light only on the bound boards。 Now， let's increase the intensity of that light。

 Where is that control right here。 you set that to something like 50。 There we go。

 And you can see here what that does to my metahuman。

 We you set that even higher to 100 or something。😊，There you go。

 You can start to see how my metahuman is starting to light up more and more。

 And that is coming off from the reflection of this bounce board， which is really cool。 So yes。

 in essence， that does mean that we can actually use unrealal engine just like you would light out a scene in the real world。

 you can use bounce boards。 sounds really cool and all， but lumen also has its own problems。

 Let me just set that even higher here。 I don't know， something like 500 to really make it pop。

 you can literally start to see my metahuman kind of like flicker around a little bit。 Well。

 this right here， what you're seeing， what it's occurring is lumen。 Lumen is very nice on paper。

 but in reality， it still comes with many bugs ands with many artifacts。

 definitely things like hair still has a lot of trouble to catching up these reflections to make all those calculations。

 so now that we understand that let me just delete this spotlight right here and the bound board。😊。

Now we understand that what's going on with lumen， we know what's going on in the entire scene right here because every single light right here is doing that in real time it's changing the reflections。

 So if I take one of these lights and move it around to a different position It's going to calculate in real time what needs to happen with those reflections that is the power of lumen but at the same time it also has its limitations at a certain point unreal will say like hey these are way too many reflections happening right now and I have trouble to calculate this precisely and also you're going to notice that performance in unrealreel is going to drop tremendously。

 And so there's this rule inside andre engine that says hey you cannot mix more than three lights together Now you might think like I'm not mixing any lights mean they're all separately standing here。

 Well let's select all of the lights let's see how much they're actually interfering with each other。

 We can actually hear and the lights folder I can actually right click on it go over to select and。😊。

Say all descendants。 There we go。 So we'll make a selection of all the meshes inside of that folder。

 Let's have a look at all the cones。 Well， as you can see。

 these lights are interfering with each other。 The cones here are overlapping and that is giving us that problem when there are more than three lights overlapping with each other Unable say like hey。

 there's a problem with this light and it will just add this red cross through the light saying theres a problem with this one。

 does that mean that you have to fix this。 Well， no。

 you can ignore that error if you want to without having to worry。

 It's just that the reflection calculations will not be as precise。

 but is that something that the human eye can see。 I mean， if I press geometryomic keyboard。

 do you see that my lighting reflections are not precise。 I mean， I for sure can't see it。

 So in my case， I could ignore that issue。 But the second problem is performance。 mean。

 my computer still runs it pretty good。 But once we're going to start adding more and more and more lights in here。

😊，Performance will start to drop tremendously Now， there are two ways to fix this problem。

 One is by changing the radius or the cones of these lights。

 because we don't want them to interfere with each other。 for instance。

 if I select any of these lights here， you can see that they have these cones like where the lighting is going to be cast to and you want to make sure that one of these cones is not interfering with a second light。

 this one you can see that these two here are overlapping。

 So we could go ahead and change the inner cone angle or the outer cone angle set that to 30 or something and this way they are not interfering with each other。

 Well， actually they still are if you are going to take a look below the floor， they still will。

 even if your floor is blocking light unreal is going to take a look at the cone itself and if that cone is going through with your floor well then they are still interacting in some sort of way。

 So also we want to decrease the length of that cone。

 which we can do from the option called atunation radius， maybe set that to 500。

Or something there we go。 So now they are not coming true or at least they not interfering with each other anymore。

 So that is one way of fixing it。 I mean， the problem is not really fixed because we have so many other lights in this scene。

 They're just all colliding with each other So I have to change the cone of every single light so that they don't interfere with each other。

 But then again do we really want that because that is also going to change the look of our lighting。

 This is not an ideal solution。 You can see here and I'm losing the light on my floor。

 So I'm just gonna hit control Z to undo my actions。 I don't want to do that。 I have my light。

 I like it。 I just want to fix these red crosses。 Well we could also kind of disable lumen in a way。

 not really disable it， but just say to Lumen hey， do your job。

 but just don't do it in real time because after all， that's the problem the real time issue。

 So what I'm gonna to do is select all of my lights。 So I'm going to perhaps search again for light。

 that's always easy。And look for all the lights in here to select them。 There we go。

 We have now selected all of them and we can make changes to them all at once。

 You can find here an option in the details panel called mobility we have three options。

 stationary and movable It's currently set to stationary that means that the lights or these as by the way。

 we have this option with meshes as well with almost everything that these meshes or actors are fixed。

 they are stationary。 they are set to one position and they will stay there but they have the ability to change in properties like the intensity can change during a scene or perhaps the color or the light。

 anything like that that still affect lumen in a way that it needs to make changes in real time。

 Now the third option here movable is the same as stationary lights can be brighter or dimmer during a scene or change color but also move in position So that means that this lights can perhaps like swing around or suddenly stand on a different spot again。

😊，hass to calculate these reflections in real time in order for that lights to do all of that。

 So then there is the last option or actually the first option。 and that is static。

 I'm gonna click on it and instantly you can see all of these red crosses disappear。

 What we're saying now is hey， this light is static It's on a fixed position。

 but also it's intensity its color， none of the properties will change during my scene。

 And so that means that lumen does not have to make any realtime calculations anymore。

 Now you will see an error here on the top right top left saying that the lighting needs to be rebuilt。

 Basically what I real is asking now is hey， can I make my calculations for the static lights to get really good reflections and everything and just keep that in my memory without having to change it afterwards in real time。

 Well let's do that head over to the built menu on top And from there select either built all levels which is going to build everything like the materials and everything and all。

😊，s going to take long。 we only need to build the lighting actually because that is what unreal is asking us to do So let's click on that which is going to build lighting。

 this can take a little time so let's just wait for that in the meantime let me answer a question that probably pops into your mind right now and that is why should we then ever use stationary or the movable option well we've seen previously that we can go into the simulation mode if you want something like a flickering light in the background which can be created using blueprints or you want a light to actually move around in that simulation mode then you need to set it to either stationary or to movable sometimes you want that like perhaps thats corridor lighting thats green fluorescent light that I have in a back maybe I want to flick that because it's a broken light of course I'm not going to set all of my lights to stationary then but only that specific light that means that only needs to calculate its reflections for one light and all of them and we know that we can interfere treat lights maximum with each other and there we go the lighting has been built everything is looking fine。

But again， guys， don't worry too much about that Red Cross。

 I just explained it because the first time that I saw it I was also getting crazy trying to look for an answer。

 but actually， you don't have to worry about it as long as you don't see any flickering or any weird artifacts or anything like that。

 You don't actually need to set them to static and build the lights。 All guys， thank you for what。

Hello。Oh， hey， bias。The Meltown， no， no， no， that was Josh。I had nothing to do with the meltdown。

 That was Josh。 Yeah， from Unrelening 4， you know， you know， Josh， yeah， okay。卖。

Thanks for watching guys。See you in the next lesson。

