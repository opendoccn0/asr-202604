# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p40 P40 D-缓冲贴花改变了我的生活！ [BV1SwAPzEEHL_p40]

🎼Hello and welcome back to another video about decals this time we're going to be talking about the D buffer decals D buffer decals So the D buffer so the best way to think about it is like this so currently we have just the depth pass。

😡。

![](img/33f7438ce7b52bbd8ca0ff2e43d76ca4_1.png)

🎼This is basically just saying how far is something， you know？😡。

🎼From the camera now if we had our decal bounding boxes， you can imagine that in this pass。

 we just use some basic math using the the camera's position in worldspace。

 these boxes positions and scale in worldspace and then what we're left with is just a blank。😡。



![](img/33f7438ce7b52bbd8ca0ff2e43d76ca4_3.png)

🎼You know， a blank screen with only the details being shown。

 then what happens is that the materials actually read from that screen space buffer。😡。



![](img/33f7438ce7b52bbd8ca0ff2e43d76ca4_5.png)

🎼And that's how we end up with the decals on the materials so the materials don't know anything about you know the individual decals they're just reading from this sort of global pass so the main benefit of de buffer decals is that we can actually access that buffer in all of our materials so if we go de buffer texture。

😡，🎼And we just plug in just the alpha and we put that into a lup and we're going to lurp between。

 you know whatever the texture of our material is， that's going to be in zero and then in the B channel let's just put in you know a random color。

😡，🎼This can just be， I don't know， blue。🎼Like water， water is blue， you know。

 put that in the base color and hit compile。🎼I've got it around the wrong way my apologies now you can see at first it looks like just regular old decals you know。

 they're still red like we specified in the decal material itself， but if we turn off。

🎼Deal response to be none。🎼And then hit compile。🎼You can see that we're now specifying what decals do in the receiving material。

 so you can probably see where this is going， we can now use decals to drive you know。

 procedural damage effects and all that kind of stuff stuff that we would usually be using vertex paint for。

 except now we're not limited to the vertex density of。😡。

🎼Any given mesh it's almost like having pixel space or pixel detailed vertex paint， Okay。

 so our example is going to be this little piece of a house。😡。

🎼It's got some nice wood painted trimming it's got just some natural wood here and it's got like a sort of you know a plaster slash render right here So what we can do is we can set up some damage effects and that can be per you know kind of segment if you're confused about what I'm kind of doing here I'd recommend watching my reducing draw calls video as well as the switch node video and that will kind of get you caught up you know if you wanted to sort of replicate this thing so we can just say for the render or the plaster we can say you should turn into wall 01 so we're going to do alert lup between this and that like so。

🎼And we'll put that into here， then for our wood texture， we'll just use a， I don't know。

 just like moss， moss or grass is always just a good。🤢。

🎼A good time so we're just going to do alert lurp， we're going to alert between the wood and the the moss normals and we're just leaving the alpha blank for the time being and then for our colors we want to again do some lurps between you know a stony color and then for the wood。

🤢，🎼We want it to be a like an exposed wood color so we've got all of these set up and ready to go What we want to do is we want to get our D buffer texture input Now when we do have the de buffer you can see up here the de buffer texture we can actually choose between D buffer A B and C so A is just the base color which is getting received from the decal B is the world normal of the decal then we've got the D buffer C which is the roughness metallic and specular channels so this means we don't have to use you know the channels that aren't you know relevant it also means that we can set up our decals in specific ways so if you're not going to be using you know the roughness and specular as intended from your decals we can kind of use them as like data channels。



![](img/33f7438ce7b52bbd8ca0ff2e43d76ca4_7.png)

🎼If we actually switch this to the roughness thing' just going to get the roughness which is R and we're going to use this to drive our lups and stuff so the effect that we're going to be using is called a height lup which I have a video on if you haven't seen it already so we're going to get our transition phase value we're going to multiply it by two and then we're going to get our height textures and subtract one from them。

😡，🎼Right here and right there。🎼Then we're going to add these together， bam and。

🎼Bam and then we're just going to add some contrast to each of them， so let's just add。🤢。

🎼I don't know， 10， 10 is a good number， so contrast。

🎼Bam contrast bam and then we're going to use these outputs to drive our lus so for the the render plaster stuff we do that。

🎼And we do。🎼That。🎼And then for all of our wood stuff。

 we're going to do this and we're going to do that and。Lastly。🎼Although。

 we're going to do this as well。😊，🎼That is an absolute nightmare let me just there we go it's presentable at least all right。

 we hit save the moment of truth， the moment of truth。

 let's grab our bloody details in a literal sense， they are bloody。😊。

🎼And let's move them over to here。🤢，🎼And you can see the moment it's just doing the usual decal stuff that would be because our decalL response is set to the default decal response so we're going to go up to here。

 we're going to go decal， we're going to just set that to none。😊。

🎼Now keep in mind when it does say decal response none。

 it just means that it's going to turn off the default way that Unal is going to handle decals we can still access the de buffer explicitly in the materials and then all we need to do is go to that decals materials which I believe was this test decal thing and we want to。

