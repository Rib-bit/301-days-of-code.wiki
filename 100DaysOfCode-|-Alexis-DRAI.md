# 100 Days of Code - Next : 100DaysOfCode R1.2 : Complete Java Masterclass (by T. Buchalka)
### 100DaysOfCode | Round 1.1 | Days 1 to 47 | Alexis DRAI
### *14-26th September, 2018* 
I have dire news. Disaster struck, in the night between 15 and 16 September. It struck my laptop. Its screen, to be specific. If that doesn't sound too bad, just wait; it gets worse. I don't quite understand what happened actually, so maybe laying it down in text will help me uncover the truth.  

I attempted to diagnose the laptop visually, and figured that the backlight was out of order. I could shine a torch on the screen and see my GUI, the OS was still working, etc. The backlight went out suddenly, as far as I can tell. So it was probably not the backlight itself, rather the inverter or the cable. Now, the screen plastic case had been broken a few years ago, no damage other than superficial, but some cables were exposed. I had dismantled the thing and reinforced it a few times; and the last time I did that, I left a cable exposed. I then took the laptop with me on a weekend in the countryside, to keep working on 100DaysOfCode. And the aforementioned tragedy occurred. Naturally, I identified the cable sticking out as the likely culprit, since it would likely have been worn and twisted just by folding the laptop.  

When I got back, I unscrewed the screen, took it off, and disconnected the few cables that linked it to the motherboard. I dusted and cleaned inside as I went. I plugged the functioning laptop half to a desktop monitor, and it worked. Great, right? The only problem was... I had unplugged the WiFi antenna, not realising that that was what it was, connected as it was to the laptop screen. The laptop worked, but wasn't getting any signal. My better half had expressed the view that that particular cable was probably the antenna, and now I had evidence suggesting that she was right.  

I opened the laptop again, plugged the antenna, closed it, and booted it up; the desktop monitor couldn't detect the laptop anymore. Super weird, right? I booted the laptop again, tried unplugging and plugging the screen back in, no change. Okay, what if I remove the antenna, will I get a visual but no WiFi signal, like before? Nope, nothing. What if I plug the original, broken screen back in, to see if I get a visual, albeit without backlight? Nothing. After a few tests like that, and a few rounds of taking the laptop apart and putting it back together, it wouldn't even boot anymore. I know I forgot to turn the laptop off before opening it at least once. It seems likely I broke something, caused it to short or something.  

So there, no more laptop. I don't know what is broken, beyond the screen, and I don't really have the tools to test all the important parts. Yet. I'll get a good multimeter soon, and I'll see if I can resurrect that old husk and install Linux on it or whatever. For now, since I can't boot from the HDD, I'll assume I managed to wipe it or damage it. Maybe the motherboard still works. Holy crap, I just need to plug another, working 2.5" HDD to the motherboard and give it a try! Stay tuned.  

* Edit: it does not appear to be only the HDD. It might be that the HDD is fine, but I doubt it since I tried to use it on another laptop and couldn't boot the OS from it. I'm gonna use a SATA/USB cable to perform further tests as soon as I get it delivered to me. So the HDD is very likely wiped or damaged, but the defunct laptop refuses to boot even with a different HDD. Granted, that second HDD may also be damaged, but it seems unlikely. When the laptop is plugged to the wall socket, the LED indicating that it is charging lights up, so I assume the power supply is OK. I am wondering whether the motherboard simply doesn't interface correctly anymore with some component(s), and/or whether some component(s) may be "fried." Feels like, with enough documentation on the hardware, a precise multimeter, and that cable I'm waiting for, I should be able to figure that out in a day. Stay tuned!

Pros: that gives me a good reason to build a good desktop PC from a custom list of parts. It'll obviously have much more computing power, more RAM, better cooling solutions, greater maintenance options, and I can perform more upgrades in the future than I ever could on a laptop. Plus, I get a break from coding, which... is probably a con. The pro would be that I can read about the process of developing, different programming languages, and broaden my knowledge of the field in general, since I can no longer actively work on Java particulars. I even started learning Mandarin Chinese, Swedish, Italian, Spanish, German, and Japanese! And desktops need desks, so I'll need to finally get around to getting an actual desk to work at, maybe with an ergonomic chair; and my body would really appreciate that.  

Cons: I can no longer actively work on Java particulars. I stopped my 100DaysOfCode challenge before day 50. I walk around in my apartment waiting for my PC parts to come through the mail, or waiting for the check at the end of the month to order the more expensive ones. 

### *13th September, 2018*
Day 47! 182/381 through my Java course. Last challenge on the Collections interface. I had more trouble implementing the instructor's version of the solution than my own; forgot to make a copy of the base classes beforehand, and some of my code sneaked into his code. Tomorrow, I start working with JavaFX!  

Pro: Practiced debugging with a whole lot of System.out.println() and some thought experiments; if I was this or that variable, where would I be led to, and how would I change, with this or that method call?  

