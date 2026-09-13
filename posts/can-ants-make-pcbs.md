Title: Can You Route a Circuit Board With 2000 Ants?
Description: Yes, but not very well. An introduction to continuous ant colony optimizers and their challenges.
Image: antpcb.png
Tags: Project
Date: September 2026
Content:

<h2>Inspiration</h2>

I've been making a lot of printed circuit boards in the last few weeks, needing to brush up on my fundamentals and get some practice in. Once again, the age-old question popped into my head:

<blockquote>
    <i>Can I route a PCB with a bunch of ants?</i>
</blockquote>

Let me explain my nonlinear thinking here. The initial idea of using small critters in computers isn't new, and as a matter-of-fact some Japanese researchers in 2012 showed that <a href="https://www.technologyreview.com/2012/04/12/186779/computer-scientists-build-computer-using-swarms-of-crabs/">you can simulate logic gates using crabs</a>. In fact, using ants to route paths is <b>very</b> well-studied, with the first Ant Colony Optimization algorithm proposed back in 1992 for the ever-famous traveling salesman problem. Ants, crabs, and any number of small critters with large populations, are really good at effecient routing; they need to be to prevent wandering off, wasting energy, and being preyed on. 

<br>

<div class="post-image" style="background-image: url('https://upload.wikimedia.org/wikipedia/commons/3/34/Safari_ants.jpg?utm_source=en.wikipedia.org&utm_campaign=imageinfo&utm_content=original')"></div>

<br>

The main reason for applying it to circuit boards is because in the wild, multiple colonies of ants are able to efficient route within themselves, between each other, and to-and-from multiple food sources. This efficient, non-overlapping routing of nets is exactly what's demanded of routing traces on a circuit board: overlay a colony onto a net, food to connection points, and you're golden.

<br><br>

This thought has popped up in my head many times in the last year or so, but this time I finally decided to sit down and make it. 

<h2>Why Simulate Ants?</h2>

<h3>Why?</h3>
As mentioned before, ants are actually quite good at finding the shortest path to and from things. When you exist as part of a 30,000+ ant colony where thousands need to move to collect food, it's evolutionarily pretty beneficial to get the shortest path to things. In computer science, we also quite often want to find the shortest path to many things, in what is named the infamous <b>Traveling Salesman Problem</b>. By copying nature's way of pathfinding, we found an improved algorithm that applied to everything from satellite scheduling to drilling holes on PCBs. Because of how generally applicable it is, there are hundreds of ways to get solutions to the traveling salesman problem.

<h3>But Why Ants Specifically?</h3>
The next natural question might be along the lines of: "well if we have hundreds of solutions, why ants specifically?" This is because, unlike other popular methods like simulated annealing, Ant Colony Optimization (ACO) can also be continuous. Most algorithms are only discrete, meaning they just tell the order to go from A to B, B to C, and so on; continuous algorithms map out the exact path on a coordinate plane, making it ideal for circuit routing.

<h2>How do we Simulate Ants?</h2>

There's a lot that goes into it, but the most fundamental concept is <i>pheromones</i>.

<h3>Pheromones</h3>
A pheromone is just a way to mark a trail, which we'll illustrate with breadcrumbs.

<br><br>

Imagine you're at House A and need to find a route to House B. You know the general direction, so you'll head off that way, leaving bread as you go. 

<br>

<div class="post-image" style="background-image: url('media/pheromones/Diagram1.png')"></div>

<br>

You start with large chunks of bread, but they become progressively smaller as you start running out. Thankfully, you find House B and close the path!

<br>

<div class="post-image" style="background-image: url('media/pheromones/Diagram2.png')"></div>

<br>

The important thing to notice here is that the bread size is actually quite important.
We took a relatively straight path for this route, but one can imagine that a loop or overlapping paths might become confusing if all the bread is the same size. By having the size decrease as we move, someone can always find a path back by going for the next largest piece of bread, AKA following the gradient. By doing so, we have successfully traced a path between House A and B

<br>

<div class="post-image" style="background-image: url('media/pheromones/Diagram3.png')"></div>

<br>