😡，🎼Output the roughness to one I'm just going to find a really basic like kind of sphere so this is going to have like a soft fall off just multiply it by 0。

7 to just bring it down so it's really nice and soft you know there we go now we're talking now we're talking All right so if we look at our final final effect。

🤢，🎼If I can remember my buttons， there we go。🎼You can see that this material is now reacting completely differently。

😡，🎼As we've decided inside the material itself so this plaster stuff is turning into stone the wood is you know this exposed wood texture stuff and we're using a height lup to blend between these effects and stuff Again this is a completely pixel space effect so it doesn't matter that this wall is very low density but we can essentially vertex paint using。

🎼You know， pixel space effects now， which is really。

 really powerful Now another way that we can utilize our decals is to actually just use。

🎼The original decals stuff but use a height layer so let's go back into our decal and let's just change this back to that explosion we're just going to be printing the the red again and we could even do the specular and the roughness as well and implement them you know in unique ways forget about the metallic so let's go into our wall material。

🎼And you can see it's a very simple setup， it's just a color and a normal map。

🎼Let's access our D buffer。🎼Like this？🎼And we want to use the alpha。😡。

🎼And do a height lu so again we get a height texture subtracted one。

 we get the capacity or the alpha input multiplied by two。We add them together。

🎼And we apply some contrast， contrast， the ego。🎼We'll go like two for that apply the contrast and then what we're going to be doing is lurping between the original color and the。

🎼Debuffer base color input。🎼Using this height lup so now you can see that this decal is just doing its usual decal thing you know。

 depending on the decal's color itself， but it's also reacting to the height texture so you can see that you know if this was a blood splatter it's filling in the cracks first of a brick material。

😡，🎼Here it's especially obvious you can see that here it's sort of ignoring you know the outer bits of our bricks。

 filling in the cracks until the you know the opacity is too strong。

 so this is just a really nice way to sort of integrate decals more with you know the world and the materials that are in it。

🎼We could also do the same thing with the roughness and the specular so we could say you know lup between the original roughness which would be one for this wall probably and using this same height Lrp output we are going to get the roughness from our decal so roughness is the R channel and we'd probably want to do the same with the specular which is the G channel I believe no G's metallic B is specular you go here the original was just say zero。

🎼Specular， same alpha。🎼Bam， and you can see that our blood is now shiny compared to you know。

 the original。🎼Of the wall kind of hard to see because you know there we go there we go Now there is a function called apply decalL or apply de buffer de bufferuff and it takes in a material attribute so you know make material attributes and you've got to put the thing in and then you can put your debuuffs into here you know after you've edited them so you can like take the alpha and you know do a heightLp and put that back as the alpha and put that in here honestly I don't like using this I feel like it just it's just more difficult than doing it manually but again if you want to explore that option it is there but it is sort of a lot harder to integrate sort of custom decal behaviors using this Now one last thing about using these debuuffffer decals you know if you're doing like heightLp to kind of blend them in you'll see that the out。

🎼sideide of the decal is actually darker than the inside Now this is because the Rg and B channels are all premultplied by the alpha so the best way to get rid of this vignette where our color has been premultipplied by the alpha is to unmultply it by the alpha so we're going to get the one minus of the alpha because this is an inverted alpha for some reason and then we're going to get the color and we're going to divide it by that inverted alpha then we're going to use that in our lop to do you know all the height stuff we're going to see a an issue which is this you know big black bit over here this is because。

😡，🎼This is。😡，🎼Uncped， so we're going to saturate this and。

🎼Do that that is to do with like a divide by zero error so you can imagine where the alpha is really bright in you know the middle or where it's fully opaque that is one and so we're dividing the color by one which equals the color。

😡，🎼But as we approach the outsides where you know it would be black where the opacity is zero。

 we would be dividing by zero， which results in infinity or undefined and in this case，😡。

🎼It just you know it just kills everything in in the lu so we just need to saturate our colors now another issue that you're bound to run into when you're experimenting with the the de bufferuff is applying the normals so normals are。

😡，🎼Kind of really tricky to do in the debuuff there's a couple of ways you can implement them。

 but you can only implement this in one way or the other so here we've got just the regular old thing。

😡，🎼The the old stuff and then coming out of our normals we're just going to have a flat like just a completely flat normal so if we were to lurp using the alpha between these normals and the other normals you can see that something isn't quite right now normals are very very important you can see here it doesn't look too bad but if the normals are facing the wrong way it means that light is going to be reacting very unnaturally in your scene So in order to make this work like the usual details work all we need to do is get the RG and B。

😡，🎼And we are going to transform。😡，🎼World space to tangent space。And that。

🎼Ideally should yes give us the correct result and that's all there really is to it if you just want it to you know work like a normal decal would if we put in just a noise normal into our decal you can also see that yes this is behaving normally Now one thing that I'd never liked about decals is that the decal outputs the the world normal and you end up with like if you wanted blood splatters to be like splattered sideways or like you know at weird angles and stuff the the normals are going to go kind of wacky if you wanted it to print the normals so another way that you can implement normals。

