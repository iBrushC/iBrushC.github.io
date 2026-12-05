Title: Continued Research at the Organic Robotics Lab
Description: Finalizing circuitry and designs for a bio-inspired fish robot
Image: fish-board.png
Tags: Research
Date: November 2026
Content:

Over the past semester I've continued my work at the Organic Robotics Lab, building the electronics and embedded software for a biomimetic tuna fish. It's been a great learning experience in R&D, and my skills across circuit design, prototyping, and testing have grown massively.

<h3>Effective Circuit Design and Prototyping</h3>

The gap between the fundamentals of circuitry and being able to design and build them functionally in a lab is large. I learned this last semester as well, but that was primarily using breadboards and plug-and-play Arduino modules. While the project has been slower development-wise, the number of electronic things in need of testing grew enormously.

<br><br>

<div class="post-image" style="background-image: url('/media/fish1.jpeg')"></div>

<br><br>

I've probably gotten twice as good at soldering on perf-boards, and can now competently throw together any circuit given the schematic or general idea and some components. Practice makes perfect, and through power modules, more compact prototype boards to go inside the fish, motor test fixtures, etc., I've gotten ample practice. 

<br><br>

I've also gotten to professionalize my existing PCB design skills. Up until this semester, I've been able to get by in all of my designs with EasyEDA, a software that lives up to its name through-and-through. It's far from perfect, but for the relatively basic, non high-speed high-power designs I was doing, it had everything I needed. That said, it's not used anywhere in industry because of aggressive vendor lock-in and limited features for advanced designs, so I took it upon myself to learn Altium. I chose Altium instead of Kicad primarily because I really don't appreciate how much manual symbol importing is required to use Kicad; maybe I'm lazy, but I just have better things to be doing than googling or creating symbols for the components I want to use.

<br><br>

I spent about a week going through tutorials then set out on my main objective to design the main fish control board. While I didn't personally think it necessary, our strange battery configuration (detailed later) would be made far easier with one, so my advisors pushed for it. After learning the software, it only took about a day and a half to design and validate the board, as it's relatively simple.

<br><br>

<div class="post-image" style="background-image: url('/media/GPIOS.png')"></div>

<br><br>

It's essentially a dev board with built-in 2S battery charging, IMU+power logging, and servo control. While the design didn't take a ton of time, I spent a while learning good fundamentals of layour, part selection, etc. before beginning. Generally, some of my learnings and considerations were:

<ol>
    <li><b>Power Zones</b>: dealing with two distinct power levels (2S 7.4V vs 3.3V everywhere else), set aside clear distinct regions for each. Cutout on the copper pour on the left side and corner to keep everything completely separate.</li>
    <li><b>Efficient Component Usage</b>: it's super easy to use way too many unique types of each component and run into a huge bill of materials or a bunch of overly large bags with individual 0402 cut-tapes in them. I was concious to reuse as many existing components as possible and change some values to eliminate unnecessary individual-use components.</li>
    <li><b>Effective Labeling and Segmentation</b>: While not explicitly required, it helped a lot with assembly to not be lazy with component labels and cram everything into an unnecessarily small area.</li>
    <li><b>Stack-up</b>:A four layer board with signal-ground-ground-signal to ensure integrity.</li>
</ol>

There were a lot of other individual considerations about part selection for cost, power efficiency, etc.. Notably, balance circuitry for the 2S was offloaded to a separate module we found on Amazon becuase the added complexity was not worth replacing a $4 board.

<br><br>

<div class="post-image" style="background-image: url('/media/adding_components.jpg')"></div>

<br><br>

We planned to get the boards manufactured and assebled for us, but the assembly fee was 8x everything else combined, so we decided on putting it together manually. After doing this, I am convinced there is an entire layer of hell where tortured souls seat 0402 and 0201 resistors on boards for eternity.

<br><br>

As of writing this, we have one board assembled but are yet to stress test it.

<br><br>

<h3>Battery and Power Systems</h3>

One of the core aspects of the project is <i>embodied energy</i>, AKA how do we fit power storage throughout the robot. While most robots have one section for batteries, we're aiming to spread the power throughout the bulk of the robot, enabling it to last far longer. The fish is a strategic choice for this because water is far more forgiving to a physically heavy, dense robot than something like a dog or humanoid.

<br><br>

<div class="post-image" style="background-image: url('/media/fish2.jpeg')"></div>

<br><br>

In our case, the power is stored in the flexible tail. Most batteries would either inhibit the tail's motion or not use the space to its fullest, so to maximize power storage, we're stuffing a redox flow, liquid battery inside. This can provide constant power for 16+ hours, but at low current for the entire time, meaning it can't drive the power-hungry motor directly. To solve this, we have an on-board LiPo that is continuously charged by the redox flow battery. This two stage design allows the best of both worlds at the cost of being an enormous pain to design electronics for. 

<br><br>

The first formulation of the battery would provide a constant 1.5V at 2A which is not nearly enough to charge a 2S LiPo, so we switched to a new Zinc-based cell type where each cell is ~1.2V at 0.8A. Strategically, the four chambers of the tail give four cells which can be wired in series to get about 5V at 0.8A. This alone saves a massive headache by letting us use USB-compatible charge circuitry for the LiPo (The TI BQ25886RGER in our case).

<br><br>

In between the deliberation and final circuit design, I made a few boards to measure the voltage and current draw through some janky ultra-low ohm resistors and helped with charge-discharge cycles to get battery profiles.
