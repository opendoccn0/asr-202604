# PrismaticaDev【中英⚡虚幻引擎开发｜5-Minute Materials】 p41 P41 视差遮蔽映射 [BV1SwAPzEEHL_p41]

Hello and welcome back to another five minute materials today we're going to be looking at parallax。

 occlusion， mapping， What is it， why is it？😡，🎼Let's find out all right we're jumping straight in first thing we're going to do we're going to go to a new material this one's called yum we're going chuck that on our cube。

 we're going to go into the material and we are going to get a texture sample cool we're going to go for the old psmaticica path regular very cool we're going grab this I'm going to unpack my normals you don't need to do this part。

😊，🎼Truck the normals into here， I use a colour mask so we're going to do this into a three lup。

🎼Probably aren't going to do this， but we're just going to get our three colors。

 you're going to just be chilling and Oly mdoally so this is our standard。😡。

🎼Texture mapping on our standard cube you can see it looks fantastic honestly it just it lacks a bit of depth when we're looking at it down here so one thing we could do and this is probably the cheapest way to do parallax and whatnot we're going to get bump offset。

😡，🎼And we're going to get our height map， which for me is in the alpha channel of my texture。

 you might have a separate texture for your height map。😡。

🎼And we're just going to get our coordinates， and we're going to chuck that in there。

 we're going to that you're going to your Us。😊，🎼And bam。

 we have a little bit of three dimensionality now I could just chuck this up a tiny bit further just so we can really exaggerate the effect and you can see we do get some 3D kind of looking whatever。

 whatever， but it kind of falls apart at shallow angles and we can't push it。😡。

🎼As far as we would kind of like to so what is the solution to our conundrum。

 how can we get it like really like。😡，🎼Really like yeah you know like popping out at us Well the answer can be parallax occlusion mapping if we look at bump offset what bump offset is doing is just taking our camera vector it's taking you know the vertex normal。

 whatever and it's just applying a very simple UV offset to the texture as you know before it gets sampled parallax occlusion mapping on the other hand is a bit more extreme so let's eat our texture samples into oblivion we're gonna go parallax occlusion mapping this is the standard unreal implementation if you want to figure out what this is actually doing under the hood you can double click on it it is a material function as with most of the unreal material functions it is delicious spiggheette and you can see that it also uses a。

😡，🎼Custom node， which contains。🎼All of this stuff it's a whole thing The reason I has to use this node here is because the max steps and the step size and all those variables essentially have to do a loop and sample the texture。

😡。

![](img/525699bf81d717da195e389a9763a382_1.png)

🎼You know， up to like 16 different times in order to actually do the effect so we just jump back out of there。

😡，🎼We'll kind of run through all the settings and。🎼You know， get this set up for our material。

 so the height map texture is。😡，🎼We need a texture object bam we're gonna grab our p stone path heightmap texture goes in here the height ratio will leave default the Minmax steps will leave it default ideally you want these to be as low as possible but still achieve the desired effect the UVs we're just going to use our default UVVs this could be in world space if you wanted to but for now we're just going do this the heightmap channel I use the alpha channel so I'm going to put that into there if yours is in the blue channel then you might want to use you know0010 our reference plane now by default the reference plane will be set at one which means that all of the parallax effect is kind of being pushed down under the true surface for something like bump offset usually it's 0。

5 as the default which means at like the midpoint of the height map that，😡。

🎼be kind of intersecting the plane and then you'll have bits that sort of come up out of the plane and some bits that go in and then obviously if we put this down to zero。

 then the entire thing will kind of look like it's going above the plane Now a little trick with this reference plane is you can actually kind of just apply extra deformation using the reference plane so if I just grabbed a radial gradient exponential and just one minus it and ch that into the reference plane。

😡，🎼Right here， then you'll see that our texture。Bulges up。🎼And obviously if I remove it again。

 the texture goes back down， so this can be really handy for certain types of effects if you're doing like vertex painting you can use the soft vertex colour。

🎼Into the reference plane， so if you had like vertex color or something and you're doing like a damage effect with a parallx oluded mapped。

🎼Sort of damage texture that was being revealed by a height lop then you could use the soft vertex color so the original vertex color and you could put that into the reference plane so that it kind of looked like it was taking big chunks out of you know whatever your painting damage onto allright so here are our outputs we have the parallax UVs which are then going to go into our texture sample as before so this is essentially taking our input UVs doing a bunch of stuff to them and then outputting it here and then we can just sample it as normal so pz stone normals going to here color mask goes into here we can just hit save and you can see now we have very like three dimensionmenal stones and they look quite good they actually like acclude one another but you can see it shallow angles。

🎼Start to。🎼Do some really wacky stuff now you can alleviate this slightly by increasing the maximum steps so we could go up to like 64 but keep in mind that the more steps you're doing the more expensive this is going to be but you can see that this is extremely three dimensional looking and there isn't as much sort of whoping and distortion as we move around it actually looks like it is。

🤢，🎼You know geometry all right now there are a few extra outputs The offset only is you know if you took this and you then added the offset to it。

 this would be the result and if we actually have a look at the original UVs so this is the regular texture coordinates。

