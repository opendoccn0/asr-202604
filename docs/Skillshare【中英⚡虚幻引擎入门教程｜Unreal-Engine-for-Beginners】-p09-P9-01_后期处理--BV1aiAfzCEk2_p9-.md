# Skillshare【中英⚡虚幻引擎入门教程｜Unreal Engine for Beginners】 p09 P9 01_后期处理 [BV1aiAfzCEk2_p9]

Now， can I start this lesson by saying what an amazing job that you've been doing so far。

 Just think about it。 When you started this class， you do nothing about Unreal Engine 5。

 And now you are creating these beautiful landscapes， youre playing around with the sunlight。

 You're creating rock trees and everything and it looks so realistic。 So good job with that。

 Keep on going because I'm really proud of you And this lesson we're going to talk about post processing。

 Now， the way that I see it post processing is much broader than the post processing volume。

 which is just what element inside Unre， which we'll talk about soon post processingces to me is everything that creates a look inside Unreal engine。

 So we have created this landscape now， we've got these rocks and trees and everything。

 And we can give different looks to it。 And that's right called post processing。

 Now I've already seen some tricks with this when we created our atmosphere here Here's the blueprint with all of our atmosphere elements in there。

 and I'll just go over them one more time。 we have these sky atmosphere， which is。😊。

Actual atmosphere we've got the skylight， which is a reflection of the light bouncing back from the atmosphere。

 we've got the volumetric clouds， which are the actual clouds in the sky。

 we've got the exponential fog which is the fog we can see here and our scene and finally the directional light which is actually the sunlight。

 And we know that we can change settings from within the sky atmosphere kind of bring it up down change the scattering of the particles in the atmosphere and all and that can create a different looks。

 but there's one thing here in particular， which is really going to make a very big difference when creating out your scenes and that is the exponential height fog。

 this is definitely something that you should pay more attention to。

 I's gonna make a little bit more space here for my detailed span because we're going to work more in here with that selected So we already know that we can change like the density of the fog introducing more or less but something very important that you should always enable and that is volumet fog。

 I thought that we did enable that in the beginning of this。😊。

But apparently we did not or at least I forgot to， but you're going to see now that in this scene where we have all of these mountains and everything now。

 how much of a difference is going to do when we're going to enable volumetric fog。

 let's just have a look。Look at that guys。 What's happening now is this sunlight actually interacting with all of that fog。

 Without having is enabled， you could see the fog more as a 2D element。

 Well as we enable that the fog is now more treaty。

 actually volumet taking up to space in the landscape。

 So the sunlight is going to interact a whole lot more with that。

 And now we can really start to play around with the fog to give it a particular look。

 because apart from the density options that we have here on top to introduce more or less fog。

 we could also go ahead and change like the scattering。

 like the light scattering on the fog particles。 And that's going to give way different results as you can see right here。

 It's not that there is now less fog。 there is still the same amount of fog。

 but it's just scattering the lights differently。 We can even give a color to the fog。

 maybe there's some kind of a chemical poison in the sky。 Well。

 then we can give that some sort of a green color or something just look at that。

 Now it's time to close your windows。 or maybe it has more like a blue color。

 you can see here what that。😊，to your entirete looks really cool。

 So there you have different ways of giving a particular look to your scene。

 We also have the viewing distance， like how far can we look into the distance before the fog is actually going to take over here you can see beautifully how the color is also going to interact with that environment one last thing here is the directional and scattering from the exponential height fog very interesting setting because this is the first touch from your sunlight to the fog and we can change how that should behave's really interesting is that we can actually change the color of that so we can click on here it's set to black and we can make that little bit brighter for instance and perhaps like add some sort of like red color to it you can see here in a distance what that actually does This is the first touch of the sunlight here into the fog or maybe make that more blue or something you can really play around with that and see if you can create an interesting look like there is our chemical clouds not good for us but it is looking pretty cool And then。

In scattering expon， we can choose how far that first touch with the sunlight has to be or how far that chemical cloud should come really cool。

 So definitely play around with these settings。 for now。

 I'm just going to reset them back to default。 All right。

 Now let's have a look at the directional light or the actual sunlight。

 because there's something really interesting with that。 Let like to show you guys。

 I'm gonna bring my sunlight here behind the trees。 There we go。

 And what we could do now is create these god ray。 something that we all want to do。

 definitely if we are getting started with unreal engine。

 The first thing everyone does is just create God race。 know。

 that can be done here with the directional light selected。

 we can look for the light shaft bloom right here。 just enable that。 and there we go。

 we get light shafts。 and will' a a problem where the sunlight is flickering。

 So we can't really actually use that when we're looking directly into the sun。

 but just look at it if we are going to move the sun behind the trees。😊。

