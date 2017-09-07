# Intro

We all like to sprite items. Some people would love to see their things come to life! 
Now that deca games have released some XML tutorials for UGC, I thought I'd update this item making tutorial I made a while ago for people who want to make items! 

Check this out. XML introduction by W3Schools.com Its a pretty great place to learn! I suggest you take a look and read the intro to Xmls here https://www.w3schools.com/xml/xml_whatis.asp

For this I suggest NotePad++. 
https://notepad-plus-plus.org/

After that come on back and we can get started!

## Getting Started

Welcome back! did you actually read the link? Probably not. But if you did read it, here's a medal 🥇 

Let's get started!

**Object**

When creating an item XML you always start off with object.

`<Object>`

Next, we add the Object Type! This can be a random combination of numbers and letters.

`type="0xba3"`

That's what an object type looks like. I don't know if a bunch of tutorials teach this but do NOT put it super high for your items. The game won't be able to load it fast enough and cause it to be an Art tile on the main screen, and making things lag out when you use it in game.

`type="0x400a"` Up to `type="0x500a"`
`and type="0x400"` Up to `type="0x460"` 

Now after you choose a combo of numbers and or letters for the object type put it like this!

`<Object type="0x400a">`

Object types are hexadecimal! you can create a randomly generated one here - 
http://www.binaryhexconverter.com/decimal-to-hex-converter

Thanks to Mini for pointing that out~

Next, we create the ID of the item. The id of an XML can be anything, but most of the time its just the name. IDs look like this 

`id="Ring of Unbound Attack"`

See where Ring of Unbound Attack is? you can change that to whatever you want! You can even name it Drake-is-a-Nub and make it show Flamethrower in game. I will get to that later down the road.

Now we add this into the Object we are creating, like this!

`<Object type="0x400a" id="Ring of Unbound Attack">`

That's it! Easy right? this is all you do for the start of the item. Now you cannot set the object type or id as an existing item, doing so can cause errors in loot tables for enemies. Try and set these to something that is not used, if it conflicts it will be changed by deca, assuming they use your item ;) 

at the end of an XML, all you add is - 

`</Object>`

This closes off the XML.

Now, let's get into making things inside of our object!

**Class**

The Class is pretty straight forward. No, it's not where you put what class the item is for.. like Assassin. 

`<Class>Necromancer</Class>`

That's wrong. Stop!

You put what the object is, An example would be Equipment!

`<Class>Equipment</Class>`
`<Class>Character</Class>`