Con: Introduced bugs in the first place, by being forgetful and then trying to cut corners. I need to cut back on cutting back on coffee ^^'
***
Coding session 00AM-6AM
1. [Sorted Set - Challenge - Item](https://github.com/Rib-bit/100-days-of-code/blob/master/StockItem.java)
2. [Sorted Set - Challenge - List](https://github.com/Rib-bit/100-days-of-code/blob/master/StockList.java)
3. [Sorted Set - Challenge - Basket](https://github.com/Rib-bit/100-days-of-code/blob/master/ShoppingBasket.java)
4. [Sorted Set - Solution - Item](https://github.com/Rib-bit/100-days-of-code/blob/master/StockItemTim.java)
5. [Sorted Set - Solution - List](https://github.com/Rib-bit/100-days-of-code/blob/master/StockListTim.java)
6. [Sorted Set - Solution - Basket](https://github.com/Rib-bit/100-days-of-code/blob/master/ShoppingBasketTim.java)
7. [Sorted Set - Solution - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/SortedCollectionsMain.java)
### *12th September, 2018*
Day 46! 174/381 through my Java course. Sets everywhere, with Maps on top. I'll try to point out the best and worst (as far as personal performance is concerned) in each session, from now on.  

Pro: I paused the video to turn descriptions of what we're about to do into small challenges, thus learning through experiments before checking the solution.  

Con: but overlooked a simple solution that I knew about : casting. General tendency to over-complicate things?
***
Coding session 9PM-5AM
1. [Set - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/SetMainAgain.java)
2. [Set - Example](https://github.com/Rib-bit/100-days-of-code/blob/master/HeavenlyBodyAgain.java)
3. [Set - Inheritance - Super](https://github.com/Rib-bit/100-days-of-code/blob/master/Chipmunk.java)
4. [Set - Inheritance - Sub](https://github.com/Rib-bit/100-days-of-code/blob/master/Pikachu.java)
5. [Set - Inheritance - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/SetMainThreeTheReturn.java)
6. [Set - Symmetry](https://github.com/Rib-bit/100-days-of-code/blob/master/SymmetrySetMain.java)
7. [Set - Challenge - Super](https://github.com/Rib-bit/100-days-of-code/blob/master/HeavenlyBodyChallenge.java)
8. [Set - Challenge - Sub1](https://github.com/Rib-bit/100-days-of-code/blob/master/Star.java)
9. [Set - Challenge - Sub2](https://github.com/Rib-bit/100-days-of-code/blob/master/Planet.java)
10. [Set - Challenge - Sub3](https://github.com/Rib-bit/100-days-of-code/blob/master/Satellite.java)
11. [Set - Challenge - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/SetChallenge.java)
### *11th September, 2018*
Day 45! 166/381 through my Java course. Still in the Collections interface, I spent this evening working on Set and HashSet. Quite interesting how we can forego the ordering features and improve speed. 
***
Coding session 10PM-3.30AM
1. [Set - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/SetMain.java)
2. [Set - Example](https://github.com/Rib-bit/100-days-of-code/blob/master/HeavenlyBody.java)
### *10th September, 2018*
Day 44! 163/381 through my Java course. Maps, specifically HashMaps. Got started on a simple text based exploring game, using substring() and split() to 'interpret' player input. More work done today, I'd like to keep it up and get back to one challenge a day. Over and out.
***
Coding session 10PM-1.30AM
1. [Map - Example](https://github.com/Rib-bit/100-days-of-code/blob/master/MapProgram.java)
2. [Map - Challenge - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/AdventureGameMain.java)
3. [Map - Challenge - Location class](https://github.com/Rib-bit/100-days-of-code/blob/master/Location.java)
### *9th September, 2018*
Day 43! 159/381 through my Java course. Comparable vs Comparator, and I went off rail. I took the instructor's template and elaborated on it for fun, basically, adding states and behaviours and tuning them in accordance with the entertainment industry traditions. I'll try to focus more on the topic at hand tomorrow; this was fun, but time consuming.
***
Coding session 11PM-4AM
1. [Comparator - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/CollectionsMainComp.java)
2. [Comparator - Example](https://github.com/Rib-bit/100-days-of-code/blob/master/TheaterComp.java)
### *8th September, 2018*
Day 42! 158/381 through my Java course. Taking a long look at the Collections framework, its limitations and the possibilities it offers. binarySearch, sort, compareTo, shuffle, reverse, copy... More tomorrow.
***
Coding session 5PM-7.30PM & 10.30PM-00AM
1. [Collections - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/CollectionsMain.java)
2. [Collections - Example](https://github.com/Rib-bit/100-days-of-code/blob/master/Theater.java)
### *7th September, 2018*
Day 41! 155/381 through my Java course. Today, I reviewed access modifiers, and covered for the 'final' and 'static' keyword. No longer shall I switch them around aimlessly when my IDE screams at me!  

Some Codewars kata coming up
***
Coding session 9.30PM-1AM
1. [Access modifiers](https://github.com/Rib-bit/100-days-of-code/blob/master/AccessModifiers.java)
2. [Access modifiers - Example](https://github.com/Rib-bit/100-days-of-code/blob/master/Accessible.java)
3. [Final & static - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/FinalMain.java)
4. [Static - Account](https://github.com/Rib-bit/100-days-of-code/blob/master/Account.java)
5. [Final - Example](https://github.com/Rib-bit/100-days-of-code/blob/master/FinalExample.java)
6. [Final - Password](https://github.com/Rib-bit/100-days-of-code/blob/master/Password.java)
7. [Final - ExtendedPassword](https://github.com/Rib-bit/100-days-of-code/blob/master/ExtendedPassword.java)
8. [Final & static - SIB](https://github.com/Rib-bit/100-days-of-code/blob/master/SIBTest.java)  

Coding session 1AM-3AM
1. [Squares and rectangle](https://www.codewars.com/kata/5a62da60d39ec5d947000093)
2. [Square every digit](https://www.codewars.com/kata/546e2562b03326a88e000020)
### *6th September, 2018*
Day 40! 151/381 through my Java course. Scope. I know, pretty vague, right? But again, clarifying those things is always at least a little helpful. Thus far, I had been working with the JavaScript knowledge I had, and it had worked out fairly well, but knowing more about how scope works when different classes are involved makes me feel more rational when I code. 
***
Coding session 3PM-7PM
1. [Scope - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/ScopeMain.java)
2. [Scope - Notes & Example](https://github.com/Rib-bit/100-days-of-code/blob/master/ScopeCheck.java)
3. [Scope - Challenge](https://github.com/Rib-bit/100-days-of-code/blob/master/X.java)
4. [Scope - Solution](https://github.com/Rib-bit/100-days-of-code/blob/master/XTim.java)
### *5th September, 2018*
Day 39! I did some Kata on Codewars.com today, instead of the usual Udemy stuff. I'm not sure what to think about the website yet, but the exercises are interesting in that they challenge me somewhat but are manageable. I think what's most interesting there, is bug squishing in small programs. That's a good skill to get, right? A good start at least.
***
Coding session 5PM-8PM & 11PM-2AM
1. [Building with cubes](https://www.codewars.com/kata/5592e3bd57b64d00f3000047)
2. [Multiples of 3 or 5](https://www.codewars.com/kata/514b92a657cdc65150000006)
3. [Sorting the odd](https://www.codewars.com/kata/578aa45ee9fd15ff4600090d)
### *4th September, 2018*
Day 38! 148/381 through my Java course. Yesterday was a day off for me. Naming conventions, followed by packages and libraries handling. Pretty cool actually; it may not sound like much, but it's nice to finally learn more about those things. More note taking than coding, but I still managed to move my fingers about for a few hours.
***
Coding session 9.30PM-2AM
1. [Naming conventions](https://github.com/Rib-bit/100-days-of-code/blob/master/ConventionsNotes.java)
2. [Libraries](https://github.com/Rib-bit/100-days-of-code/blob/master/MyWindow.java)
3. [Packages](https://github.com/Rib-bit/100-days-of-code/blob/master/Series.java)
### *2nd September, 2018*
Day 37! 143/381 through my Java course. Today felt easier, probably because the topic at hand was less challenging. Generic types seem obviously useful and reasonably easy to use. I move on to naming conventions tomorrow, among other things I'm sure. As a Languages major, I'd say that learning to handle syntax is a faster process for me.
***
Coding session 10PM-1.30AM
1. [Generics - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/GenericsMain.java)
2. [Generics - Athlete](https://github.com/Rib-bit/100-days-of-code/blob/master/Athlete.java)
3. [Generics - FootballPlayer](https://github.com/Rib-bit/100-days-of-code/blob/master/FootballPlayer.java)
4. [Generics - BaseballPlayer](https://github.com/Rib-bit/100-days-of-code/blob/master/BaseballPlayer.java)
5. [Generics - SoccerPlayer](https://github.com/Rib-bit/100-days-of-code/blob/master/SoccerPlayer.java)
6. [Generics - Team](https://github.com/Rib-bit/100-days-of-code/blob/master/Team.java)
7. [Generics - Challenge - LeagueTable](https://github.com/Rib-bit/100-days-of-code/blob/master/LeagueTable.java)
8. [Generics - Solution - League](https://github.com/Rib-bit/100-days-of-code/blob/master/League.java)
9. [Generics - Solution - GenericsChallengeMain](https://github.com/Rib-bit/100-days-of-code/blob/master/GenericsChallengeMain.java)

### *1st September, 2018*
Day 36! 138/381 through my Java course. So, I kept hacking at the 'make your own LinkedList' challenge, using abstract classes. Let's just say the requirements were way more confusing than the topic itself. I managed to do what I wanted to do, but that's not what I was supposed to do precisely. You may compare my code to the instructor's, but basically I made an basic array into a linked list with auto-sorting, and Tim made a class into a linked list with auto-sorting. And I stopped before adding deletion, after getting stuck on binary search to avoid looping through the array ^^' which was another misunderstanding; I now know what was meant by binary search tree and, oh boy! really interesting I think, but I don't understand it enough to say.  

What a beautiful mess...
***
Coding session 4PM-6PM & 9.30PM-00AM
1. [Abstract classes - Challenge - Main ](https://github.com/Rib-bit/100-days-of-code/blob/master/AbstractChallengeMain.java)
2. [Abstract classes - Challenge - Food](https://github.com/Rib-bit/100-days-of-code/blob/master/Food.java)
3. [Abstract classes - Challenge - FoodItem](https://github.com/Rib-bit/100-days-of-code/blob/master/FoodItem.java)
4. [Abstract classes - Challenge - GroceryList](https://github.com/Rib-bit/100-days-of-code/blob/master/GroceryList.java)
5. [Abstract classes - Solution - ListItem](https://github.com/Rib-bit/100-days-of-code/blob/master/ListItem.java)
6. [Abstract classes - Solution - Node](https://github.com/Rib-bit/100-days-of-code/blob/master/Node.java)
7. [Abstract classes - Solution - NodeList](https://github.com/Rib-bit/100-days-of-code/blob/master/NodeList.java)
8. [Abstract classes - Solution - MyLinkedList](https://github.com/Rib-bit/100-days-of-code/blob/master/MyLinkedList.java)
9. [Abstract classes - Solution - SearchTree](https://github.com/Rib-bit/100-days-of-code/blob/master/SearchTree.java)
### *31st August, 2018*
Day 35! Plenty of Java today, but I'll post the files tomorrow. That's because I wasn't able to finish today's challenge. Had a tough time focusing, kept typing instead of getting back to it after a rest. I might have been able to do it, I don't know. Challenge is basically creating a class that emulates the LinkedList class' behaviour. The binary search tree part has given me more trouble than I thought it would, some details feel hard to nail down.
***
Coding session 4PM-8PM & 11PM-5.30PM  
Files will be posted tomorrow, provided I can finish this off.
### *30th August, 2018*
Day 34! No Java today. I know, I know. I had a long look at Python instead - basic syntax, operators, control flow statements, inputs and outputs.  

The interview was a bit disappointing, not for what I applied for. Staff was a bit too relax, yet rather pushy at the same time; it was weird. I think I'll be sticking to  e-learning for a while longer.
***
Coding session 2PM-5PM  
1. Progate - Pyhton Study I
### *29th August, 2018*
Day 33! 135/381 through my Java course. Abstract classes, and another look at Interfaces today. I guess I'll have a look at anonymous classes and local classes some time this week. I'll need to check out Binary Search Trees as well, for tomorrow's challenge. I mostly took note and tested some code today; for a good 3 hours though.  

Tomorrow is also when I have another interview with a headhunting agency; seems like the skills I am learning really are a commodity. I'd love to train with professionals, once I feel like I can follow what's going on!
***
Coding session 9PM-0.30AM
1. [Abstract classes](https://github.com/Rib-bit/100-days-of-code/blob/master/AbstractMain.java)
2. [Abstract classes - Animal](https://github.com/Rib-bit/100-days-of-code/blob/master/Animal.java)
3. [Abstract classes - Dog](https://github.com/Rib-bit/100-days-of-code/blob/master/Dog.java)
4. [Abstract classes - Bird](https://github.com/Rib-bit/100-days-of-code/blob/master/Bird.java)
5. [Abstract classes - Parrot](https://github.com/Rib-bit/100-days-of-code/blob/master/Parrot.java)
6. [Abstract classes - Penguin](https://github.com/Rib-bit/100-days-of-code/blob/master/Penguin.java)
7. [Abstract classes - CanFly](https://github.com/Rib-bit/100-days-of-code/blob/master/CanFly.java)
### *28th August, 2018*
Day 32! 132/381 through my Java course. Nested classes were on today's menu. Rather tasty actually, I think I like inner classes. We'll see how it goes with anonymous classes and local classes later on.  

I also checked out Golang (Google's own programming language) a little on Progate (a free online learning platform), and I must say I like the few examples I've seen. Everything in Go seems to flow from a golden rule that would sound like this: 'Keep it simple.' Which works well with what I've seen of Progate so far. Cool finds.
***
Coding session 1PM-4PM
1. Progate - Go Study I - More to come...
***
Coding session 8PM-0.30AM
1. [Nested classes](https://github.com/Rib-bit/100-days-of-code/blob/master/NestedClassesMain.java)
2. [Nested classes - Gearbox](https://github.com/Rib-bit/100-days-of-code/blob/master/Gearbox.java)
3. [Nested classes - Button](https://github.com/Rib-bit/100-days-of-code/blob/master/Button.java)
4. [Nested classes - Challenge - SongIPod](https://github.com/Rib-bit/100-days-of-code/blob/master/SongIPod.java)
5. [Nested classes - Challenge - AlbumIPod](https://github.com/Rib-bit/100-days-of-code/blob/master/AlbumIPod.java)
6. [Nested classes - Challenge - IPod](https://github.com/Rib-bit/100-days-of-code/blob/master/IPod.java)
7. [Nested classes - Challenge - IPod Main](https://github.com/Rib-bit/100-days-of-code/blob/master/IPodMain.java)
8. [Nested classes - Solution - AlbumTim](https://github.com/Rib-bit/100-days-of-code/blob/master/AlbumTim.java)
***
Coding session 2AM-4AM
1. Progate - Command Study I 
2. Progate - Git Study I
### *27th August, 2018*
Day 31! 129/381 through my Java course. Interfaces have so much depth, so many possibilities. The challenge was worded a bit strangely though, I'm not surprised it took me hours, but I am surprised that I got a lot of it right. 
***
Coding session 5PM-7PM & 8.30PM-00AM
1. [Interfaces](https://github.com/Rib-bit/100-days-of-code/blob/master/Interfaces.java)
2. [Interfaces - Challenge](https://github.com/Rib-bit/100-days-of-code/blob/master/InterfacesChallengeMain.java)
3. [Interfaces - ISaveable](https://github.com/Rib-bit/100-days-of-code/blob/master/ISaveable.java)
4. [Interfaces - Weapon](https://github.com/Rib-bit/100-days-of-code/blob/master/Weapon.java)
5. [Interfaces - Armour](https://github.com/Rib-bit/100-days-of-code/blob/master/Armour.java)
6. [Interfaces - Shield](https://github.com/Rib-bit/100-days-of-code/blob/master/Shield.java)
7. [Interfaces - Solution - Challenge](https://github.com/Rib-bit/100-days-of-code/blob/master/InterfacesChallengeMainTim.java)
8. [Interfaces - Solution - ISaveable](https://github.com/Rib-bit/100-days-of-code/blob/master/ISaveableTim.java)
9. [Interfaces - Solution - Player](https://github.com/Rib-bit/100-days-of-code/blob/master/PlayerTim.java)
10. [Interfaces - Solution - Monster](https://github.com/Rib-bit/100-days-of-code/blob/master/MonsterTim.java)
### *26th August, 2018*
Day 30! 125/381 through my Java course. LinkedList challenge overcome. Funny how sleeping on it can help sometimes. In my hours of hacking at it, I must have deleted a line by mistake, and it took me taking a fresh look at the code to notice something was missing in the listIterator switch block. As far as I can tell before checking out the solution, I got the LinkedList, the ArrayList, the instantiation and the encapsulation right. Before sundown.  

I shall take notes and type down the whole solution as suggested by the instructor, and probably call it a day there. Sunday is scavenging day ^^ Tomorrow, session 10 starts: Inner and Abstract Classes & Interfaces.
***
Coding session 4PM-6PM & 9.30PM-00AM
1. [LinkedList - Song](https://github.com/Rib-bit/100-days-of-code/blob/master/Song.java)
2. [LinkedList - Album](https://github.com/Rib-bit/100-days-of-code/blob/master/Album.java)
3. [LinkedList - Walkman](https://github.com/Rib-bit/100-days-of-code/blob/master/Walkman.java)
4. [LinkedList - PlaylistTest](https://github.com/Rib-bit/100-days-of-code/blob/master/PlaylistTest.java)
4. [LinkedList - Solution - Song](https://github.com/Rib-bit/100-days-of-code/blob/master/SongTim.java)
4. [LinkedList - Solution - Album](https://github.com/Rib-bit/100-days-of-code/blob/master/AlbumTim.java)
4. [LinkedList - Solution - Walkman](https://github.com/Rib-bit/100-days-of-code/blob/master/WalkmanTim.java)
### *25th August, 2018*
Day 29! Still 121/381 through my Java course. LinkedList is kicking my butt here. I've been hacking at the challenge for about twelve hours, bent on finding things out by myself rather than check the solution or look for tools I haven't been introduced to yet.  

That may seem unreasonable, and I'll be the first to say it feels bad to spend a day with no progress on my course, but it's not time lost. I'm trying things out, handling data and objects, and learning a lot. It turns out the extra requirements I invented for the challenge actually might make it impossible for me to solve with my current tools. 
 
Tomorrow, I roll back on those extra requirements, try to get the playList working, and. Do. It. Not checking the solution; I'm studying, not working. I'm spending more time on this, but again, I'm learning more this way.
***
Coding session 4PM-6.30PM & 10PM-3AM
1. LinkedList Hackathon - nothing worth uploading, I think.
### *24th August, 2018*
Day 28! 121/381 through my Java course. Moving on to LinkedList, added onto the rest of the arrays and objects handling I've been doing. I was all over the place on this one; I don't think LinkedLists are an issue at the moment, but I feel like I don't quite have a handle on ArrayLists. I'll give it another shot tomorrow of course, but will probably review the relevant files beforehand.
***
Coding session 6PM-9PM & 00AM-4AM
1. [LinkedList - Notes](https://github.com/Rib-bit/100-days-of-code/blob/master/LinkedListNotes.java)
2. [LinkedList - Demo](https://github.com/Rib-bit/100-days-of-code/blob/master/LinkedListDemo.java)
3. [LinkedList - Challenge - Draft](https://github.com/Rib-bit/100-days-of-code/blob/master/LinkedListChallengeDraft.java)
4. [LinkedList - Challenge - Album (Class overwritten on Day 30)](https://github.com/Rib-bit/100-days-of-code/blob/master/Album.java)
5. [LinkedList - Challenge - Song (Class overwritten on Day 30)](https://github.com/Rib-bit/100-days-of-code/blob/master/Song.java)
### *23rd August, 2018*
Day 27! 118/381 through my Java course. More ArrayList and encapsulation, with a bit of autoboxing and unboxing on top. I have been looking out harder for duplicated code. This time my code looked a lot like the intructor's at the end. Still loving Java, and still feeling unfettered after doubling my RAM. Got to keep moving!
***
Coding session 5.30PM-8PM & 11PM-3AM
1. [Autoboxing and unboxing](https://github.com/Rib-bit/100-days-of-code/blob/master/Autoboxing.java)
2. [Banking Challenge - Customer](https://github.com/Rib-bit/100-days-of-code/blob/master/Customer.java)
3. [Banking Challenge - Branch](https://github.com/Rib-bit/100-days-of-code/blob/master/Branch.java)
4. [Banking Challenge - Bank](https://github.com/Rib-bit/100-days-of-code/blob/master/Bank.java)
5. [Banking Challenge Solution - Customer](https://github.com/Rib-bit/100-days-of-code/blob/master/CustomerTim.java)
6. [Banking Challenge Solution - Branch](https://github.com/Rib-bit/100-days-of-code/blob/master/BranchTim.java)
7. [Banking Challenge Solution - Bank](https://github.com/Rib-bit/100-days-of-code/blob/master/BankTim.java)
### *22nd August, 2018*
Day 26! 114/381 through my Java course. ArrayList, encapsulation, wrapping up challenge. Cool stuff, some success, a little too much duplicated code. I need to think ahead before I start typing. Hoping it'll come more easily with practice.  
On a more material note, I just upgraded my RAM on the old laptop. It sure feels great to be able to open chrome and do some research while my IDE is still open!
***
Coding session 11PM-4AM
1. [ArrayList Challenge - Contacts](https://github.com/Rib-bit/100-days-of-code/blob/master/Contacts.java)
2. [ArrayList Challenge - MobilePhone](https://github.com/Rib-bit/100-days-of-code/blob/master/MobilePhone.java)
3. [ArrayList Solution - Contacts](https://github.com/Rib-bit/100-days-of-code/blob/master/ContactsTim.java)
4. [ArrayList Solution - MobilePhone](https://github.com/Rib-bit/100-days-of-code/blob/master/MobilePhoneTim.java)
5. [ArrayList Solution - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/MobilePhoneTimMain.java)
### *21st August, 2018*
Day 25! 110/381 through my Java course. Worked some more on the ArrayList class, and did some extra work on encapsulation in that context. I need to turn in for the night, lest I doze off while typing. I'll try to get some serious work done tomorrow, though.
***
Coding session 1AM-2.30AM
1. [ArrayList - GroceryList - Encapsulated and enhanced](https://github.com/Rib-bit/100-days-of-code/blob/master/GroceryListEncaps.java)
2. [ArrayList - GroceryList - Main](https://github.com/Rib-bit/100-days-of-code/blob/master/GroceryListMain.java)
### *20th August, 2018*
Day 24! 108/381 through my Java course. Thank Oracle for the ArrayList class! I've been talking about useful, optimized inbuilt methods, and now I get all that I wished for. I think I like it.
***
Coding session 10.30PM-1AM
1. [Arrays - Reverse](https://github.com/Rib-bit/100-days-of-code/blob/master/ArrayReverse.java)
2. [Arrays - Resize](https://github.com/Rib-bit/100-days-of-code/blob/master/ArrayResize.java)
3. [ArrayList - GroceryList](https://github.com/Rib-bit/100-days-of-code/blob/master/GroceryList.java)
### *19th August, 2018*
Day 23! 106/381 through my Java course. Arrays aren't that scary, I just tend to get mixed up with scope when using loops within loops - and there's a lot of inbuilt methods that can change the game, so many that I often don't know about them.
***
Coding session 4PM-6PM
1. [Arrays - Recap](https://github.com/Rib-bit/100-days-of-code/blob/master/ArraysRecap.java)
2. [Reference types / value types](https://github.com/Rib-bit/100-days-of-code/blob/master/ReferenceVsValueTypes.java)
3. [Minimum element challenge](https://github.com/Rib-bit/100-days-of-code/blob/master/MinElementChallenge.java)  
Sunday evening means... Scavenging session! not-too-old electronic parts, come on! 
### *18th August, 2018*
Day 22! 103/381 through my Java course. I certainly feel that it's taking me longer to get through the note-taking and exercises than it used to at the beginning. First contact with arrays (except the practice I got with JavaScript), it's exciting to see progress, even painful progress. Tonight didn't go too swimmingly, I insisted again on not doing research and trying to solve the problem with what's in my head only.
***
Coding session 11PM-4.30AM
1. [Arrays - Arrays](https://github.com/Rib-bit/100-days-of-code/blob/master/Arrays.java)
1. [Arrays - Array challenge](https://github.com/Rib-bit/100-days-of-code/blob/master/ArrayChallenge.java)
1. [Arrays - Array challenge draft (ouch)](https://github.com/Rib-bit/100-days-of-code/blob/master/ArrayChallengeDraft.java)
### *17th August, 2018*
Day 21! 101/381 through my Java course. I spent the better part of the day working on hardware, as an acquaintance has asked me to bypass their password and do some troubleshooting on an old laptop. Late night coding ensued, with a "OOP Master challenge." The challenge was in implementing everything I'd learnt about OOP in one example, and it was indeed quite interesting. I erred on the side of not using setters for instance, and later found out that the instructor did, thus sticking more closely to the instructions. I need to learn more before I can assess the importance of this detail. Cool stuff though.
***
Hardware and research session 3PM-6.30PM
1. Cracking vs. removing a password using software
2. Device manager, task manager, program removal and updates
3. Diagnosing the components real quick with performance monitor
***
Coding session 00AM-5AM
1. [OOP Mastery - Tests](https://github.com/Rib-bit/100-days-of-code/blob/master/BurgerTests.java)
2. [OOP Mastery - Hamburger](https://github.com/Rib-bit/100-days-of-code/blob/master/Hamburger.java)
3. [OOP Mastery - Healthy Burger](https://github.com/Rib-bit/100-days-of-code/blob/master/HealthyBurger.java)
4. [OOP Mastery - Deluxe Burger](https://github.com/Rib-bit/100-days-of-code/blob/master/DeluxeBurger.java)
### *16th August, 2018*
Day 20! 99/381 through my Java course. I worked on polymorphism for a couple of hours, but I need to do some extra research. The exercises themselves seemed straightforward, but I wouldn't be really able to point out confidently which statements illustrate the use of polymorphism, except for the method overriding.
***
Coding session 5.30PM-8.30PM
1. [Polymorphism - Movies](https://github.com/Rib-bit/100-days-of-code/blob/master/Polymorphism.java)
1. [Polymorphism - Car (challenge)](https://github.com/Rib-bit/100-days-of-code/blob/master/Car.java)
### *15th August, 2018*
Day 19! 97/381 through my Java course. Took my time with this one - encapsulation. Seems rather obvious, no doubt I'll get some of it wrong some day, and maybe learn from that mistake. I polished my Printer class for a few hours, experimenting with Java and IntelliJ's functionalities.
***
Coding session 6PM-7PM & 11PM-3.30AM
1. [Encapsulation - Tests](https://github.com/Rib-bit/100-days-of-code/blob/master/TestsEncapsulation.java)
2. [Encapsulation - Player](https://github.com/Rib-bit/100-days-of-code/blob/master/Player.java)
3. [Encapsulation - PlayerEnhanced](https://github.com/Rib-bit/100-days-of-code/blob/master/PlayerEnhanced.java)
4. [Encapsulation - Printer](https://github.com/Rib-bit/100-days-of-code/blob/master/Printer.java)
### *14th August, 2018*
Day 18! 95/381 through my Java course. Today was composition, which clarified a lot of things actually. I felt constrained when practicing instancing with inheritance only, and this felt a lot better. Positive stuff all around.
***
Coding session 10PM-00AM.
1. [Composition - Tests](https://github.com/Rib-bit/100-days-of-code/blob/master/Tests.java)
2. [Composition - PC](https://github.com/Rib-bit/100-days-of-code/blob/master/PC.java)
3. [Composition - Case](https://github.com/Rib-bit/100-days-of-code/blob/master/Case.java)
4. [Composition - Monitor](https://github.com/Rib-bit/100-days-of-code/blob/master/Monitor.java)
5. [Composition - Motherboard](https://github.com/Rib-bit/100-days-of-code/blob/master/Motherboard.java)
6. [Composition - Dimensions](https://github.com/Rib-bit/100-days-of-code/blob/master/Dimensions.java)
7. [Composition - Resolution](https://github.com/Rib-bit/100-days-of-code/blob/master/Resolution.java)
8. [Composition - Room](https://github.com/Rib-bit/100-days-of-code/blob/master/Room.java)
9. [Composition - Living room](https://github.com/Rib-bit/100-days-of-code/blob/master/LivingRoom.java)
10. [Composition - Plant](https://github.com/Rib-bit/100-days-of-code/blob/master/Plant.java)
11. [Composition - Table](https://github.com/Rib-bit/100-days-of-code/blob/master/Table.java)
12. [Composition - Drawer](https://github.com/Rib-bit/100-days-of-code/blob/master/Drawer.java)
### *13th August, 2018*
Day 17! 25% through my Java course. Static vs. instance methods and variables for starters, followed by a challenge on inheritance.
***
Coding session 11.30PM-4AM.
1. [Static & instance methods](https://codeshare.io/5D7wmm)
2. [Static & instance variables](https://codeshare.io/5g4EdV)
3. [Inheritance](https://codeshare.io/aVOQY6)
4. [Inheritance](https://codeshare.io/2EV9lN)
5. [Inheritance](https://codeshare.io/5My3YR)
6. [Inheritance](https://codeshare.io/axZEwX)
### *12th August, 2018*
Day 16! 24% through my Java course. On today's menu : inheritance, various definitions, this vs. super, and method overloading vs. overriding.
***
Coding session 10PM-2AM.
1. [Inheritance - Animal](https://codeshare.io/2EVXjK)
2. [Inheritance - Dog](https://codeshare.io/5RyoVB)
3. [Inheritance - Fish](https://codeshare.io/aJywV6)
4. [Reference, Object, Instance, and Class - House](https://codeshare.io/5XvXVl)
5. [this vs. super - Goomba](https://codeshare.io/5OZ8VA)
6. [this vs. super - SuperGoomba](https://codeshare.io/5Q7bB7)
7. [this() vs. super() - Rectangle](https://codeshare.io/G6lBeg)
8. [this() vs. super() - Shape](https://codeshare.io/5w3bLK)
9. [Method overloading vs. method overriding](https://codeshare.io/29rB8K)
### *11th August, 2018*
Day 15! 22% through my Java course. Trudging along, having fun with it though. Today's session was dedicated to constructors and classes. I learned some useful heuristics, and got a better handle on the 'this' keyword and the possibilities it opens up.
***
Coding session 11PM-1AM.
1. [Constructors](https://codeshare.io/2EVXPo)
2. [Constructors](https://codeshare.io/axZobP)
### *10th August, 2018*
Day 14! 22% through my Java course; baby steps. The reason is that I've been learning about the IntelliJ Integrated Development Environment. It appears necessary until I understand better how packages can be set up manually with N++. Anyway, I find good reasons for doing things manually, and I also want to learn how to use an IDE, so I'm winning either way.
***
Learning session 5PM-7PM.
1. Editor basics
2. Code completion
3. Refactorings
4. Code assistance
5. Navigation  
***
Coding session 1AM-2.30AM. Getting started with classes used in constructing new instances of an object. It feels good to start tackling OOP.
1. [Classes](https://codeshare.io/ayZbee)
### *9th August, 2018*
Day 13! 21% through my Java course. It's becoming more and more interesting, and I'm getting to do stuff that seemed way above my skills a few days ago. I find the 100DaysOfCode community generally pleasant and encouraging. 
***
Coding session 9.30PM-11PM.
1. [Min and max input challenge](https://codeshare.io/29rxo8)  
Thus starts the next session - Object-Oriented Programming. One issue : I'm using Notepad++ to write, compile and execute my Java programs, and I cannot figure out how to use packages with N++ yet. After doing some research, I decided to just go ahead and start using an IDE, and tune it so my weak CPU doesn't start emitting smoke ^^'. Tomorrow, I learn about IntelliJ IDEA!
### *8th August, 2018*
Day 12! How  I missed Tim's dulcet tones and springy Australian accent after these last three days! Today, more data handling, specifically parsing values from strings, juggling with statements to get desired results, and introducing interactivity with the user.
***
Coding session 4.30PM-8PM & 10PM-4AM.
1. [Parsing values from string](https://codeshare.io/5D7zR3)
2. [Barely overcoming coder's block with this Flour packer](https://codeshare.io/5e4x6A)
3. [Largest prime factor. Not gluten-free (spaghetti code...)](https://codeshare.io/a33qRD)
4. [Diagonal star. Not too bad this time](https://codeshare.io/aJyJ7E)
5. [Reading user input](https://codeshare.io/2KvXo7)
6. [Reading user input challenge](https://codeshare.io/adoWMR)
### *7th August, 2018*
Day 11! I kinda really wanna get rid of these exercises and move on, but I must be patient. Bring it!
***
Coding session 10PM-1.30AM.
1. [Print factors](https://codeshare.io/5Xvdkj)
2. [Perfect numbers](https://codeshare.io/2pYx00)
3. [Number to words](https://codeshare.io/5e4xVr)  
That last one felt rough. Back to coding in the morning for me, I need all of my brain for this if I want to move along at a resonable pace. Almost reached 1/5th of my Java course ^^ I grossly underestimated how much time this would take, but this is good. I'm getting bang for my buck, and learning a *lot.*
### *6th August, 2018*
Day 10! For those wondering, last night's fishing trip didn't yield much. A couple of LEDs to fiddle with, some old software, a boombox and a DivX player. Vintage.  
As for today : Java, Tim Buchalka's exercises. Fun with numbers, methods, and control flow statements; still. Still enjoying it too.
***
Coding session 9.30PM-1AM. Not my best coding session, I keep being bullheaded and trying to come up with the solution to the maths problems, while some may say I could be content with looking up the maths and then coming up with the programming to implement the solution. It would save me time right now - hours - but I would hate to not develop that familiarity with mathematical logic, and then need them some day when I'm coding 'for real', and be slowed down. Plus, I like those 'Aha!' moments that punctuate my studying sessions.
1. [Shared digit](https://codeshare.io/allDMd)
2. [Last digit checker](https://codeshare.io/ayZ8eq)
3. [Greatest common divisor](https://codeshare.io/5ZwrYn)
### *5th August, 2018*
Day 9! I dreamed that I had to put away my clean laundry in order to have my spacecraft's launch sequence execute. I know, right? There was an instructor, and he got my last name completely wrong. When I pointed it out, he changed my first name instead, and got that wrong too. I uhh... Whosoever can come up with a satisfying explanation is welcome to come to my house and eat my delicious oatmeal white chocolate chip cookies. No, please, take the last one as well. They say it's the best one.  
Anyway, coding. Still studying Java, had another look at while statements. After that, 9 exercises to complete. I'll probably be working on those tomorrow. 
***
Coding session 3PM-6.30PM. !!FUN!! with numbers. 
1. [Digit Sum Challenge](https://codeshare.io/aJygLn)
2. [Number Palindrome](https://codeshare.io/5D7Bgp)
3. [First and last digit sum](https://codeshare.io/GA78d8)
4. [Even digit sum](https://codeshare.io/5e4YVl)  
And I'm off to scavenge from "bulky waste", a Sunday tradition ^^ free electronics, come on!
### *4th August, 2018*
Day 8! Rounding up the control flow statements; brushing up on for loops and introducing while and do while. I killed three mosquitoes today. Their blood shall flow freely upon the walls of my domus! If only I could have mosquito slaves to clean it up. Maybe I'll make it a mini ASCII project for day 100, we'll see if I still hate mosquitoes as much by then... Oh, who am I kidding?
***
Coding session 10PM-00AM.
1. [Sum 3 and 5 challenge](https://codeshare.io/aY6RVR)
2. [Sum odd range](https://codeshare.io/2BDjKn)
3. [While and do while](https://codeshare.io/an3rB1)
### *3rd August, 2018*
Day 7! I could use a Java method to demonstrate that, at the end of this day, I will be one whole week into my 100 Days Of Code challenge! Except I might need a better understanding of the language, aaaand to brush up on methods of rigorous mathematical demonstration. Anyway, still working on the different ways to manipulate data through Java methods. While I'm off topic though : if you don't sleep when it's hot and you have a homemade-cookie craving, do you not sleep in real life either? All right, I may get a touch loopy here if I don't get an early night "today", but never fear. As long as my *code* doesn't inherit that very same loopy quality. 
***
Coding session 6.30AM-7.30AM. On to new kinds of statements, and learning more about the adaptability of Java.
1. [Switch](https://codeshare.io/2433yL)  
Coming back to this before the day is over. Good night, World!  
Coding session 2PM-8PM. For loop and switch statement. 
2. [Day of the week challenge](https://codeshare.io/adojdR)
3. [Number in word](https://codeshare.io/aJygWR)
4. [Number of days in month](https://codeshare.io/5Q76le)
5. [For loop](https://codeshare.io/5e4jmA)
### *2nd August, 2018*
Day 6! Playing around a little more with methods. This room is so hot, I hope I'll never work in an office with AC ; otherwise all this torture resilience training will be for naught. Dunno why I feel the need to exaggerate, it's not that bad, really. It'll be sure to keep me up at least ^^
***
Coding session 10.30PM-5.30AM. I hope that counts as "making it a morning thing"...
1. [Method overloading](https://codeshare.io/aY6lDY)
2. [Seconds and minutes challenge](https://codeshare.io/5e44Eb)
3. [Area calculator](https://codeshare.io/5RyyNV)
4. [Minutes to years and days calculator](https://codeshare.io/am33AX)
5. [Int equality printer](https://codeshare.io/5NNNE4)
6. [Playing cat](https://codeshare.io/aY66vm)
### *1st August, 2018*
Day 5! I tried explaining to my grandfather how some of my web apps work. I've been told it's a good exercise, putting it all in layman's terms. Never mind the fact that my grandfather did assembly programming back in the day (he also used to insert punch cards in big ol' compiling machines, which really stirs my imagination for some reason). 
***
Anyhoo, I took that opportunity to do some bug-squishing. My auto-quote web app works as intended now - I mostly added some padding to the "whole" div so that there wouldn't be a white band at the bottom, on larger viewports. And I finished the evening with some of Tim Buchalka's Java exercises.  
Coding session 3PM-4PM & 9.30PM-11.30PM.
1. [Quote-o-matic 1.1](https://codepen.io/Rib-bit/pen/KZXeXR)
2. [Decimal comparator](https://codeshare.io/an3wbE)
3. [Equal sum checker](https://codeshare.io/GbopXV)
4. [Teen number checker](https://codeshare.io/Gq3Koz)
### *31st July, 2018*
Day 4! Toeing the deadline there. I'll endeavour to make it a morning thing when possible.
***
Coding session 11.30PM-02.30AM. I like methods
1. [More methods](https://codeshare.io/G6lD4p)
2. [MegaBytes converter](https://codeshare.io/GLy6Wk)
3. [Barking dog](https://codeshare.io/ayZrJe)
4. [Leap year](https://codeshare.io/2pYe7x)
### *30th July, 2018*
Day 3! Bring. It. Coding in the train this time, no IDE but I'll compile and execute all that when I get home. I hope I'l AaaAaArrrRrgh...  
`boolean battery = false;`  
Also, I'm now coding with a hornet in the room. Putting my Tom Cruise face on.
***
Coding session 6.30PM-8PM & 10.30PM-00.00AM. On today's menu - methods :) some exercises :  
1. [Methods](https://codeshare.io/Gbo7j7)
2. [Methods again](https://codeshare.io/5PgAmd)
### *29th July, 2018*
Day 2! Slow and steady, steady now! Still working on Java basics, a lot of it reminds me of the JavaScript I've learnt. A few thoughts on that :  
pros : it's jogging my memory and walking me through those basics again. And I feel like I'm learning a new language without skipping the less exciting parts, which may be a temptation, but also probably a bad idea ;  
cons : I may unlearn some JS basics in the process, and have to clean up and partition my cranial hard drive before I get back to my first programming language. Fine.
***
Coding session 3PM - 5.30PM: Today, some more coding exercises : 
1. [Keywords and expressions](https://codeshare.io/aY6nlM)
2. [Statements, white space and indenting](https://codeshare.io/5PgPgw)
3. [If keyword and codeblocks](https://codeshare.io/5e4mjK)  
Pizza break. I'll try and not talk about food here, as a general rule, but no promises. Anyway, methods will be handled 
this evening or tomorrow.
### *28th July, 2018*
I'll keep the following entries shorter, but I believe this log could bear a bit of an introduction. You never know, it could be the start of a success story ;) I've been playing around on and off with programming in the past ten years - all the while, studying human languages, working in bars and restaurants, teaching English, hiking, cooking, and playing a bunch of low-res high-content games to satisfy my snobbish gamer itch. Weary of picking up crockery and cash - and being one of the many faces of a get-big-fast corporation - I took much needed, belated measures. In December 2017, I got off that particular boat and made it my goal to learn how to code. I soon got started on FreeCodeCamp's full-stack dev program (FCC has changed since), made a great deal of progress on JS, HTML and CSS, stopped, took care of a few personal things, and got back to it all in July 2018, with a slight twist. I'm trying out Java before I get back to FCC.

Day 1! After a a few days of moving out/in, visiting the doctor's and the bank, and sitting on a dirty plastic chair in a police station for hours before filing a formal complaint against a neighbour of mine, and trying to figure out in my off time why in the world my Notepad++ console positively refused to display the correct Unicode characters ; I've finally dealt with most of all that. I think I need... A vacation? blech. I'll take a Hundred Days of Code, thank you very much. And that's just to start with. So, here I am today, finally able to get moving with my coding. Java is the current priority, then some Angular, and then back to the FCC Curriculum. 
***
Coding session 3.30PM - 7PM: I am still working on the Java basics, and did so today for a few hours. Coding exercises may be seen below : 
1. [Char and boolean](https://codeshare.io/an3X1n)
2. [Strings](https://codeshare.io/2BD6Nx)
3. [Operators](https://codeshare.io/5e4JDJ)