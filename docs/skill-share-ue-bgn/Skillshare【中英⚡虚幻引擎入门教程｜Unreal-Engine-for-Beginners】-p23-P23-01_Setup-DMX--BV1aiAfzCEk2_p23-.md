# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p23 P23 01_Setup-DMX [BV1aiAfzCEk2_p23]

It seems like all of the systems in the engine are still running good。 That is great。

 So that means that we can continue with the next lesson， which is about DMmX。

 not only a raper from the 90s， but also a network to control lights。

 I'm gonna keep this lesson short because DMmX inside Un engine is super easy but also super complicated if you don't know anything about DMmx Dmx itself can be a whole different course。

 So if you have never worked to a Dmx before， don't feel bad for just skipping this lesson or just watch it by leading backwards。

 don't bother too much by storing into your brain， but who knows， maybe in the future。

 you are going to work with DMmX。 And then it's very useful to come back to this class and watch this lesson and you'll instantly know what I'm talking about。

 But in short， for those who don't know what DMmX is。 Well right here。

 I've got an iPad which is connected to my DMmX network。 and that allows me to control the lights。

 for instance， if I move this slider here up and down， you can see that it gets darker。

 I also have a few presets。😊，Like I can make it like dark like this I can make it more like red when there's an error in my engine or I can make it green when that error is fixed。

 So those are all things that I can do with DMmX I can also anate certain scenes。

 make them fade from one to another even control moving lights that have a pan or a tilt or something to make them rotate around I mean we've all seen that when going to a concert。

 All right that was a simple part now comes the hard part where we are going to connect the channels and universes into Un engine。

 First thing first， we're gonna go up to the menu settings plugins we've been there before look for DMmX and this time we're gonna need the DMmX engine and when you enabled that automatically the DMmX protocol will also be enabled and you also want to enable the DMmX fixtures So these three are the plugins that we need once they are enabled restart the engine and come back into your project we can now go ahead right click into the content browser go over to DMmX。



![](img/9e818f872abce549cf44df5a9bb2fc71_1.png)

![](img/9e818f872abce549cf44df5a9bb2fc71_2.png)

Right there and choose DMX library and give that a name。 like for instance， DX library。 There we go。

 open that file up by just double clicking onto it。

 And right in here we can insert all of the lights that we have the real lights into Unal Engine。

 But first things first we're gonna have to make a few settings to the project settings。

 So click on this button right here， which is going bring you to the project settings。 by the way。

 this is the same window than if you would go over to settings here on top and then choose project settings。

 it's the same window， however， if you press here on that green button it's already gonna bring you to the right page from the left side。

 All right so what want to do here is set an input and an output。

 I'm going to click here on the plus for both the input and the outputs。

 But open that up these two indexes And from here you can select the protocol。

 So I am working with artnet。 But some of you might be working with SacN SN is more broadly used that's going to depend on what you have in your studio again。

 if you know。

![](img/9e818f872abce549cf44df5a9bb2fc71_4.png)

![](img/9e818f872abce549cf44df5a9bb2fc71_5.png)

![](img/9e818f872abce549cf44df5a9bb2fc71_6.png)

DX is this totally makes sense to you。 But I have artnet here in my studio。

 So I'm just gonna leave it at that。 Then the network interface。

 and you want to select your own computer's IP address。

 I have seen cases in which the Dx won to work if you select a local host one of these two I addresses which should also work for some reason it doesn't always do that。

 So just select your own computer's IP address， which is 100060 in my case。

 and I'm already going do the same thing for the output set that to 60 as well And the last important setting is the universe。

 And I know that some people might start from the universe0 unfortunately Un engine 5 does not use0 like if you change that to0 it won work will change itself back to one So keep that in mind if you have set your universe in your studio to 0。

 you want to change that to1 if you want to use that as inside Un engine mine is set to one。

 I'm going leave it at that as well as the output。 So everything has been set。

 This is the only thing that we have to do。 we can now。



![](img/9e818f872abce549cf44df5a9bb2fc71_8.png)

Close that window and you'll see these two settings here appear in the library settings tab。

 All right， we can go over to fixtures type。 This right here is where we are going to define all of our fixtures。

 just like in my iPad right here。 like here on the side， these are all of my lights。

 all of my fixtures。 if I tap on any of them， you will see that these sliders change。

 And that's because every light has different kind of settings like some of these might be RGB lights。

 So they have more control。 Some might be only like only have one color Some might have effects or something like that。

 So the more things a lights can do， the more sliders you have or better set。

 the more channels you have。 So here in and real we're going to click on new fixture type。

 And we can give that a name， for example， that's going to be here。 that's called that app future。😊。



![](img/9e818f872abce549cf44df5a9bb2fc71_10.png)

60s D。 that's actually the light that is standing right there that is illuminating right now。

 on the bottom， we then have to choose what kind of light that is like is that a static light or maybe it's a moving headlight like one of those lights which you can move around for those dancing shows and such or s or whatever。

 But it's just a static light， you're going to keep it simple for this lesson。

 Then the next column is going be to add a moat。 So just click on that And with the moat。

 we can span a channel。 So if you are running an RGB light。

 you're going need three channels at least。 So red green and blue。 But in this case。

 we're just going to work with the dimming function。

 which is just going to make the intensity bright or dark。 So in most cases。

 you can actually just leave that at auto And last thing we have to do is add the functions。

 So click on the add function button right here。 So for the first channel。

 what does it have to do well， it has to dim。 if you're going to add more functions in here it's going to add a second。

