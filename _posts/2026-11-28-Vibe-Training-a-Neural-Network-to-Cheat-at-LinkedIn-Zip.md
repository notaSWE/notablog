---
title: "Vibe Training a Neural Network to Cheat at LinkedIn Zip"
date: 2026-11-28
---

**Disclaimer so I don't get sued**: I have not actually submitted any model-assisted Zip solves directly to LinkedIn in any capacity; 100% of my submitted solves are organically mid.

![Unity Zip]({{ site.baseurl }}/docs/assets/2026_11_28_zip_thumb.jpg "Unity Zip")

Now with that out of the way, let's talk about the premise of this project.  For whatever reason I started playing the random LinkedIn games that show up on my feed and Zip is certainly my favorite.  It involves fast-paced path finding that rewards both mouse accuracy and, well, being good at fast-paced path finding.  In fact, the puzzle itself is a twist on a [Hamiltonian Path](https://en.wikipedia.org/wiki/Hamiltonian_path).  My initial thought process was to just see if I could make my own version of the puzzle in Unity because it is pretty simple.  But then I remembered seeing something about [Unity ML-Agents](https://github.com/unity-technologies/ml-agents) and I thought to myself, could I use ML-Agents to solve Zip Puzzles presented at random?

# So What is ML-Agents, Anyway?

ML-Agents is a toolkit for the Unity game engine that allows you to train a neural network using reinforcement learning.  Essentially you can create a Game Object in Unity that can be perceived as a non-playable character, configure a reward system, script game actions that receive positive or negative rewards over many instances of gameplay, and then apply the model post-training to have the NPC perform the learned traits live.  I decided a pixel-art Turtle would be a good representation of my to-become-proficient Zip solver, but more on that later.

# Step 0: Implementing Zip in Unity

In order to train ML-Agents to solve Zip puzzles, direct access to an actual implementation of the game was a necessity.  I created a new project in Unity 6 and created three Game Objects:

1. GridManager - takes optional input puzzle.json and builds puzzle grid comprised of instances of the CellView prefab
2. GameController - responsible for allowing movement and enforcing the rules of the game
3. Snake - tracks the actual path from 1 -> final cell and tracks visited cells along the way with a Line Renderer visual

A bit more about the CellView prefab:

- One grid cell
- Stores grid coordinates (X, Y)
- Can be 0; can also have a display number
- Tracks "has been visited" state
- Shows a number label and badge when the cell has a value
- highlights light blue when visited

Code is commodity at this point so let's just say my scripts were all handled easily by Cursor + Opus 4.5.  Yes, I am aware that dates this project back a year so let's just say there were some hurdles to overcome...anyway, here is a video of the solvable state of the game before moving on to the machine learning component:

<video controls muted playsinline preload="metadata" style="display:block; max-width:100%; height:auto; margin-bottom:24px;">
  <source src="{{ site.baseurl }}/docs/assets/2026_11_28_zip_demo.mp4" type="video/mp4">
  Sorry, your browser doesn’t support embedded videos.
</video>