🎼iss to turn off tangent space normals in the decal itself so if we do that now and then we don't transform it from world tangent space so you can see now that regardless of the orientation of our decal it is in the correct space now this is really really handy when you want to put a decal across you know two different surfaces。

😡，🎼Just for some extra detail and whatnot， you can see that even up here where it's you know。

 stretching really badly that the normals are still correct。😡。

🎼And it's essentially because we're passing in。🎼A normal that's already in the tangent space of the you know the thing that it's been drawn to。

 so if we were to go back and do this the the old way where you know tangent space normals are turned on。

😡，🎼And we transform。This from world。🎼tangent， then you can see that this is like never going to look。

😡，Correct。🎼This way is the usual way so if you are doing just regular old decal you know without de bufferuffffer。

 this is how they would be behaving but with the de bufferuffffer we can just throw them into you know whatever the surface is already in tangent space and if you do want to use you know nontent space decal stuff like this you do have to implement it manually in you know all of your。

😡，🎼All of your materials and stuff so it is kind of niche also keep in mind that you can't do both of them。

 you have to kind of choose one or the other and if you use a nontent space decal on a mesh that has a material that's doing like the normal decal response let me just go back to here we go decal response。

😡，🎼you know， colour normal and just plug in our regular old thing then we can see that something's going very wrong if we look in our normals and see that this is just not this just ain't it it always thinks that the the normals are pointing up。

🎼Right， now one last little thing that I want to talk about。

 I know I've said this is the last thing I want to talk about like 100 thousand0 times is。😡。

🎼How you can possibly use the auxiliary channels to sort of determine like the blend type of the decals Alrighty so to use two different kind of blend styles we're going to be using the roughness channel and the specular channel as a sort of like data only channel so let's。

😡，🎼Get our original decal。🎼And we're going to put in one to the roughness。😡。

🎼Bam and we're also going to put zero into the specula because I think the specula is 0。5 by default。

🤢，🎼I'm not sure if that applies to the output of a decal。

 but we're just going we're just going to be safe so now let's go into our wall material and go to the D buffer。

🎼D K these buffers， we're going to choose our D buffer C。

🎼And we're going to get our roughness which is the R channel so we're going to mask out the R Now let's put that into the base color and you can see this is a representation of just the roughness output of the the decals so let's go and duplicate this same decal and we'll just put another one up here but this time we're going to switch it to this one。

🎼And this one is going to have the opposite， it's going to have one in the specula and zero in the roughness hit save and you can see that it has disappeared but let's now go back to our wall material and we'll start utilizing this properly so let's just say that our roughness is our regular old heightlerp shenanigans which is going to get our base color。

🎼We'll put that into here， we're going to put the lurp into the wall color， put that into here。

🎼And you can see that this one is。🎼Doing the effect that we set up earlier。

 so then what we're going to do is we're going to get our B channel and we're just going to max that。

😡，🎼Over the。🎼You know， the height lup and this is essentially just going to say use the， you know。

 the soft。😊，🎼Uh inputput， blah， blah， blah， and you can see that right here。

🎼It has that kind of soft input if we go to its material。

 we'll give it a different colour and you see we now have these two blend styles now you can see when they start to intersect。

🎼It's a little bit of a nightmare it's not as bad as you'd think it would be if these were in a different sort order。

 so if we go to sort order and this one's in front you can kind of see how this one kind of starts to get softened。

🤢，🎼And that's just the way that you know， it's just the way that it's going to be。

 but keep in mind this is only a limitation if you want to use the color of the decal itself。

 if you are using you know， explicit lurps between effects if you wanted to use your roughness to do like blood。

🤢，🎼You know if you were kind of using it as though you were using vertex paint and then you wanted your specular to be like you know wetness or something。

 then you can actually order them by you know doing this lurp first and then that lup but doing it this way you do lose the kind of flexibility of having the decal decide what color it's going to be in this case we're letting the material。

You know， the underlying material decide。🎼What colour the effects are going to be and whatnot。

🎼You know there are limitations to using the debuffffer decalL and you know you might just want to opt to use the regular decal method that's fine but the option is there if you want to do some you know advanced decal blending or if you want to use decals to sort of pass data at the pixel level into your materials you know for things like damage。

 things like gunshot where you can just have a generic you know gunshot damage decal and then you can let the material itself handle how that should look so you don't have to actually do any logic like oh we shot a piece of wood spawn the you know the wood bullet hole decal and you know there's a chance that if you were doing a wood bullet hole decal then that wood bullet hole would spill over into the stone and it would look kind of wacky by just having you know a generic bullet hole that's you riding to like the roughness or the specular。

😡，🎼Buffffer channel you can then let the material decide what to do with that effect just like you do with vertex color and whatnot so I believe that's it for this video I hope you found it useful entertaining cool groovy even if you do want to support monetarily you can do so for as little as one dollar per month with the rest of the patrons which is linked below and I do want to give a very very heartfelt thanks to all of the patrons and everyone else that just support by watching the videos I really appreciate everyone's kind kind words and with that being said。

🎼We say goodbye。Goodbye。🎼。

![](img/33f7438ce7b52bbd8ca0ff2e43d76ca4_9.png)

🎼Yeah。🎼Yeah。