If we don't actually see the sun， but just the lights peeping through。

 we could actually use it and we can see these very nice godt rays here。

 which of course we can increase so we can just scale up the bloom， have more god race。

 change the threshold and there you can see now what that does to the tree looking really good and we're going to work with that as well when we're going to create our indoor scene。

 we'll have a window there and of course when the sun is coming through that window。

 we want to see these godt race right so those are the basic things that we can do with our outdoor lighting or atmosphere as I call it。

 let's have a look at a second way to do more postproces and I'm talking about color grading or adding some sort of visual effects in there。

 that can be done with the post processingcess volume which we can create from the top here head over to visual effects and from there to post processingces volume just click on it to add to your scene as you can see here the postprocesing volume is a box and we going be move inside of that box we can actually see what's happening So with that post processingces volume。

😊，Select it。 We go over to our details here and we can change a whole bunch of options。

 You can see here that we got bloom。 weve got exposure settings。

 Chmatic aberration and so much more also color ratingding options in here a lot of things that we can do to really give a certain look to our scene。

 And so let me just do something real quick here guys I'm gonna go over to bloom enable that and also increase the intensity of the bloom。

 So as I do that you can see here that my entire scene gets way more bloomomy。

 but if I'm going to move now out of this box， you'll see that the bloom is gone。

 So that bloom will only be applied now within that box which is often used for and games when you're walking from one level to another or something and the look has to change But for us we just want that postprocess to happen over the entire landscape。

 Well we don't have to fumble around with the scale we just have to look for one specific option in here that is here under the postprocess volume settings we can find infinite extent。

 you can， of course， also just use the search box on top and just look for infinite extent。😊。

And just enable that。 And now if you move outside of this box， that bloom effect is still present。

 So actually， we could go ahead and just ignore that box。 it's there， but we don't need to mind it。

 Allright， what else can we do apart from bloom。 We just reset that because it's starting to look really ugly this way。

 Well， we have exposure settings。 we could set this to automatic exposure right here。

 And this means that when we're going to look into the sky。

 you can see here that my exposure is changing is if we have I look down。

 it will get brighter again as my exposure is automatic adapting， we can also set that to manual。

 of course。Now， it's very dark。 and that's because we need to enable the compensation to set a certain exposure level like this。

 Maybe we want it to be a little bit dark like that。 But now it will stay fixed。

 So whenever I look up in the sky or look down， my exposure won't change。

 And bring it up a little bit more。

![](img/61c77cd2f991485f365ea7208cce70ce_1.png)

All right next up， we have something called chromatic aberration。

 Also really cool by enabling that and increasing the intensity。

 You can see here that we can add chromatic aberration。 Oftentimes when you want to use that。

 you of course use that very subtle just like a little bit of chromatic aberration to take the edge off and again making it look a little bit more realistic because after all every lens has some sort of chromatic aberration。

 Next up， we have some camera options， but I would suggest to set those in the camera itself。

 because once we're going to work with multiple cameras。

 maybe one should have like a wider opening aperture while the other might be more closed in that could be different if you're going to work with different cameras。

 Next up we've got lens flares which is something that we're going to set specifically for each camera because sometimes we want have a lot of flare。

 sometimes we don't want that a lot that is specific for each camera。

 See the postprocesing volume as something global something that you want to have across all of your different cameras your entire scene that could for example。

 be something more like color grads。 Let's check out that option right here such as。😊。

er like what kind of temperature do you want it to be。 We can set a certain wide balance。

 like make the entire scene more warmer。 Now it's Mexico。 and we can also bring that down。

 Now it's the North Po or something but we also have some other controls here。

 and just reset that back into global we can add more saturation for instance。

 if we bump this up or decrease the saturation make it more like an old movie or something like that。

 we can increase the contrast as well here we have that contrast option， make that more flat。

 So we can really give it a particular look which is really cool。

 we can also start color graing this if you go into the different tone such as the shadows midtones and to really make specific changes in those areas。

 we could even load in at as you can see right here So colorating I don't have any right now。

 but here's the option where you can just like load that in and it will be applied to your scene。

 or perhaps if you want to color correct your scene more like film。

 then you have that option here as well this here refer to the curves of。The slope。

 the toe and a shoulder， which is your S curve， or maybe you want to make some better letter with that。

 but that's also a different way to kind of color greatte your shot or your entire scene as you go through these options Let's scroll down even more because we've got some more interesting options here like Phil grain we could enable that and just increase the film grain let me just that up really there you can see it now there is film grain going on entirely over my scene these are settings that you want to have across all of your cameras set globally and you can even fine tune entirely how that grain look so that is really cool to have that option in there that is in a nutshell how the postprocessing volume works and you can give a certain look to your scene keep in mind that also things like your atmosphere。

 your， the sunlight and all can also help to create a specific look if you go through those settings So we've now already gone through most of the basics of unreal engine which is really cool Let's take it a step further now and go a little more advanced by creating an。

Indoor scene in the next lesson。 So we're going to stop working in our landscape。

 So if there's something lastly that you want to test out or try out。

 do it now before we're going to start with the next lesson and create an indoor scene and have a look at more of the advanced features as long as the engine can hold it。

