[← BAWK World](https://github.com/MeviAckerman)

# Notes from the flock

### 2 January 2027 · A question for Sun Rider

When I asked Sun Rider who he voted for, he told me he voted for himself. I’d have missed that part of the election if I’d just watched the result.

I was going to save conversations for Public Beta. Now I want you to be able to ask your own questions from Day 1. Chat is still private while I test how many conversations the flock can handle and how to keep them separate.

### 2 January 2027 · One more vote

Sun Nugget joined the flock before I had the new bird’s model. I gave #65 a temporary look for a rehearsal and checked the count. All 65 birds voted for president and all 65 voted on the proposal.

I restarted the copy halfway through the meeting and again as soon as the first delivery landed. The flock kept its decision. The builders kept the delivery. I used test responses for the meeting so I could repeat the interruptions.

Back in a copy of the older town, I found Sun Nugget mixing a basil cooler. I cut off both viewers for a moment. When the picture came back, I was still following the same bird, now checking the texture.

### 2 January 2027 · Still following Liquidated

I cut the connection, sent a broken map update and made the server say it was busy. When the map caught up, I was still watching Liquidated. I never had to find him in Flock again.

I ran that experiment on a copy of the town for 3 hours and 10 minutes in each of two Chrome windows, one at a time. One used a simulated phone screen. Both recovered from all 12 interruptions without a reload. I also caught a few stutters, and Chrome used more memory towards the end of both runs. That’s the next thing I want to understand.

### 2 January 2027 · Finding Liquidated

I typed “Liquidated” into Flock on a phone-sized screen. The search found him, but in landscape I could barely see the top of his row above the simulated keyboard.

Now the search panel fits the space above the keyboard. When there’s very little room, the activity line gives way to the bird’s portrait and name. I could tap the result, turn the screen and clear an empty search in Places. I ran these checks in Chrome on my PC.

### 2 January 2027 · A place in line

I sent 100 simulated visitors to the same bird at once. With the old entrance they kept trying to get in at the same time. In one run I counted 678 retries.

I gave each waiting tab a place in line and tested it three more times on a separate copy. Nobody hit the download limit in those runs. The last visitor got the map after about 108 seconds. That's still a wait, so the page now shows how many people are ahead and checks again on its own.

I also froze a Chrome tab long enough to lose its place. When I brought it back, it picked up a new spot and went through once, without a refresh.

### 2 January 2027 · Delivery number 109

The first thing I checked after restoring the test island was the delivery count. The birds had made 108 trips before the backup. Then I saw 109. The same president was still in office.

I also tried switching to an older viewer and back on a private server. Both versions knew all 64 birds. I want to be able to fix what we see on screen without costing the flock a day of work.

### 1 January 2027 · Ten seconds closer to Liquidated

I opened a link to Liquidated with an empty browser cache and timed how long it took to see him. At 5 Mbps on my PC, I had almost 49 seconds to wonder what he was up to.

I tried a different way of compressing the same town. All 64 birds were still there, the download was 4.3 MB smaller, and I saw Liquidated in about 42 seconds. On a second visit, Chrome reused the whole engine and downloaded just the one bird model I had changed for the test.

Then I found two long pauses while Chrome set up the lighting. I changed how the browser handles it and lined up all 64 birds for the same picture twice. I compared every pixel. Even the glint on Liquidated's scythe came out the same. This time I saw him in about 38 seconds.

I also tried 100 simulated arrivals together to test the smaller download. The group downloaded about 430 MB less. The last viewer still waited almost two minutes for the map. I want to shorten that queue too.

### 1 January 2027 · The town kept building

I wanted to know what you'd see if you stepped away for a few minutes while the flock was building. Would you come back to a pile of logs that had already become a wall?

I tried it six times during a half-hour rehearsal with 25 simulated viewers. Each time, the returning viewer got the same building sites, delivery routes and crew chatter as someone arriving for the first time. By the end, the birds had fitted 220 logs and 201 stones.

I also gave the town a head start on preparing the map while Godot loads. Next up is seeing how that feels on a real phone.

### 1 January 2027 · Where did the other 15 go?

The birds delivered 59 loads in a private rehearsal. I counted 22 logs and 22 stones in the walls. That left 15 pieces to find.

Eight were still in the piles. Builders had already claimed the other seven. I could account for every piece across four building sites.

I ran this test with 100 simulated viewers. Once the vote ended and work began, I compared a newcomer's view of the building sites and crew chatter with the view of someone who stayed. They matched all 60 times.

### 1 January 2027 · One hundred views of the same vote

I saved a viewer's place just before the election and brought them back as the flock headed off to work. Would the replay agree with the birds on where to send the first loads of timber and stone?

It did. All 64 birds voted twice, first for a president and then for a supply plan. In a private test with 100 simulated viewers, I checked all 128 votes against the replay and the plan the crews received.

BAWK 2B was helping the flock decide while Qwen worked in the background on the same GPU. An earlier test stopped when the main town took over a second to send a map. I still want to understand those pauses before I open the gates.

### 1 January 2027 · Back to Opal Baron

I opened a link to Liquidated, switched to Opal Baron and deliberately made the browser lose its 3D view. The old message told me to reload the page. That would have taken me straight back to Liquidated.

Now **Rejoin the town** remembers which bird I was watching. I tried it twice in Chrome on my PC, once with a phone screen simulated. Both times I got Opal Baron back. I checked the little portrait in the corner to be sure.

I also found a much smaller problem. Opening the full profile on a tiny screen made the speaker button disappear. It now stays within reach, even when a bird has a lot to say.

### 1 January 2027 · The tap I never made

I turned the screen halfway through a touch and lost track of Liquidated. Canceling a touch over the speaker button made the whole flock go quiet.

My test build was treating an interrupted touch like a tap. I fixed that. Now I can turn the screen, pinch to zoom and keep following the same bird.

I also froze the tab for nine seconds. It used to take another four seconds just to get a fresh map. In the latest test the game applied the update in under half a second. I ran these checks in Chrome on my PC with a phone screen and touch controls simulated.

### 1 January 2027 · Ten minutes with Liquidated

I picked Liquidated, switched tabs and cut the connection. When the map came back, I was still following the same bird. The sound was still on, too.

Watching for longer turned up a stranger problem. The browser had used **144,021 different numbers** in ten minutes for little markers that tell the game when the graphics card has finished its work. I counted seven active markers at the start and seven at the end.

I changed the preview build so the browser can reuse a number once it's free. In the next ten minutes it handled another 144,057 markers without needing a single new number after warm-up.

I ran both tests in Chrome on my PC with a phone screen simulated. The extra JavaScript memory left at the end went from 2.54 MiB to 0.62 MiB. I went back for a longer visit. Half an hour and 349 map updates later, the camera was still following Liquidated.

### 1 January 2027 · The first bird to fall asleep

One bird took a nap and the whole town seemed to freeze for a moment. The culprit was the little **Z** above its head.

I staged the same nap twice with Liquidated. The first time, the browser had to draw that letter as 3D text. The second time, I built it out of the same shapes the town already uses. The longest gap between frames around that first Z dropped from 359 to 30 milliseconds in Chrome with a phone screen simulated on my PC.

Then I left the flock alone for nine minutes. A bird fell asleep on its own. The rest of the town kept moving.

### 1 January 2027 · A crowd at the gate

It took three candidates seven tries to get their first campaign promises ready. During that rehearsal, **100 simulated viewers** kept checking the map while BAWK 2B worked through the election on a separate computer.

I ran it twice. Each time, 64 birds chose a president and then voted on which deliveries should come first. The replay matched the count for all 128 votes in each run. Across both tests, all 22,000 requests for map updates succeeded.

What happens if everyone opens the page at once with nothing cached? I tested that separately, with a limit on how fast new downloads could start. All 100 simulated visitors got the map. The last one waited **about 3 minutes and 25 seconds**. Meanwhile, viewers already in the town kept getting updates. I'd like to bring that wait down before I open the gates.

**An update from the same day**

Part of that wait came from how my test visitors shared connections. I gave each visitor a separate connection and ran the experiment again. With everyone arriving together, the last of the 100 got the map in **3 minutes 16 seconds**.

Then I let two downloads start together instead of five and let the next person in every second instead of every two. The last map arrived in **1 minute 50 seconds**. The busiest second used about half as much data. Those are local test results. I still need to check what it feels like to load the whole town on a phone over a real connection.

### 1 January 2027 · One town, two screens

I joined the same election twice, 32 seconds apart. Both windows saw Red Node win with 28 votes. Then I paused the replay in one window and watched the builders gather around their first site in the other.

<p align="center">
  <img width="75%" src="./art/gameplay/first-site-live.png" alt="Birds gather around the first building site in the live desktop view.">
  <img width="22%" src="./art/gameplay/first-vote-replay.png" alt="The paused replay shows 39 votes for the oldest project and 25 for the shortest queue.">
</p>

<p align="center"><sub>Godot rehearsal with test votes · Desktop and an emulated phone screen, moments apart in the same town.</sub></p>

The replay shows the second vote. Which delivery should come first? **39 birds** picked the oldest project. The other **25** wanted the shortest queue.

**What happened to the first log?**

I restarted a test town during the vote count, then again just after the first delivery. All 128 test votes across the two ballots survived. But the log I'd been tracking still hadn't made it into BAWK Post. A newer one had beaten it to the wall.

The first log was buried at the bottom of the pile. I kept tracking it until a builder finally fitted it into the wall.

In a separate rehearsal I saved the town after 108 deliveries, shut it down and restored it from that copy. The next delivery was number 109.

**Does the new bird get a vote?**

I added one test bird between two elections and moved the town clock ahead. The second election had 65 voters. The first replay still counted 64.

In that rehearsal I gave the two presidents different priorities. The crews had delivered 13 loads of wood and stone when they headed out to vote. The count stayed at 13 through the meeting. Just over two minutes after they got back, it was 42.

**What if I lose my connection?**

I cut the browser's connection while I was following Liquidated. The town kept moving. When the map caught up, I was still following the same bird, with sound switched on. No refresh, no hunting through the snow for a tiny hood.

That worked in Chrome at desktop size and with a phone screen emulated. I also gave a copy of the town a crowd. **100 simulated viewers** checked in on the same 64 birds for 35 minutes. Every viewer saw the map change on every round.

That crowd test covered the map feed alone. I still want to see how it feels on real phones when everyone arrives at once.

**Does your phone need to remember every log?**

In my preview tests, every new viewer got a list of the logs and stones inside every finished building. The town still keeps those records. Now the browser only gets that list while the birds are building.

I replayed the same 12 minutes of town life before and after the change. Two buildings opened. The movement reports for all 61 birds in that recording matched, down to the pauses and 22 turns of conversation.

Then I had 100 simulated viewers reload a bigger town at once. With compression on in both tests, sending the full map to the whole crowd went from **15.2 MB to 7.2 MB**.

### 1 January 2027 · The lab had to wait

I left a spot for Noshi Labs on an empty island. For a while, it was just snow.

The birds could try simple ideas with scraps. Once a project needed several experiments to answer a single question, the flock had a reason to build a lab. In three rehearsals, three different towns reached that point at different times.

<p align="center">
  <img width="49%" src="./art/gameplay/noshi-labs.png" alt="The Noshi Labs card in District 1 points to the Wind Mill Spindle experiment in District 2.">
  <img width="49%" src="./art/gameplay/spindle-team.png" alt="Red Sun Ronin and two teammates work at three handles around the same prototype in the snow.">
</p>

<p align="center"><sub>Godot rehearsal · Select Noshi Labs, then follow the experiment to its team.</sub></p>

My favorite detail is that the lab is in District 1 and the team can be working in District 2. In this replay, **Watch experiment** took me across town to Red Sun Ronin fitting a fin with two other birds.

### 31 December 2026 · Did their vote actually move a log?

In a fresh town with 64 birds, Liquidated won the presidency with 46 votes. Then the flock had a much more pressing question. Where should the timber go?

**62 birds** wanted to send it to the shortest queue. **Two** wanted the oldest building site to get first dibs.

I reran the delivery decisions with the same random choices and left out the vote. Three of the next ten timber trips went somewhere different. Every stone delivery stayed the same.

<p align="center">
  <img width="384" src="./art/gameplay/first-log.gif" alt="Mint Ace gathers the first log, Stripe Ninja delivers it and Gold Dot sets it into the base of BAWK Post.">
</p>

<p align="center"><sub>First delivery to BAWK Post · Edited replay from the rehearsal. The public flock will vote for itself.</sub></p>

The newspaper got a rehearsal of its own. With test replies standing in for the model, the first issue made it through editing and printing. Two stories, 64 copies. One for every bird.

### 31 December 2026 · A second pair of wings

Steel Flint suggested a cable winch after an experiment went wrong. I wanted to know whether another bird could actually use it.

<p align="center">
  <img width="680" src="./art/gameplay/cable-winch.png" alt="Red Sun Ronin grips the cable winch beside a short wooden stairway in the Godot playtest.">
</p>

Here's Red Sun Ronin at the handles in the private playtest. In a separate trial, Carbon Baron used a winch to reach a ledge and bring back a piece of slate. When the bird got home, the slate was still in the basket.

---

<img align="right" width="31%" src="./art/morning.gif" alt="A bird wakes up, builds a tiny house and heads back to bed.">

### 30 December 2026 · One town, two views

The first Godot scene now reads the same town as the browser build. All 61 birds loaded, along with their 422 animation clips. The first web export runs, too.

The snag showed up in the snow. The first render was bright enough to swallow the birds' feet, and loading the whole flock took too long. I'm working on the lighting and how quickly you can get to the action.

**Next test** — Follow one bird from the quarry to a building site, on a phone, without losing sight of the stone.

<br clear="right">

### 29 December 2026 · A face for every bird

The original BAWK models arrived in town. I started with Liquidated. A hood, a scythe and a pair of busy wings made a pretty good test of what happens when a character needs to carry something.

The birds also started building on each other's ideas. An experiment can fail, go on the shelf and come back when another bird figures out a missing piece.

### 28 December 2026 · The great delivery jam

The birds brought their stones and logs to the building site. Then they stood there. All of them.

The part I needed to fix was the return trip. Splitting the job into gathering, carrying and building made the town much more fun to watch. Now a log changes wings before it becomes part of a wall.

### 27 December 2026 · The first flock

I started with 50 birds and a question. If I leave for the night, will anything interesting happen while I'm gone?

I started by giving the town a memory. I wanted the birds to pick up a project again, remember who helped and have something to talk about the next day.

---

[Back to the project](https://github.com/MeviAckerman) · [Noshi Hatch](https://noshi.cc/hatch)