Now your XML should look like this (I'm using a ring of defense as an example. You can do whatever you want!)

    `<Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>`

Next, for an item, all you put is <Item/>. Like so

    `<Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>`

**Sprites!!!**

Y'all were waiting for this huh? Well now's your time! let your mind run wild and create something awesome for your item! WAIT! I can already hear you typing Rotmg Art Maker! Well, don't. People have no way of downloading these items and using them for the server unless they copy it pixel for pixel. use something like Icofx, Grafx2 or Paint.net. and save them as 8x8 files. PNGs work perfectly! note that an item can only be 8x8 and nothing bigger.
http://www.getpaint.net/index.html

http://icofx.ro/

http://pulkomandy.tk/projects/GrafX2

These are amazing tools. great for making sprites! 

Now once you make your sprite you need to add the `<Texture>` to the XML! Do it like so.

    `<Texture>
    <File>lofiObj3</File>
    <Index>0x489</Index>
    </Texture>` 

Now for the File and Index, you can usually leave that either Blank or just put? there. I'm assuming deca will just add it where ever they want. But, I'm a cool dude so I'm going to teach it anyway.

For the file look for the sprite sheet, you're adding your sprite in. for this, we are using 

EmbeddedAssets_lofiObj6Embed_.png
( You can find sprite sheets on https://static.drips.pw/rotmg/testing/current/sheets/ )

For the file just put lofiObj6 and leave out the EmbeddedAssets_ and Embed.png 
Like so

`<File>lofiObj6</File>`

Next up is the Index! these are a bit more complicated so here's a picture to help you out.

![](https://github.com/BorksGreatMemes/Random-CodeT/blob/master/5b2b7bac20d54047ab1698db292412ad.png)

So let's say we want our sprite to be in the spot of the Elvish Craft Quiver. Your index would look like

` <Index>0x36</Index>`

It might take some time to get it memorized but this is how it works. After a bit, it won't be so hard!

Now let's add the sprites into your Object, like so

     <Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>

Ah yes. The good ol Ring of unbound defense that looks like an Elvish craft quiver. Next, we do the slot type. 

**SlotType**

Pretty simple, What slot does this item go into? well you specify that here

So if you want it for example to be a staff you would set the slot type to 17

`<SlotType>9</SlotType>`

Thanks to Cameron from MPGH for this list. Here is every slot type

    ID:	Usable Characters: Type:
    1	Warrior, Knight, Paladin - Weapon (Sword)	
    2	Rogue, Assassin, Trickster - Weapon (Dagger)
    3	Archer, Huntress - Weapon (Bow)
    4	Priest - Armor (Cloth)
    5	Knight - Special (Helm)
    6	Archer, Huntress, Rogue, Assassin, Trickster - Armor (Leather)
    7	Warrior, Knight, Paladin - Armor (Heavy)
    8	Priest, Sorcerer - Weapon (Wand)
    9	All Chars - Ring
    10	Nothing?
    11	Wizard - Special (Spell)
    12	Paladin - Special (Seal)
    13	Rogue - Special (Cloak)
    14	Wizard, Priest, Necromancer, Mystic, Sorcerer - Armor (Robe)
    15	Archer - Special (Quiver)
    16	Warrior - Special (Helm?)
    17	Wizard, Necromancer, Mystic - Weapon (Staff)
    18	Assassin - Special (Poison)
    19	Necromancer - Special (Skull)
    20	Huntress - Special (Trap)
    21	Mystic - Special (Orb)
    22	Trickster - Special (Prism)
    23	Sorcerer - Special (Scepter)

After setting what the slot type is. Add it to the object!


     <Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>
     <SlotType>9</SlotType>

Good? Lets continue 

**Tier**

This is pretty simple. Add this next

 `<Tier>6</Tier>`

Tiers go like this

    Weapon 1 - 13 
    Ability 1 - 6
    Armor 1 - 14
    Ring 1 - 6

If you want to make a higher tier item then whats shown above don't put `<Tier>6</Tier>` at all! just remove it, same goes for any UT items. Just remove the Tier altogether. Now let's add it to our object!

     <Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>
     <SlotType>9</SlotType>
     <Tier>6</Tier>

**Description**

I'm sure you know what a description is? right?. I hope so... 
make a description using this.

 `<Description>I'm a ring that boosts defense :D ninjas should probably wear me</Description>`

Sometimes you might see them like this.

 `<Description>{equip.A_sword_that,_when_held_by_one_true_of_heart,_will_release_}</Description>`

Don't do that. ( I don't know if deca does it. But who cares both works. )

Let's add this description to our item! 

     <Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>
     <SlotType>9</SlotType>
     <Tier>6</Tier>
     <Description>I'm a ring that boosts defense :D ninjas should probably wear me</Description>

Simple, yeah? Let's continue!




### What are you making?

What are you making? if it's an item that can shoot a projectile this is how it's done

    <Projectile>
         <ObjectId>Fire Bullet</ObjectId>
         <Speed>130</Speed>
         <MinDamage>150</MinDamage>
         <MaxDamage>175</MaxDamage>
         <LifetimeMS>260</LifetimeMS>
         <Size>75</Size>
    </Projectile>

In `<Projectile></Projectile>` you and what it shoots, how much damage it does and how long the bullet is. And any other cool things you want it to do.

`<ObjectId>Fire Bullet</ObjectId>` here you put the ObjectId of the projectile you want to use. Remember ObjectId? 
you can easily find Objects and their Ids/names on the DPS calculator. 

http://www.pfiffel.com/dps/

    <MinDamage>150</MinDamage>
    <MaxDamage>175</MaxDamage>

I'm sure you know what this means. The minimum amount of damage that can be done and the maximum that can be done.

`<Speed>130</Speed>`

How fast the projectile will travel when shot. This also affects how long the projectile will last!!

`<LifetimeMS>260</LifetimeMS>`

Lifetime is how far the projectile will travel. this is affected by the speed of the projectile as well! 

`<Size>75</Size>` 

Size is how big the projectile is! 


Next, I'm going to share with you some fancy things you can add to your weapon that can make it do cool stuff. 

`<Boomerang/>` This makes your weapon projectile return to sender location.

`<ArmorPiercing/>` This makes the weapon ignore all defense that enemies have.

`<Parametric/>` This makes bullets fly around the player. The longer the lifetime the longer they will float around.

`<Wavy/>` This makes the projectiles wavy, The further the projectile the wavier it gets.

`<MultiHit/>` Projectile does not get deleted after hitting one enemy. His everything till it hits a wall or reaches the end of its lifetime.

`<PassesCover/>` Projectiles don't get affected by stuff like rocks.

That's the end of that. let's continue

At the end of your projectile put down `</Projectile>` to close it off. If it is a weapon it should look something like this

     <Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>
     <SlotType>9</SlotType>
     <Tier>6</Tier>
     <Description>I'm a ring that boosts defense :D ninjas should probably wear me</Description>
     <Projectile>
         <ObjectId>Fire Bullet</ObjectId>
         <Speed>130</Speed>
         <MinDamage>150</MinDamage>
         <MaxDamage>175</MaxDamage>
         <LifetimeMS>260</LifetimeMS>
         <Size>75</Size>
    </Projectile>

I'm going to end working on weapons here. If you would like to learn more about weapons and what else you can add check out this 

http://www.pfiffel.com/dps/

Create a weapon and take a look at it by exporting the XML and pasting it somewhere in a text editing program. I don't suggest handing in any XMLs you make from it due to it not adding some things that are needed. Like sounds.

**Effects!**

Oh boy stats! To add a new stat to your item add this.

`<ActivateOnEquip stat="21" amount="9">IncrementStat</ActivateOnEquip>`

Here are all the stat IDs.

`Atk 20, Def 21, Wis 27, Vit 26, Dex 28, Spd 22, Mana 3, Hp 0.`

You can add a bunch of the ActivateOnEquip to the item. You aren't limited... But of course, try and balance your item if you're handing it into Deca.

    <ActivateOnEquip stat="0" amount="90">IncrementStat</ActivateOnEquip>
    <ActivateOnEquip stat="21" amount="9">IncrementStat</ActivateOnEquip>

That above will give us +9 Defense and +90 Health upon equipping it. You can also make it remove a specific amount from a stat by adding a - to it. like so

`<ActivateOnEquip stat="0" amount="-90">IncrementStat</ActivateOnEquip>`


Let's add it to our Object

     <Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>
     <SlotType>9</SlotType>
     <Tier>6</Tier>
     <Description>I'm a ring that boosts defense :D ninjas should probably wear me</Description>
     <ActivateOnEquip stat="0" amount="90">IncrementStat</ActivateOnEquip>
     <ActivateOnEquip stat="21" amount="9">IncrementStat</ActivateOnEquip>

Good? Let's continue.

**Bag type, Feed power and more**

Now we need to give our item a bag type! this is what bag the item will drop in. It works like this

`<BagType>4</BagType>`

Pretty simple? here is all the bag ids

    0 = Brown
    1 = Pink 
    2 = Purple
    3 = Egg Basket
    4 = Blue
    5 = Cyan
    6 = White

Some private servers have custom bags and might have custom bag ids. Talk to the servers staff and see what ids are what if needed

Now lets add this to our object

     <Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>
     <SlotType>9</SlotType>
     <Tier>6</Tier>
     <Description>I'm a ring that boosts defense :D ninjas should probably wear me</Description>
     <ActivateOnEquip stat="0" amount="90">IncrementStat</ActivateOnEquip>
     <ActivateOnEquip stat="21" amount="9">IncrementStat</ActivateOnEquip>
     <BagType>4</BagType>

Next we need to add the fame bonus it gives! If you don't want your item to give feed just don't add it to the code. Fame Bonus is usually up to about 6%.

`<FameBonus>5</FameBonus>`

You don't need to add the % in the FameBonus, just the number. 
Lets add it to our Object


     <Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>
     <SlotType>9</SlotType>
     <Tier>6</Tier>
     <Description>I'm a ring that boosts defense :D ninjas should probably wear me</Description>
     <ActivateOnEquip stat="0" amount="90">IncrementStat</ActivateOnEquip>
     <ActivateOnEquip stat="21" amount="9">IncrementStat</ActivateOnEquip>
     <BagType>4</BagType>
     <FameBonus>5</FameBonus>

If this item is a weapon now you would want to add the NumProjectiles and ArcGap. If you only have 1 projectile you don't have to add the arc gap. The arc gap is the shoot angle that the projectiles will be on. To test the arc gap go into the dps calculator i linked above, make a item with 2 or more projectiles and mess about.

    <NumProjectiles>2</NumProjectiles>
    <ArcGap>11</ArcGap>

If we wanted to add projectiles it would look like 

<Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>
     <SlotType>9</SlotType>
     <Tier>6</Tier>
     <Description>I'm a ring that boosts defense :D ninjas should probably wear me</Description>
     <Projectile>
         <ObjectId>Fire Bullet</ObjectId>
         <Speed>130</Speed>
         <MinDamage>150</MinDamage>
         <MaxDamage>175</MaxDamage>
         <LifetimeMS>260</LifetimeMS>
         <Size>75</Size>
    </Projectile>
    <ActivateOnEquip stat="0" amount="90">IncrementStat</ActivateOnEquip>
    <ActivateOnEquip stat="21" amount="9">IncrementStat</ActivateOnEquip>
    <NumProjectiles>2</NumProjectiles>
    <ArcGap>11</ArcGap>
    <BagType>4</BagType>
    <FameBonus>5</FameBonus>

But our ring shouldn't shoot.. So we don't add that, lets continue

Next we add the Feed power. This is how much feed the item will give when you feet it to a pet, It looks like this

`<feedPower>325</feedPower>`

Pretty straight forward yea? lets add it

     <Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>
     <SlotType>9</SlotType>
     <Tier>6</Tier>
     <Description>I'm a ring that boosts defense :D ninjas should probably wear me</Description>
     <ActivateOnEquip stat="0" amount="90">IncrementStat</ActivateOnEquip>
     <ActivateOnEquip stat="21" amount="9">IncrementStat</ActivateOnEquip>
     <BagType>4</BagType>
     <FameBonus>5</FameBonus>
     <feedPower>325</feedPower>

Finally to end this off we add our Display name! This is what shows up in game. Everyone will see this so give it a unique name! something cool.

`<DisplayId>Ring of Defense and Health</DisplayId>`

Now you might see this come up

`<DisplayId>{equip.Ring_of_Unbound_Defense}</DisplayId>`

Don't. Remove the {Equip.} and anything and just do it as shown above.

Now lets add it to our item.

     <Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>
     <SlotType>9</SlotType>
     <Tier>6</Tier>
     <Description>I'm a ring that boosts defense :D ninjas should probably wear me</Description>
     <ActivateOnEquip stat="0" amount="90">IncrementStat</ActivateOnEquip>
     <ActivateOnEquip stat="21" amount="9">IncrementStat</ActivateOnEquip>
     <BagType>4</BagType>
     <FameBonus>5</FameBonus>
     <feedPower>325</feedPower>
     <DisplayId>Ring of Defense and Health</DisplayId>

And finally we close our object with 
`</Object>`

     <Object type="0x400a" id="Ring of Unbound Defense">
     <Class>Equipment</Class>
     <Item/>
     <Texture>
     <File>lofiObj6</File>
     <Index>0x36</Index>
     </Texture>
     <SlotType>9</SlotType>
     <Tier>6</Tier>
     <Description>I'm a ring that boosts defense :D ninjas should probably wear me</Description>
     <ActivateOnEquip stat="0" amount="90">IncrementStat</ActivateOnEquip>
     <ActivateOnEquip stat="21" amount="9">IncrementStat</ActivateOnEquip>
     <BagType>4</BagType>
     <FameBonus>5</FameBonus>
     <feedPower>325</feedPower>
     <DisplayId>Ring of Defense and Health</DisplayId>
     </Object>

There you go! you have created a perfect working XML for a rotmg server! Xmls are really easy and once you do it once you'll learn what does what pretty fast. Its pretty self explanatory! below I'm going to put 2 working Sword and Ring XMLs so you can see what a working and good Weapon/Ring XML looks like. Here take 2 medals

🥇 🥇 

If you have any questions feel free to message me on discord. also I don't accept random friend requests so don't bother 

**Weapon - XML**

     <Object type="0x2303" id="Sword of Illumination">
      <Class>Equipment</Class>
      <Item/>
      <Texture>
         <File>lofiObj3</File>
         <Index>0x4CC</Index>
      </Texture>
      <SlotType>1</SlotType>
      <Description>{equip.A_sword_that,_when_held_by_one_true_of_heart,_will_release_}</Description>
      <RateOfFire>1</RateOfFire>
      <Sound>weapon/glass_sword</Sound>
      <Projectile>
         <ObjectId>Fire Bullet</ObjectId>
         <Speed>130</Speed>
         <MinDamage>150</MinDamage>
         <MaxDamage>175</MaxDamage>
         <LifetimeMS>260</LifetimeMS>
         <Size>75</Size>
      </Projectile>
      <BagType>6</BagType>
      <FameBonus>6</FameBonus>
      <NumProjectiles>2</NumProjectiles>
      <ArcGap>40</ArcGap>
      <OldSound>bladeSwing</OldSound>
      <feedPower>800</feedPower>
      <Soulbound/>
      <DisplayId>{equip.Sword_of_Illumination}</DisplayId>
   </Object>

Ring - XML

     <Object type="0xba3" id="Ring of Unbound Attack">
      <Class>Equipment</Class>
      <Item/>
      <Texture>
         <File>lofiObj3</File>
         <Index>0x488</Index>
      </Texture>
      <SlotType>9</SlotType>
      <Tier>6</Tier>
      <Description>{equip.A_huge,_flawless_spinel_set_in_a_stunningly_beautiful_gold_}</Description>
      <ActivateOnEquip stat="20" amount="9">IncrementStat</ActivateOnEquip>
      <BagType>4</BagType>
      <FameBonus>5</FameBonus>
      <feedPower>325</feedPower>
      <DisplayId>{equip.Ring_of_Unbound_Attack}</DisplayId>
   </Object>