😊，And by having here the auto channels span active。

 It's just going to adapt itself to how many channels or functions that you are using。

 But for this example， let's delete here the second function as we don't need that。

 so it's been set to dimmer and that's basically older is to it。

 The last thing we have to do is go into the fixture patch on the right side all of my available channels on the left side we have to add the fixture to to fixture patch in which we can find the aperture 600 D light。

 which I've said before and by default might set itself to channel 1。

 but I'm going to look here in my iPad。 what channel it actually is actually you need to look at your light at which channel that has been set but for convenience。

 I'm going to look into my iPad and I can see that my dimming function here is set to channel 60。

 So I'm going to change that as well in here just drag that over to channel 60 where is it right there。

 and that is it we can go ahead and save that library and close that window。



![](img/9e818f872abce549cf44df5a9bb2fc71_12.png)

![](img/9e818f872abce549cf44df5a9bb2fc71_13.png)

Now，Right here on top， you'll find a new DMmm button。 And if you click on that。

 you can actually open up the channel monitor and by opening this window。

 you can see which channels are already active。 as you can see。

 I've got much more lights here going on in the studio。

 But if we are going to change this value here of the intensity like you should be able to see there we go 60。

 you can see it like change in value。 So that means that the reading of the artnet protocol here is working。

 Great， Allright， now， how can we control a lights in the scene。 Well。

 I'm just close here the monitor。 And we're going to add a new light into the scene because unfortunately。

 it doesn't work out of the box with normal lights。 We're going to make use of existing DmX lights。

 Now， where are they， Well， they are hidden within the engine folder structure。😊。

That should be somewhere right here behind me。But for convenience， let's look in content browser。

 I'm gonna click here on the settings button in my content browser。 And from there。

 I'm also going to enable to show engine content。 If I do that。

 you'll see that a new folder will pop up in here on the left sides the engine folder。

 something that we normally shouldn't very much about but in there sits also the plug folders。

 And again I'm going go to settings， and now we can also enable to show plug content。

 which is going to show you another folder within the engine folder。

 which is called plugins and we should find somewhere in here the DMmx folder right here。

 DMix fixtures content。 Let's expand that as well and right here we can find light fixtures And here we can find some blueprints。

 we have a moving headlights。 we have a moving matrix。 we got a moving mirror。 we got a static light。

 and that's actually the one that we are interested in， we have under static matrix。

 a static s and a wash light。 So whatever。😊。

![](img/9e818f872abce549cf44df5a9bb2fc71_15.png)

![](img/9e818f872abce549cf44df5a9bb2fc71_16.png)

That you're using。 You could just pick from here and drag that into your scene like that。

 So maybe here in a saloon， we are going to give a show where we have some cowboys。

 perhaps like singing， playing guitar， just， having a good time。

 So I want to have this spotlight right here。 perhaps on this chair。😊，Because， maybe。

The cowboy with is guitar is going to sit here in that chair。 So we have this nice light here set up。

 Allright， so with that light now into Albert outlineer， it is a blueprint。

 So that means all the functionality has already been written for us we don't have to do anything except for going into the details panel。

 locate the DMm library in which you either want to go back to your content browser up here and just kind like drag that Dmm library in there。

 or you can also locate here from that dropdown menu Dm library， the way that we have just created。

 All so the library has been loaded in。 the next thing we have to do is tell this light specific what light it is because we know that we can assign multiple lights into our D library it works just the same as the iPad app right。

 which is by the way luminre or like a Dmm control board in which you also need to set all of your fixtures in。

 So let's click on here and we should find our appperture 600 V in there。 like that's and That's it。

 seriously， that's it。 How can we see this is working now Well， we can do that by pressing。😊，Again。

 we have to go into simulation mode。 and we've talked about that before as well。 All right。

 And if everything went well， we can now take our iPads control the real lights right here。

 But at the same time， we can also control the virtual light in unreal engine。

 So let's change the value here。 Let's make it dark。

 Let's turn off that light look at that my light is and an unreal engine light is also how awesome is it to be a right now guys。

 All right let's pump up the light， make it super bright。 wow， that is bright。

 but also look at that in my sal how bright it isn't there。ow this is really cool guys。

 So if you know what theix is， you've already been working with that for years probably like a new world is going open for you right now it's as simple as that if you have RGB lights laying around if you have moving lights or anything like that you can also hook up your virtual lights to your net or does that mean we can also create fake lights。

 yes， of course you can of course create。😊，TheW lights on your iPad or on your laptop。

 whichever thing you're using to control your lights。

 and you're going to set it to do a channel that doesn't exist in your real studio。

 so you can just take lights， whatever you like。 Now they won't affect your real lights here in the studio but they will affect your lights in unreal real engine if you set the channels correctly So that is in a nutshell with DMmix is about And again。

 if you don't know what DMm is then this might be very complicated to you But if you do know what it is then you know instantly how to go further with this because it the exact same thing as you would do on your iPad or on your computer or whatever which you use to control your lights。

 And with this lesson we're already coming to the end of this class that's a shame Now there's one last lesson that I've left for you guys or let's say like a practical lesson and that is where we're going to bring everything that we've learned together into a final scene capture we're going to do live camera tracking and front of the green screen and at the same time。

 we're going to control。usingsing DMmX and all of that while recording that。

 putting it into a level sequence。 And then we're going to end this class by rendering it out as a movie。

 which is， of course， the whole reason why we're here。 So thank you so much for watching again。

 I'll see you in the next lesson。😊。