A snapshot of the code at this point is available [on my GitHub](https://github.com/notaSWE/unity-zip).

# Step 1: Preparing for ML-Agents

At this point in time I took a quick look at the ML-Agents documentation:

[Read the Docs](https://docs.unity3d.com/Packages/com.unity.ml-agents@3.0/manual/index.html)

That seemed simple enough so I prompted the following, surely to provide a small bullet list of changes required to implement the above:

`Please analyze my Unity implementation of Zip and provide steps required to implement ML-Agents to train a model to solve Zip puzzles.`

Needless to say, it was a lot.

![ML-Agents Plan]({{ site.baseurl }}/docs/assets/2026_11_28_ml_agents_plan.jpg "Concise ML-Agents Plan")

# Step 2: Initial Training

I struggled through the ML-Agents implementation a bit but eventually got it to work.  So I started thinking of a way to better visualize our NPC; in the above gameplay demo you might notice that there's only a mouse cursor.  That doesn't help to give a sense of life to our agent, so I figured a pixel-art Turtle would do the trick.

![Turtle Sprite]({{ site.baseurl }}/docs/assets/2026_11_28_turtle_sprite.png "Turtle Sprite")

The next steps were to set the initial reward configuration.  As I mentioned earlier, ML-Agents uses reinforcement learning.  If you are unfamiliar with that you can kind of think about it the same way you'd give a pet a treat after doing something you want said pet to do more frequently.  Conversely, the premise of a negative reward exists as well; in Zip puzzles, we'd want our turtle to learn not to move in directions that make the puzzle unsolvable.

- rewardSolved: 1
- rewardStuck: -0.1
- endEpisodeWhenStuck: true (1)
- rewardInvalidMove: -0.01
- rewardStepPenalty: -0.001

The names are self explanatory, although the configuration itself is quite flawed.  In the above training configuration our Turtle Agent would only get a positive reward if it randomly stumbled across a valid solve for the puzzle.  This is completely doable in smaller puzzles, such as 3x3.  But would be nigh impossible in larger puzzle grid sizes...at least one would think.

Anyway, I began training on a very simple 3x3 puzzle over approximately 100,000 steps.  This resulted in a pretty dumb model that could be used in inference to occasionally solve 3x3 puzzles; poor visual demonstration below (see the console for solves):

<video controls muted playsinline preload="metadata" style="display:block; max-width:100%; height:auto; margin-bottom:24px;">
  <source src="{{ site.baseurl }}/docs/assets/2026_11_28_3x3_inference.mp4" type="video/mp4">
  Sorry, your browser doesn’t support embedded videos.
</video>

After the 3x3 training, I added 4x4 and eventually 5x5 puzzles as well.  Using ML-Agents you can "continue" a training with new training data from a previous model, so I did this with the assumption that:

1. Training on 3x3 for a while and demonstrating the agent could solve puzzles would be a good baseline for
2. Training on 4x4 for a while and demonstrating the agent could solve both 3x3 and then subsequently
3. Training on 5x5...so on and so forth

Unfortunately, tons of trial and error still resulted in a barely-solving 4x4 Turtle Agent.  Eventually I got frustrated and gave up, but at least I got a video of a few 4x4 solves during training:

<video controls muted playsinline preload="metadata" style="display:block; max-width:100%; height:auto; margin-bottom:24px;">
  <source src="{{ site.baseurl }}/docs/assets/2026_11_28_4x4_training.mp4" type="video/mp4">
  Sorry, your browser doesn’t support embedded videos.
</video>

# Step 3: Realizing My Folly

So what was actually preventing my hypothesis from allowing the model to become more proficient at higher difficulty puzzles over many training sessions?  In short, I was training the Turtle Agent to memorize puzzles rather than learning the ability to solve them generally.  The agent didn't actually explore; it repeated learned habits which just caused 4x4 and 5x5 attempts to fail miserably.

The solution?  Newer, more capable Anthropic models for one.  But more specifically:

A huge, mixed pool of puzzles rather than presumed sequential training sessions.  Also, some better logic for the training itself - in summary:

- Waypoint ordering: Forbids stepping on an out-of-order number or landing on the final number before every other cell is visited
- Flood-fill connectivity: Checks that every remaining unvisited cell stays reachable from the turtle's head - instantly preventing moves that split the board into disconnected islands
- Dead-end limit: Because a Hamiltonian path has only one endpoint, at most one unvisited cell is allowed to have only 1 open exit left (and none can have 0)

I also added some logic that would end the training episode as soon as the puzzle became unsolvable.  I added observations during training which effectively gives the agent more data about its surroundings during an episode.  Lastly, an updated, more complex (and flawed) reward config:

- rewardSolved: 15
- rewardStuck: -1.5 (with endEpisodeWhenStuck = true)
- rewardFirstVisit: 0.1 (oops)
- rewardLegalIncrement: 0.08
- rewardSkip: -0.3 (× number of waypoints skipped)
- rewardGap: -0.5
- rewardInvalidMove: -0.05
- rewardNoOpWhenAble: -0.01
- rewardStepPenalty: -0.001

<video controls muted playsinline preload="metadata" style="display:block; max-width:100%; height:auto; margin-bottom:24px;">
  <source src="{{ site.baseurl }}/docs/assets/2026_11_28_7x7_testing.mp4" type="video/mp4">
  Sorry, your browser doesn’t support embedded videos.
</video>

# Step 4: Achieving 8x8 Solves

After considerable trial and error I was able to achieve 7x7 solves on unseen puzzles, as demonstrated above.  However, the success rate was limited to 43% or so which was much lower than what I'd want, especially when designing a way to nearly auto-solve 8x8 Zip puzzles.  So what was the dilemma at 7x7?  Long story short, the Turtle Agent was being trained to "sweep" the border of the puzzle.  This was a negative learned behavior that presented itself in a variety of training configs, ultimately solved by implementing the following (shoutout to Gemini Neon):

1. Normalized sparse rewards: during the path to 7x7, reward complexity actually became our enemy which led to the border-sweeping behavior.  As such, it made sense to go back to basics with a simple +1 for winning and -1 for losing reward config
2. Native 2D Board-Game Convolutional Neural Network: upgraded the turtle's brain from reading the board as a flat spreadsheet of numbers to actually seeing it as a 2D picture, which is similar to how us mere humans would perceive the puzzle during gameplay
3. Least-Sure Backtracking Search: when the agent gets stuck, it rewinds to the decision where the network was least confident and tries the next-best move
4. Strict Sound Pruning at Inference: prevents the agent from leaving dead ends except for the final number of the puzzle, and prevents "walling off" the next required number

With the modified config I started an 8,000,000 step training, putting my GPU to work for a day and a half and yielding the best results of the entire project.  At this point it also became obvious that my visual representation of solves wasn't the best, so I added a fresh coat of paint to demonstrate how much better the Turtle Agent became at solving unseen puzzles.  Achieving a success rate of over 90% was an amazing feeling - the culmination of the project as follows:

<video controls muted playsinline preload="metadata" style="display:block; max-width:100%; height:auto; margin-bottom:24px;">
  <source src="{{ site.baseurl }}/docs/assets/2026_11_28_final_demo.mp4" type="video/mp4">
  Sorry, your browser doesn’t support embedded videos.
</video>

# Final Thoughts

So, would this model allow me to actually cheat at solving Zip puzzles on LinkedIn?  Probably, maybe.  But not in its state as a `.onnx` file - I'd need to build something like a browser extension that loads the model, identifies a Zip puzzle on screen, and then either a) draws an outline of the solve to the screen or b) performs the actual input itself.  At that point I am pretty sure this would be a bannable offense, so I'll just be happy with the fact that the Turtle Agent can easily solve 8x8 puzzles locally.

Anyway, if you are interested in reinforcement learning in any capacity I highly recommend checking out ML-Agents!

# Credits

[ML-Agents Tutorial Playlist](https://www.youtube.com/watch?v=bT3SV1SLqHA&list=PLWcLPdrF6kOnovZnG7VT86ffqdpOUcIUV):