Now, you send a friend back. They'll try to follow your trail back, but leave their own trail in case they get lost. They lose the trail a bit and keep wandering, but miraculously make to House A anyway, with an even shorter path than yours!


<br>

<div class="post-image" style="background-image: url('media/pheromones/Diagram4.png')"></div>

<br>

Next time someone traverses, they'll see a relatively large piece of bread at the base of the house and know to follow that one. They might find an even shorter path by wandering, and so on and so forth. With hundreds of trips (and wasted loaves of bread), you and your friends will likely converge to a pretty good solution. This is a pretty simplified version of the ACO algorithm.

<br><br>

In code, we implement this with the following steps:

<ol>
    <li>Send ants from A depositing "outbound" pheromones.</li>
    <li>Let ants randomly wander while depositing pheromones that decrease in strength each time they move,</li>
    <li>Upon hitting the target, turn around, start depositing "return" pheromones, and follow the outbound ones back.</li>
    <li>Upon hitting the home, turn around, deposit "outbound" again, and follow the "return" back.</li>
</ol>

This is the overarching concept, but there are also a few concepts that are essential to converge to good results:

<ol>
    <li>Pheromones decay over time. This helps prevent confusion from buildup or old trails.</li>
    <li>Ants have memory of where they came from and where they're going. This helps them converge to solutions faster, acting like a gentle nudge.</li>
    <li>Ants don't start following their comrads' trails until that trail reaches a destination. While not strictly necessary, this prevents a lot of <a href="https://www.youtube.com/watch?v=LEKwQxO4EZU">death spirals</a> (although this is accurate to ants)</li>
</ol>

<h3>PCB-Specific Modifications</h3>
This outlines the basics for a single-colony, single-line simulation, however PCBs need many colonies and many lines. To stimulate this, I introduced two simple changes.

<br><br>

Firstly, rather than having binary "outbound" and "return" settings on the pheromones, we have an integer counter which tracks how many targets they've hit. This tracker counts up until their count is the same as the number of targets, ensuring they explore all possible points.

<br><br>

Secondly, to deal with multiple colonies, ants would have a steering factor to avoid the pheromones left by other colonies. To prevent a half-half split between colonies, after a certain amount of time with an overlap, the strongest trace will be set as "dominant" and act as an absolute wall over the others, forcing them to reroute.

<br><br>

An as theory predicts, this does actually work. Basic one-layer boards almost always converge in a matter of minutes, and as long as there aren't too many points that are too spread out, it can even handle complex layouts like ESP32 development boards.

<br>

<div class="post-image" style="background-image: url('media/antpcb.png')"></div>

<br>

<h2>Performance Analysis</h2>

While it does almost always converge to a functioning solution (I plan to test this on physical hardware at some point) there are a few flaws with this method.

<br><br>

The first, most glaring one is performance. Speed and memory usage both scale exponentially with the size of the board and number of colonies, making complex layouts with hundreds of nets not feasible. Routing a simple QFN-based dev board takes ~10 minutes, I can't imagine how long it would take for a BGA-based board. A lot of this is due to the backend being written in plain JS.

<br><br>

The second is trace quality. Random exploration and turning radius caps are required for proper convergence, but they also bite us back. Small random deviations prevent the traces from ever being 100% straight, and wider turns occasionally result in ox-bowing at pads. It can also result in two-trace solutions, where two equally valid traces are both chosen, resulting in a weird "split" wire.

<br><br>

The third is more general usability. There are a ton of hyperparameters to tune for this, and I'm yet to find a combination which generally works across all different types of boards. Small adjustments are often required for convergence, which could be brute-forced if not for the horrible computational expense of running even a single combination.

<h2>A Cool Technicality</h2>
I did not go into this looking to make the world's best auto-routing algorithm. A ton of people over at <a href="https://www.flux.ai/">Flux</a> and who else knows where are already doing that. What I did want to show is what I find to be the cool and silly fact that one can route a complex electrical component using a ton of ants and time.

<br><br>

I guess my main point was to try to shrink the precieved degrees of separation between nature and technology, as much of the world around us is way more complex than we typically give it credit for.