😡，🎼Compared to the parallax occlusioned texture coordinates。

 you can kind of almost see like a kind of ghost of what's going on and if you think about it，🤢。

🎼For example， if we're like in the red corner， we would expect to see parts of the texture kind of creep up over into here。

🤢，🎼Essentially that's what we see we see more red over here because we're starting to see red parts so this corner of the texture occ other parts of the texture and if you look real close you can see those kind of layers from the like the ray marching we're gonna skip shadow for now pixel depth offset you can plug in to the pixel depth offset and it will offset the depth of the pixels as per the name but you will get some really weird shadows so if this wasn't casting shadows。

😡。

![](img/525699bf81d717da195e389a9763a382_3.png)

🎼Then， you know， it's kind of pog because then if we had another cube and we just chuck over here。

 then you can see that our cube actually like intersects with。🤢，🎼These where it should。

🎼Whereas if we didn't have the pixel depth offset， then it would intersect with it as though it was just a flat surface。

 so pixel depth offset off。You can see that。🎼It kind of looks a bit floaty because。🤢，🎼You know。

 everything is kind of being pushed down by the parallax occlusion。🤢。

🎼and all that kind of stuff Now there is a kind of hacky way you can get around this with shadows if we have pixel depth offset。

 we chuck it into here， we got a shadow pass switch。🎼Into our world position offset。😡。

🎼Our default is going to be zero， but our shadow is going to be like。🤢，The I don't know。

🎼We're just going to like move it down 10 units or something。🤢。

🎼And then we're just going to put cast shadows on。🎼And you can see we kind of alleviate the shadow casting effect。

🤢，It can get a little bit fucking。🎼When you're like moving around。

 essentially what this is doing is saying when this object is rendered in the shadow pass。

 render it 10 units down in world space。😡，🎼So you could kind of dig around with this and like figure out。

🤢，🎼You know what the best value is， so for now I'm just going to turn Pixel depth offset off。

🎼And then the last thing we're going to come back to shadows。

 this is like a kind of fake like raycast shadow we're just going to get the atmosphere sun vector and negate that and that's going to give us the proper light vector。

😡，🎼Um， we've got render shadows turned on。😮，🎼And we now have our shadows coming out here。

 usually you would put into the ambient occlusion value。

 I don't have ambient occlusion set up properly， so what we're going to do is just multiply the base colour。

🤢，🎼Which is a little bit dodgy， but it'll kind of show you what this actually does so you can see that this is some fake cast shadows。

😡，🎼So if this like does this， you can see that this is actually casting a shadow you know。

 in the appropriate direction and we're just kind of multiplying that into the base color again。

 you could put it in the ambient occlusion so that if you got a point light and just shone the point light on here。

 it would actually get rid of the shadows。🎼And everything would be all。

🎼Gray deliciouslic let's just see how this looks with a few other texture examples I've got like a bunch of ones that I've you know set up for my project that looks pretty dope it's a little bit shimmerym spicy。

😊，More rock。😡，🎼Very beautiful Okay， so you can see in this case it kind of falls apart and in this scenario we'd want to take the height ratio。

🎼And just tune it down a little bit， 0。05。And that will just squish it down。

🎼So the kind of tearing is less noticeable。Coubblestone？🎼Oh wow， spicy。😔。

🎼So if we just compare this result here to just bump offset， which is。🎼it's a lot more subtle。😡。

🎼Keep in mind it is like orders of magnitude cheaper than parallax occlusion mapping。

 but obviously parallax occlusion mapping will give a better。🎼You know。

 visual result for what it's trying to achieve。😡，If you need just like a tiny bit。

 like a very subtle effect， I'd go for bump offset。😡。

🎼But if you really need something with like extremely small detail to have that kind of parallaxing effect。

 then parallax occlusion mapping is probably the way to go now parallax occlusion mapping can kind of be obsoletized by naite displacement provided that nanite displacement is actually any good。

 you know， at the time that you're watching this video。

 the benefit of tessellation is that you'd actually get the silhouette of the shape。🤢，🎼Um。

 like against， you know， if I looked at this like dead on here。

 we'd actually see the bumps of the stones altering the silhouette of。😡，🎼The object now。

 obviously that isn't the case with parax occlusion mapping。

 although you can do that with the pixel depth offset。😡。

🎼Only for things that are intersecting the original geometry of。🤢。

🎼of the mesh so I hope you enjoyed our quick little introduction to parallax occlusion mapping we basically just covered how to use the inbuilt function We didn't really go into how it works because it's sort of just black magic and even if I wanted to explain it it would take a million years and there's probably a bunch of other videos about it on YouTube I think like ace roller has a video about Pom like from scratch so if you're interested in that go check it out on YouTube somewhere but as for our own video it's finished so if you did like it make sure you've liked and subscribed stay up to date with more F materials videos if you do want to support monetarily you can do so for as little as $1 per month through the Patreon which is linked below or you can purchase my Prisma escape interaction plug in extravaganza and the Unreal Engine marketplace or gumro and with that we。

Say goodbye。Goodbye。🎼，🎼。🎼The。🎼，🎼。🎼，🎼，🎼Yeah。🎼，🎼。

![](img/525699bf81d717da195e389a9763a382_5.png)