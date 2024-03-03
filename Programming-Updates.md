General programming updates.<br>
<br>
3/3/2024 : Probably going to be the last update. I finally made gold. It's been two long, painful, disappointing years of slamming my head against a ceiling until it breaks. I can ultimately say that grinding past problems was helpful, but not the difference-maker. Frankly, the big ingredient to my success was tactics and mentality in the competition: <br>
<br>
1. Immediately implement brute-force solutions to problems AND submit them to ensure your understanding of the problem is correct. I often overthink problems, think about edge cases that may not even exist, etc. Implementing a brute-force solution helps to iron some of that out.<br>
2. Make assumptions. Especially about greediness. This is often my biggest pitfall - thinking it's not greedy when it is. When in doubt, go greedy. Same goes with other logical steps - if you think something might be true, just assume it is for now.<br>
3. Drawings. Make all the drawings. Grab some scratch paper and draw the problem out, write out your thoughts. Helps you organize, and don't be afraid to think about some algebra, especially for math problems.<br>
4. Never give up. Four hours is a long time, and despair sets in earlier than that. I had exactly one problem solved at two hours, it was looking grim. I was almost ready to just log off and collapse, but I just kept going out of desperation. It wasn't "I can do this!" that got me through, but "I've been stuck in this division for three years, I'll be damned if I stay another comp." Sometimes negative reinforcement works, but don't let it totally dominate you either. Just the right amount of carrot and stick. <br>
<br>
I'll be archiving this repo after I fill in my wiki commits. I'll make a new one for the long journey to platinum. <br>
<br>
7/18/2023 : read the comments in my code if you ever stumble upon this repo and want to know my thought processes for some problems, they're mostly in there. Just finished Alphastar's reworded i would walk 500 miles from USACO gold. The observation there is that if we make a minimum spanning tree of all the nodes, we can then start cutting edges, which would represent creating a new group. To create the biggest minimum distance, we simply cut the biggest edges, cutting k-1 edges for k groups. Our answer is the last edge we cut, which will be the smallest distance between connected components. Alphastar left out the part about groups, so reading their description left me confused as to what the groups did. My friend then searched up one of the numbers in the problem and found the USACO problem which actually told us what the groups were for. <br>
<br>
6/05/2023 : oh boy it's absolutely been a while. Stopped working for a bit to cram for AP calc, then there was school finals and other things. I did end up buying an Alphastar course and have been working on it, will commit those, currently on the shortest-path unit so Floyd-Warshall and right now Bellman-Ford. I have done a few problems here and there, just not much time to write up on them. Anyways, this summer I will absolutely be on the grind. It'll be "Gold dust or bust" just like the name of a play that some of the other 4th grade classes did. Ahh good times. <br>
<br>
4/20/2023 : haven't written an entry in a bit, but there have been commits. Finished time today, been studying gold topics now since that's the next thing to do. Maybe I haven't gotten mastery of all silver but I've got to move onwards. It'll fill itself in. Problem was ok, essentially boils down to realizing the search space is limited to 1000 days and just running through every possibility and using memoization for constant time updates. <br>
<br>
4/10/2023 : finished paintbarn (gold). Funny prefix sums. I ran into some weirdness with attempting to access vectors, changing them to 2d arrays caused a super long runtime. I dunno why but not using namespace std, and copying the header code from the solution on usaco.guide made it so i could assign values to the 2d vector using vector[i] = x, that would previously give me a return code 3221225477. The premise of the problem required a bit of stretching and I've been stuck on it for a while, but the gist of it is: redefining each square of the wall to a 0, -1, or 1 based on the amount it would contribute if it were painted over, then finding the max 2d subarray value for each vertical/horizontal line and then finding the two largest pairs. Fun. <br>
<br>
4/6/2023 : finished field day. Not fun. I learned about bit operations in c++, it was a bit weird. <br>
<br>
4/4/2023 : I come once more in disgrace and failure. I commited pareidolia, during the contest i had an idea of checking where each occurence of "bessie" was (every interval) and just calculating how many substrings would contain it. Sadly, I made one logical error, I forgot to fix one of the ends of the subarrays. The solution was essentially to progress through the "Bessie"'s in order, and set the B(s) of the thing to the substring to 1 + B(s) of the one before, then calculate how many substrings we can make that contain up to the next bessie. This issue was more of laziness honestly, I got bogged down and gave up on it to work on other problems. Guess I'll just have to continue grinding. <br>
<br>
3/15/2023 : i forgor to write about some commits, rip. Today I spent the entirety of my first 2 periods at school fixing cowlibi. I almost got it during the comp :(. Failure boiled down to some wonkiness with pointers (i set a variable to the value of a pointer, not knowing it wouldn't update), not knowing what the set lower and upper bounds did, and where set.end() points. Just changed the logic a bit once I found out and it works like a charm. Still excessively salty I failed. I'll be doing more of the 2023 February problems in the next few days, including the bronze ones for fun. <br>
<br>
3/6/2023 : finished badge on codeforces. I basically just modified the planet cycles solution to reverse DFS proliferate the closest node that's in the cycle for each node instead of the number of nodes in the cycle + nodes removed. I also did do the planet cycles problem on CSES yesterday, forgot to mention.<br>
<br>
3/5/2023 : finished shuffle. I started yesterday but ran into the problem of having multiple cycles. I came up with the idea to store the graph as both a undirected and directed graph, the undirected graph used to find the CC's with DFS, then using the directed graph with Floyd's algorithm to find each cycle. Works nicely, I think it's a pretty elegant solution.<br>
<br>
3/2/2023 : I got hit hard. Very hard. Spent the last few days in an absolute rut, ended up deciding to seek a tutor. Finished subarray sums II on CSES, it's an easy problem but I'm pretty burnt out/rusty so that took me slightly longer than I'd like to admit. <br>
<br>
2/23/2023 : finished sabotage and cowdance. I ditched school today again to grind d2 and usaco. Binary search go reeeeeeee <br>
<br>
2/21/2023 17:08 PST : finished movie festival ii on CSES. Have to remember to use more efficient data structures where possible, was originally going to use a vector but decided on a multiset instead to store the current end times of the members.<br>
<br>
2/21/2023 : several things have been started in the meantime, have been in an absolute ditch as of late. BUT I did finish building teams on CSES, bipartite graphs very interesting and not too hard to grasp. aah lookin aah <br>
<br>
2/17/2023 : finished socdist. Basically just binary search the minimum gap between the cows. Start with placing a cow at the left of the leftmost grassy patch, then fit as many as possible on. Once you can't, find the next grassy patch that is at least the mindist away and start again.'ate me TLE's, 'luv me O(logn)<br>
<br>
2/16/2023 : finished berries. I got sick for the past few days, so no commits. Anyways the greedy algo is essentially trying to find the amount of berries that will create enough baskets for both siblings and maximize Bessie's harvest. <br>
<br>
2/12/2023 : Finished followingdirections. I didn't have time to read this problem during the contest and that was immensely regrettable. I finished in about an hour, basically just a 2d prefix sum problem. <br>
<br>
2/9/2023 1803 PST : finished mooroute. I had all the right ideas on the competition but bad implementation. I used recursion and weird stuff to use it and didn't just, oh you know, simulate the thing. Absolutely a lesson on KISS. In terms of strategy it's easy to grasp, just head as right as possible, then head as left as possible. <br>
<br>
2/9/2023 : finished twobarns. It took me a bit to grasp the concept of pointer math, but it made sense in the end. Basic idea: create connected components, then iterate through all CC's except the start/end and check the cost to build a path from start to that cc to end. Ended up using lower_bound on a sorted array containing all the barn numbers for each CC, then checking the one below that and that one since those are the values that will have the smallest cost when building roads. <br>
<br>
2/8/2023 : I did a few other problems but didn't really have time to write. Anyways, finally finished wormsort. My main problem is not applying concepts like graphs to enough problems, I didn't really suspect that this would be a graph problem for a while. But once you figure out the goal is essentially to find the lowest width that all wormholes(edges) must be for every cow to be in the same connected component as its intended position.<br>
<br>
1/31/2023 : Already did a program in the morning but no time to upload, I'll do that when I get home. Finished convention here at school. The trick here is redefing the problem into whether or not we can transport all the cows with the # of buses and capacity given a maximum time delta for the cows' arrivals and pickups, then binary searching that time delta until we find the smallest. I did slightly screw up the function, you can read that in the comments of the code.<br>
<br>
1/30/2023 : as predicted usaco went horribly. I think I was pretty close for two problems but ultimately did not solve them. Only thing left to do is to pick myself up again and keep grinding. I've got two more months to pull this off. Anyways, finished paintbarn. 2D prefix sums are pretty interesting in terms of time saved. <br>
<br>
1/28/2023 2041 PST : finished barntree. Aside from forgor'ing to make my variables ll's and intializing to 0, not that hard. Getting the moves in the right order did take a bit of thinking, but in the end i did a recursive function, if the needed(amt - average) bales for each child was 0, i'd just run the function on that child without creating a move, if it was greater than 1, then I would add a move moving the excess from child to parent AFTER running the function on that child. If it was less than 0, then I would first create a move moving the required amount from parent to child, then use the function on the child. <br>
<br>
1/28/2023 : finished clocktree. going to take the usaco tomorrow, still don't feel ready enough. Good news is I do feel a lot better than a month ago. Maybe I'll solve the tree problem from last time sometime today. Basic trick for this problem was to realize that you essentially have two groups of nodes, alternating groups between parents/children. If the sums of each group (mod 12) are 1 or 0, you have a solution. If it's 0, all points are viable, if 1, only points in the group with the larger sum are viable, otherwise no solution. Just implemented a quick DFS after lots of drawing nodes. <br>
<br>
1/27/2023 : finished helpcross. multisets are cool. I also redid cowntagion yesterday, will upload later. Edit : literally in advisement listening to a councilor drone on about college recs lol rip<br>
<br>
1/25/2023 : almost finished countcross. Passes 8/10 test cases, 9th TLE's but gives right answer, 10 leads to memory leak i think. Unlucky. <br>
<br>
1/24/2023 : The contest draws closer. I spent far too long on ccski because of stuff i forgot to remove when debugging and not resetting my array correctly. Lesson learned, write down what you did to troubleshoot so you can check if you forgot to remove it, and always ensure your arrays are reset properly. Other than that, floodfill with binary search, easy conceptually. <br>
<br>
1/19/2023 : "what is this commit every two days like casual again?" finished comfortable cows. I hate this problem. Had no clue you could define functions in functions. Honestly still doesn't make perfect sense, but the basic idea is that you have a queue of cows to process, for each cow you process check if you've already visited, then if not add to the number of cows, check if there are three neighbors. If so, add the non-populated one to the queue. Then once that one's been processed add all four neighbors to the queue. Literal pain.<br>
<br>
1/17/2023 : "what is this commit every four days like casual again?" finished where. Took me about 30 minutes to debug two lines, one where I only added to the color amount when making new colors which is stupid and led to false flagging PCLs as not having only two colors when they did. Also screwed up the if statements in my floodfill because I'm incompetent. The basic idea of generating all the cases and seeing if they're valid honestly did not occur to me for a while. <br>
<br>
1/13/2023 : long time no see. Finished lightson. Basically floodfill but with edgecases to make sure you aren't skipping counting some rooms. What I ended up doing is that for each switch turned on, check if it hasn't been visited and if a neighbor has been visited, then ff it. It works. <br>
<br>
1/9/2023 : finished perimeter. I learned that "using namespace std" is bad. fine i'll type std:: before all the std namespace stuff. Got acquainted with floodfill, implementation pretty similar to DFS but for different problems. Very cool. <br>
<br>
1/6/2023 : finished birthday party on kattis. funny website doing fun things. I forgot to reset the bool adjacency list so it passed the first test case (where each subcase contains all the edges the previous one does) and failed everything else. 💀💀. Oh well. Learned that a 2d bool array with true/false to denote that edges exist is good for removing edges easily. Maybe a set of pairs would work about as well, but this is pretty cool.<br>
<br> 
1/5/2023 : rip dating error. Still feels like 2022. finished flight routes check on CSES. Pretty big brain using two adjacency lists per city (one to, one from). Also I did indeed realize that if a node is reachable by all nodes w/ bi-directional paths than all nodes can reach each other. Is crabby. <br>
<br>
1/4/2023 : been kind of in a rut lately, have been trying a few problems but failing epically. MOAR DFS. Edit 1/5/2022 : this used to say 121/4/2022<br>
<br>
12/30/2022 : fenceplanning finished. DFS getting easier, only took me maybe 40 minutes from reading the problem to passing. The plan was to store what group a cow belonged to in an array, then dfs through each cow if its group was unassigned, making a new group, and assigning its children to that group. Then calculate the perimeters of the fences of each group then see the smallest one. Honestly no trouble. However I tried doing problem 1 of the past USACO and gave up on debugging it after 2-3 hours. Maybe sometime in the future.<br>
<br>
12/26/2022 : closing finished. Slowly easing myself into DFS. I also did the introductory problem to DFS on usaco.guide today at around 0400 local time (Cedar City, UT), i guess I'll also upload that. I'll finish the DFS unit and then redo the first problem for this past USACO. Goal is to hopefully get at least one problem fully solved next time. I can't stay in Silver for another season. <br>
<br>
12/23/2022 - 12/24/2022 : yep midnight oil. I quickly revised my solution for range reconstruction, see the comments in the code. I then decided to spend from 1:30AM to right now (2:57AM) working on the second problem. The logic section for how compute the number of turns got me so many times, I kept forgor'ing some +1s, made some incorrect if-statements, etc. Honestly could have finished in 45 minutes if not for that. Main problem this time around seems to have been general mental acuity and low morale due to not learning graph leading to bad algorithms. Speaking of which, that one will be solved very soon by me. Oh and also my friend made plat 🦀🦀🦀🦀🦀 <br>
<br>
12/21/2022 : wow that sucked 球. 很多球. 太多球. #没有女朋友 levels of 球. Did 4 problems with my friend (the one in the readme) and epically failed the USACO thanks to not having gotten to tree graphs. I have finished my solution for the third problem though, idk if it fully works but it seems to do alright. funny ad-hoc problem, it really just took the observation that the limits for N were super low (300) and that if something satisfies the nth range, then it satisfies all the ranges of n-1 except for the first one (excluding the range to itself). That and the fact that the second offset doesn't matter if it is adding the offset or subtracting. I swear this is still the hardest thing I've done. Also had lots of problems with iterators and vectors and stuff because fml. <br>
<br>
12/12/2022 : convention2 finished. It's just a straightforward simulation problem. I had a bit of trouble simulating things because I forgot to remove the current cow from the queue until after the new cows were added and the queue sorted by priority, leading to some cows being counted double and others just erased. I left lots of comments so go read those if you want.<br>
<br>
12/05/2022 : herding finished, it was not bad. Just had to think things through and define the minimum/maximum moves. Then it was pretty simple, just had to account for the edge cases of minimum moves. I swear every single time I finish I end up saying "pretty simple."<br>
<br>
11/30/2022 : i decided to go on codeforces. Things happened and I mostly solved 702C. I have no clue why it won't pass case 12, I checked the usaco.guide solution and it's pretty similar, lots of notational differences (at least that's what they seem like to me). Will have to look at how write code fast.<br>
<br>
11/28/2022 : diamond finished. First problem coming back so slight pain in coming up with the algorithm. Implementation wasn't all too bad. Maybe the AMC helped a bit with the thinking process, I dunno about that because I'm not great at either. Anyway, we just sort the array, find the length of the subset starting at each index, then traverse the array backwards, seeing if the subarray starting at the current index or the value for the previous index was larger. <br>
<br>
10/26/2022 : pairup finished. It was ok, just used a struct, custom sorting, and a two pointers method to traverse the sorted vector, thus achieving the minimum max sum. Had an issue where if both pointers were pointing to the same index, I would subtract the amount of cows twice, putting the loop into an infinite state. I fixed it with an if statement before subtracting the amount of cows of the right pointer. <br>
<br>
10/21/2022 : combo finished. I just stumbled back on the usaco training site and did it. Basically just cheesed the limits (only 100 numbers max) and used the fact that sets don't store duplicates. <br>
<br>
10/20/2022 : contrary to what you (I) might believe, I actually did problems yesterday and the day before that, but I gave up after spending more than 2 hours apiece on triangle and split. This one was easy compared to those, I read the problem during passing period, thought about it a bit in science, went home, and implemented it after dinner. Just had to know how bubble sorted worked, then came up with a coordinate compression scheme to find the largest delta between unsorted and sorted positions, +1 for the final pass of bubble sort of course. It worked first try except test case 4, but then I removed print statements and added comments and spaces and it worked, I guess the print was taking up a lot of resources or something. <br>
<br>
10/17/2022 : mountain done. They don't give back what they take. First had to realize the correlation between the sum and differences of two peaks to see if one blocked the other, then i had to devise how to compare all of them. Ended up having a bool that took in the index of each peak then saw which one had the smallest difference in coordinate, then if those were the same the larger sum. Then just looped through the sorted list of peak indices and tallied up visible peaks. <br>
<br>
10/10/2022 : rental done. Basically a greedy problem, the part i was struggling on is deciding which cows to rent and which to milk, and i realized that if we organize the cows, stores (by price/gallon), and farms, from high to low, it makes things easier, and that if a cow's milking $ is less than renting than we should rent the cow at the end of the list and not the current cow. Other than that, my computer crashed in the middle of it so that was great.<br>
<br>
9/26/2022 : stacking "done". the reason i say that is because it does all the cases fine on my machine but fails in the grader. I tried the official solution and no dice. i honestly have no clue what's going on anymore. <br>
<br> 
9/21/2022 : maxcross done. More prefix sum stuff. Wrote it in about 20 minutes. Again, straightforward, just have the prefix sum and find the subarray with the smallest prefix sum which is then your answer.<br>
<br>
9/6/2022 : hps done. Another fairly straight foward application of prefix sums and complete search. I slapped it together during science class so it might be a little inefficient. <br>
<br>
9/3/2022 17:47 PST: div7 done. bcount didn't take too long so I did another one. I added comments this time. This one just needed me to realize that to have an interval you need the start prefix sum mod 7 to equal the end prefix sum mod 7. Rest of it was pretty smooth sailing. <br>
<br>
9/3/2022 17:16 PST: bcount done. Finally decided to start the usaco.guide silver section. Basically just a straightforward implementation of prefix sums. <br>
<br>
8/21/2022 : citystate done. Decided to strike while the iron was hot and started doing this immediately after studying for calc final. Got it finished in about 50 minutes, most of the time was figuring out how to store and read the data, and how to determine pairings. Ended up using map where the key is a string of 4 chars, first 2 chars are the city, then the state chars, then just using substrings and reversing them to get the complement key, then seeing if they were present in the array and multiplying the times they appeared. <br>
<br>
8/20/2022 : year of the cow (Bronze) done. Took me a little too long but to be expected given my monthlong break. I used a set to store the cow names and relative birth year vs. Bessie, it was just a matter of figuring out how to translate relative ages (cow a vs cow b) to absolute (cow a to Bessie). Lack of precision and sloppiness of thought lead to me spending about 90 minutes on what should have taken much less time, effort, and space. But it's more important that I'm back.<br>
<br>
7/25/2022 : factory done. More tree stuff, but one-direction pathways. Problem was finding the one node, if it existed, that was only on the receiving end of each edge, and to determine if only one existed. Funny thing is that I forgot to reset the flag for each loop which checked if each number was present in my list of 'sender' nodes, so the program kept thinking that every single number was in the sender list. Even funnier, that unfixed program got test cases 1, 9, and 10 right. It was really funny. <br>
<br>
7/21/2022 : planting done. Never really understood trees or graphs, but I think I'm getting there now. This problem was basically find "which node has the most children" then adding 2 and returning it. <br>
<br>
7/19/2022 : outofplace done. first new commit in 11 days. Wow was I ever rusty, spent about 1 hour fixing kinks in my implementation. Feels good to be back though. <br>
<br>
7/15/2022 : was gone on an involuntary vacation thanks to github literally taking down this repository for "hate speech." When did society get this sensitive? Just got the repository back online with a sanitized name. Honestly pretty angry about all of this. <br>
<br>
7/08/2022 : finished breedflip today. Is simple greedy problem. Been doing a lot more AMC of late, but I did read some usaco guide articles and looked at stuff, just haven't had time to actually do things. This one didn't take that long hence why I did it. Maybe will commit later today<br>
<br>
7/05/2022 : finished sleepy today. Ad-hoc problems are pretty fun. Just had to realize that you'll have to move something back if something smaller is behind it, so then I just found the first position in the line where values only increased to the end, then just counted how many before (which will have to be inserted behind that position) and returned that number. Runs in x^2 time. <br>
<br>
6/30/2022 : did notlast today for real. Again, still simple. Just add the values for each cow, find second highest and if theres a tie, then output. <br>
<br>
6/30/2022 : whereami done. should have done this yesterday, but i forgor'd the password. simple enough, just a thorough sort then search using a set, and seeing if a subset of a string was unique. <br>
<br>
6/23/2022 : cowqueue done. Pretty simple sort-then-count, but back in the groove. Been following usaco.guide, working my way through all sections. Expect another commit in about 1-2 days. <br>
<br>
3/9/2022 : barn1 done after a long hiatus. I got busy these few days. And went through a brief phase of bad sleep schedule. Again, just a simple greedy algo, the only reason i screwed up is because of input formatting (nonsorted stall #s, num of boards max > num cows) so i just made adjustments. <br>
<br>
3/4/2022 : milk done. Kinda weird how milk2 was before milk, but idk. Simple greedy algorithm, even I didn't screw it up. <br>
<br>
3/1/2022 : Need to remember to keep my eyes on the ball. Namenum done, was trying to see all the possible names from the given ID, didn't realize that I could just do it the other way around. <br>
<br>
2/26 and 2/27, 2022 : wow isn't it convenient that there are two palindrome/number base related problems in one section? isn't it nice how you can write functions? <br>
<br>
2/24/2022 : transform done, too painful to be shared. Learned that i should try find simpler solutions.