I tinker with things a lot, I'll talk about them on this page. <br>
<br>
2/27/2023 : Oh boy I failed that bad. Socket wouldn't go on, so I turned up the heat on both preheater and gun. Screwed some capacitors on the board, and there's strange brown residue on the board now. I think it's because I forgot to take off the socket cover, which soaked up heat. If I can replace those caps and clean the board I could probably save it, but for now it's going in the do-later pile. Still did learn some valuable lessons along the way. I also have another repair-in-progress, a Dataland R9 270. Memory was shorted to ground, I had a hunch it was a dead module. Picked the closest module to the VRM and desoldered, the balls were melded together. Also removed two other chips just to check, they looked fine. Measured resistance again, got around 90 ohms which is a bit low but I am missing 3 chips ATM. I turned it on, and vcore, PEX, vMem, and VDDCI were all present and good. However, I did strip off some of the solder mask on the pads, so I'll have to fix that first. Current plan is to remove the rest, get new chips, and put them on. IDK if that'll work or not, but eh ok let's try it. I'll also be able to fix the 1660S pads hopefully. Maybe.<br>
<br>
2/23/2023 : Summary of my attempts at stuff this month: Screwed up (again) but removed a pad from the board this time, going to put this away till i get microsoldering equipment. Also acquired a St-862 and big nozzle for it, and successfully removed the socket from my other Z87N-wifi. I did knock two capacitors out of place in the middle of the socket, but I just hot air'd and moved them back, but I also knocked one completely off and on the floor. Spent 20 minutes looking for it, and found it under the table. Then I put some solder paste on each end of the cap and hot air'd it on. Slightly crooked but it should be ok. I also cleaned the pads of the board off. I will be attempting a resoldering soon. <br>
<br>
1/30/2023 : I attempted to put them on but failed epically for the one reballed with solder balls, then I accidentally knocked off the one reballed with paste. That was a week or so ago, haven't had time.<br>
<br>
1/19/2023 : fixed the date below, it used to be 12/30/222. Reball equipment arrived, have been reballing VRAM chips. Some of the pads got ripped off of some of the chips, but I should have enough to replace the old ones. Haven't really had time to do it though. Solder paste is an absolute godsend, just slather it on the chip with a stencil and heat it up and boom, balls. You do  have to even them out by rubbing them on paper and reheating until all the balls are even but it beats painfully putting 180 balls in place manually. Also took the time to fully clean the pads on the GPU. If all goes well I should be resurrecting it very soon.<br>
<br> 
12/30/2022 : even more has happened these two months. I keep forgetting to update the hardware and life entries. Crucially, I've gotten a preheater, the T-8280. First removed a GT 645 for fun (it's dead), went very well. I then got a 1660 SUPER and diagnosed 2 faulty modules. Successfully removed them, but getting the replacement right has been hard. It's usually that I don't add enough heat, leading to half the bank still not being connected, then baking it more and causing balls to melt together, leading to a NO POST. I then remove the chips and it works OK. Still practicing, seems like good practice is 40-50sec of even heating (which I somehow forgot about). Also removed a Z390 M Gaming socket, somewhat successfully. Some of the traces got slightly upended but are still intact, will be carefully setting them in place. Will be installing the socket sometime. Also got some reball equipment on the way, just some stencils and solder paste. <br>
<br>
10/20/22 : a fair amount has been done in two months. I've gotten myself a Yihua 8786D for SMD repairs, been practicing removal on a donor H310 board. I tried removing the socket and ended up tripping a circuit breaker, but before that I melted the socket plastic and removed half of it. Also damaged a few traces, so I guess I'll have to get a board preheater of some kind. Removal of smaller chips and stuff is a lot easier though. Also got some better flux to go along with it. <br>
Bought a "broken" 5600XT Pulse for $50 after reading up on PCB diagnostics, but of course, the GPU, deciding to troll me, just so happened to work perfectly fine. Repasted it and am going to give to a friend who could use it. <br>
Got a MiG-15 model kit. Went OK, I slightly misaligned some parts but overall fit is getting better. Sadly, I can't paint silver very well with a brush so the paint isn't too great. Probably should get some spray paints and primer.<br>
<br>
8/20/22 : Haven't done much on account of being busy and gone. I did get a HD 7950 from Sapphire where one of the fans doesn't spin until high speed, otherwise works fine. Going to Crossfire it with another 7950 I have. Also been thinking about grabbing a Tesla K40 or K80, DCS uses a lot of VRAM and I wanted to see how much a difference it makes over my current 6600XT. I know it sounds a little ludicrous going from a 6600XT to something as old as a K40/80 but those cards are super cheap and have lots of VRAM. Plus it might be cool just on its own. <br>
<br>
7/09/22 : Bought a 570 4G that was claimed to be "lightly used" and had a bad BIOS on it. It smelled a little fishy but the price was alright, and the card looked legit enough (MSI Armor). It came, and the serial number on the box was cut off, which I thought was a bit odd. Upon opening the box, I discovered the card was actually a 8GB variant of the 570, but still the Armor model. I also noticed the fans were quite dirty, and the heatsink look cleaned. I then plugged it in, and oddly there was a 4G bios on the card. After looking around for ATIFLASH 2.93 (the last version to support force flashing bios) I flashed it back, and restarted to apply the BIOS. After that, I ran Heaven 4.0, and it immediately artifacted and crashed, recovering a few seconds later. I downclocked the memory to 1500mhz and core to 1100mhz, then it worked fine. Pretty sure this was an ex-mining RX 570 with problems, with a 4G bios slapped on it to explain away its problems. But, now I have a working, though underperforming, 570 8G. Suspicious situation though. <br>
<br>
6/30/22 : Recently bought 3 R9 390s and a R9 390X from a miner. Cards were de-shrouded and de-fanned. One of the 390s never arrived (theft?) and another worked briefly, saw the windows login screen, then it just died. Currently gives off a B2 error code (stuck on initialization). So I told the seller and he refunded me for one of them and sent two more, just because, so now I have 4 390s and that 390x. They're in pretty filthy condition so I had some "fun" cleaning them. All of them are XFX Dual Dissipation models. Just recieved 5 92mm fans from Arctic (their eBay store has some good B-stock deals) and some twist ties. I also bought 4-pin case fan to GPU connectors, but I needed female case to male GPU, but accidentally bought the other way around. I did get a refund though, and I even got to keep them. eBay really shafts over sellers. Now just going to buy the CORRECT connector and mod the first 390 and 390X. We'll see about the other two. I'll also add what I've been doing before this date below. <br>
<br>
R9 270Xs:<br>
<br>
Bought 2 R9 270X Dual-X's from a seller. Generic listing, all it said was "not working". Stock photos as well. So I bought 2 for $20. One of them worked, but was missing a fan, the other just worked. IDK why they were listed as not working, but I'll take it.
<br>
R9 285:<br>
<br>
Bought a R9 285 Strix with non-functioning fans. Have yet to receive the replacement fans i ordered. Works aight otherwise.<br> 
<br>
R9 290:<br>
<br>
At this point you probably realize I have a thing for 28nm AMD cards. I do. This 290 TurboDuo was described as working until the seller updated drivers, then no work. It worked for a bit, then seemingly died, freezing upon driver initialization. I started flashing a bunch of BIOS's until I found one that worked. Now it works fine. for whatever reason it is stuck at PCIE x8 even when it should be X16. There might be an issue on the chip itself. <br>
<br>
R9 270X Toxic:
<br>
Ah, the card that started my AMD addiction. Bought this in mid-2020, when the GPU apocalypse was starting, for $50. I thought it was high at the time, lmao. The card turned out to be dead, so the seller refunded and I kept it around. Fast forward to 2022, and I try it out for fun. And it just works. WHAT<br>
<BR>
My Insane Z68/P67 Motherboard Collection & 2500K Collection<br>
<br>
I love the 1155 platform. It was the platform of my first laptop (2310M) and is remembered for it's great performance even years after release, especially when overclocked. So, I got a bunch of boards and 2500Ks for quite cheap. I have 7 2500Ks and about as many boards. The list is: <br>
P8P67M-Pro<br>
P8P67 Deluxe<br>
P8Z68 V-Pro<br>
Z68XP-UD5 (dead)<br>
Z68 Extreme7 Gen3<br>
Z68XP-UD3<br>
P67 G45 (x2)<br>
P67A-UD3-B3<br>
<br>
Out of the 2500Ks I've tested, one hits 5.0 at 1.392v, one hits 4.7 at that same voltage, and another 4.8 at 1.37. I've yet to test the other 4. <br>
<br>
The Z68XP-UD5<br>
<br>
I bought this almost 3 years ago. Seller said it wasn't working thanks to a corrupt BIOS. Being a newbie engineer I of course turned it on despite the numerous reports of the BIOS on that particular board corrupting and forcing 1.8v through the CPU, killing the VRM. And that's exactly what it did. 3 power stages got fried, but thankfully the CPU and RAM were saved. It then spent the next 2 years forgotten about, until I remembered I wanted to fix it. I eventually got BIOS chips and the correct replacement power stages, and desoldered and resoldered the BIOS chips. Sadly the power stages are 40-pin packages, so I will have to get hot air to replace them. UPDATE: I tried removing them and accidently knocked off a few capacitors, and the power stages didn't seperate cleanly, so it's probably never going to be fixed. And unfortunate end to the board that got me into this whole repair thing.<br>
<br>