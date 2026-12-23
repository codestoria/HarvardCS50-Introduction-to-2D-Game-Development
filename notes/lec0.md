# Lecture 0: Pong and the Foundations of 2D Game Development


## Table of Contents

- [1. Why This Lecture Exists: A Story About Learning to Make Games](#1-why-this-lecture-exists-a-story-about-learning-to-make-games)
- [2. The Tools: Lua and Love2D](#2-the-tools-lua-and-love2d)
  - [2.1 Lua: The Language](#21-lua-the-language)
  - [2.2 Love2D: The Framework](#22-love2d-the-framework)
- [3. Why Pong? The Case for Starting Simple](#3-why-pong-the-case-for-starting-simple)
- [4. The Game Loop: The Heart of Every Real-Time Game](#4-the-game-loop-the-heart-of-every-real-time-game)
- [5. The Core Concepts You Will Use in Pong](#5-the-core-concepts-you-will-use-in-pong)
  - [5.1 Shapes and Text: Getting Something on the Screen](#51-shapes-and-text-getting-something-on-the-screen)
  - [5.2 Position, Velocity, and Delta Time: Making Things Move](#52-position-velocity-and-delta-time-making-things-move)
  - [5.3 Input: Making the Game Respond](#53-input-making-the-game-respond)
  - [5.4 State: Persisting Score and Managing Phases](#54-state-persisting-score-and-managing-phases)
  - [5.5 Object-Oriented Representation: Modeling Game Objects](#55-object-oriented-representation-modeling-game-objects)
  - [5.6 Collision Detection: The Rules That Make the Game Work](#56-collision-detection-the-rules-that-make-the-game-work)
- [6. What “Day Zero” Means: Building Up from a Window](#6-what-day-zero-means-building-up-from-a-window)
- [7. Summary: What You Should Take Away from Lecture 0](#7-summary-what-you-should-take-away-from-lecture-0)


## 1. Why This Lecture Exists: A Story About Learning to Make Games

Colton Ogden opens the course not with code, but with a personal story — because that story explains the design of the entire course.

As a child, Ogden loved playing video games and decided he wanted to make them. He went to a bookstore and picked up a book on 3D game programming that used an engine called Torque. When he opened the book and saw source code for the first time — dollar signs, ampersands, pipes — he was overwhelmed. He put the book away and did not look at it again. Later, by chance, he found *C for Dummies* in a Barnes & Noble. This time, with a different mindset, he enjoyed it, became more invested in programming generally, and eventually went on to explore other languages and frameworks. That path led him here, teaching this course.

The lesson embedded in this story is the course’s central pedagogical commitment: **game programming should not begin with an intimidating wall of engine internals**. It should begin with something small enough to hold in your head, but rich enough to contain the fundamental ideas you will use again and again. That something is Pong.

Ogden notes that when he was first learning, there were not many resources that taught game programming in the way he had hoped — resources that would help him make the *full types of games* he grew up loving: *The Legend of Zelda*, *Final Fantasy*, *Pokémon*, *Mario* on the NES, Game Boy, and Super Nintendo. The course is built as a response to that gap: a progression of replications of famous games, running “quite the gamut” from Pong (a 1970s classic) to Flappy Bird, Angry Birds, and beyond. Pong is first because, despite its simplicity, **most of the fundamentals of 2D game development exist within it**, and those fundamentals transcend Pong to every other game in the course.


## 2. The Tools: Lua and Love2D

Before writing a single line of Pong, you need to understand the two tools the course uses, because they shape how you think about game code.

### 2.1 Lua: The Language

Lua is the programming language used throughout CS50 2D. Ogden describes it as flexible, lightweight, and widely used in industry for scripting inside game engines.

Two features matter immediately for a beginner:

- **Syntax similarity to JavaScript.** If you have seen JavaScript, Lua will look familiar, though it has its own syntax.
- **Tables as the universal data structure.** Everything in Lua is stored in *tables*, which are conceptually similar to JavaScript objects. This makes data storage clean and easy: a player’s score, a ball’s velocity, a paddle’s position — these are naturally represented as tables.

The name “Lua” is Portuguese for “moon”. That is not essential to programming, but it is the kind of fact that makes the tool easier to remember.

### 2.2 Love2D: The Framework

Love2D (often written LÖVE) is a framework and runtime for making 2D games. It is fast, lightweight, and compiled in C++, but you script it in Lua. That combination is the key: **C++ speed underneath, Lua simplicity on top**.

Love2D provides the modules a 2D game needs: graphics, keyboard input, audio, and more. It does not try to be a full engine with a visual editor. Instead, it gives you a small, clean API and gets out of your way. Ogden mentions that Love2D’s API is “so nice and friendly, clean to use” that people have built 3D engines on top of it — a testament to how pleasant the framework is to work with.

Both Lua and Love2D are easy to download and configure for your operating system. You do not need a heavy installation or a proprietary editor to begin.


## 3. Why Pong? The Case for Starting Simple

Pong looks almost humorously simple compared to modern games: a few rectangles, some text, a ball. But Ogden argues — and the rest of the lecture demonstrates — that Pong contains a “deceptive amount” of the machinery of game development.

On screen, Pong has:

- **Shapes** (rectangles for paddles, a square or circle for the ball),
- **Text** (scores, “Welcome to Pong,” “Press Enter to Begin”),
- **Movement** (paddles controlled by input, a ball moving in two dimensions),
- **Collision** (the ball bouncing off walls and paddles),
- **State** (a title screen, a serve phase, a play phase, a score),

and all of these are implemented with the same primitives you will use in Breakout, Flappy Bird, and every later project. Pong is not a toy example bolted onto “real” material. It is the material, compressed into its smallest honest form.

The live demo in the lecture shows this concretely. The game boots to a title screen reading “Welcome to Pong” with a static ball and zero scores. Pressing Enter transitions to a serve state: player one serves, the ball moves toward player two, and the paddle on the left can be moved with WASD while the paddle on the right moves with the arrow keys. The ball bounces; a point is scored when the ball passes a paddle. Nothing in this description requires a large engine. Everything in it requires the concepts the lecture is about to formalize.


## 4. The Game Loop: The Heart of Every Real-Time Game

Before you can draw a window, you need to understand the structure that makes a game a game rather than a static image.

Every game, whether 2D or 3D, has an **inner game loop**. Ogden describes it as “a really simple series of steps when you look at it diagrammed out”. The engineering can become complicated, but the core idea is small enough to state plainly:

1. **Process input** — check what the player is doing right now (keys pressed, buttons held).
2. **Update the game state** — move objects, resolve collisions, change scores, advance timers.
3. **Render** — draw the current state to the screen.

Then repeat, many times per second.

The crucial insight is **why this loop exists**. A game feels real-time because it recomputes and redraws the world continuously. A static drawing program draws once and waits. A game draws, then immediately asks “what changed since the last frame?”, updates accordingly, draws again, and never stops until the game ends. That continuous cycle is what creates the illusion of motion and responsiveness.

Love2D is built elegantly around this idea. You do not write the loop yourself; Love2D calls *your* functions at the right moments in the cycle. Your job is to fill in the behavior: what to do when input arrives, how to update positions and velocities, and how to draw the current state. This is why the framework is a good teaching tool: it makes the loop visible without forcing you to manage the low-level details of windowing and event polling before you understand what a game *is*.


## 5. The Core Concepts You Will Use in Pong

The lecture lays out a set of concepts that, taken together, are the foundation of 2D game development. Each one is motivated by something Pong needs to do.

### 5.1 Shapes and Text: Getting Something on the Screen

The first step is drawing. Before Pong can be a game, it must be a *visible* program. That means drawing shapes — rectangles for paddles, a shape for the ball — and text for scores and prompts.

This sounds trivial, but it establishes an important habit: **a game is a program that produces visual output every frame**. You are not building a static page. You are building something that redraws itself continuously, and every visual element you see is the result of a draw call that happens inside the game loop.

### 5.2 Position, Velocity, and Delta Time: Making Things Move

Shapes that never move are not a game. Pong needs paddles that respond to input and a ball that travels across the screen. That requires two ideas:

- **Position** — where an object is in 2D space.
- **Velocity** — how fast and in what direction it is moving.

But there is a third idea that beginners often miss, and Ogden highlights it explicitly: **delta time** (`dt`). Games run on different machines at different frame rates. If you move a ball by a fixed number of pixels every frame, the ball will move faster on a fast computer and slower on a slow one. Delta time solves this by measuring **how much time elapsed since the last frame**. You move the ball by `velocity × dt`, so the motion is expressed in units per second rather than units per frame.

This is why the game loop matters beyond structure: the loop gives you a natural place to compute `dt`, update positions using `dt`, and keep the game’s behavior consistent across hardware.

### 5.3 Input: Making the Game Respond

A paddle that does not move is not a paddle. Pong needs to read keyboard input and translate it into paddle movement. The lecture’s live demo uses WASD for the left paddle and the arrow keys for the right paddle.

The conceptual point is that input is **part of the game loop**, not a separate afterthought. On every frame, the game asks: which keys are currently held? Then it updates paddle positions accordingly. This is the same pattern you will use for jumping in a platformer, firing in a shooter, or steering in a racing game.

### 5.4 State: Persisting Score and Managing Phases

Pong is not just physics. It has a **title screen**, a **serve phase**, a **play phase**, and a **score**. The game must remember which phase it is in and what the score is, and it must change behavior based on that state.

Ogden calls this “states so that we can persist things like score”. The idea is broader than a single variable: a game is always in some state, and that state determines what input means, what updates happen, and what gets drawn. In Pong, pressing Enter on the title screen does not move a paddle; it changes the state to “serve.” The same key has different effects in different states because the game’s state machine interprets it differently.

### 5.5 Object-Oriented Representation: Modeling Game Objects

Pong has paddles and a ball. Each has a position, a velocity, and a visual representation. You could store these as loose variables, but that becomes unmanageable as the game grows. Ogden introduces **object-oriented programming** as a way to represent game objects as actual objects — bundles of data and behavior that correspond to the things on screen.

The motivation is clarity: a `Paddle` object knows its position and how to move; a `Ball` object knows its velocity and how to bounce. When you later build Breakout, you will have bricks, a paddle, and multiple balls, and the object-oriented approach scales where loose variables do not.

### 5.6 Collision Detection: The Rules That Make the Game Work

Ogden calls collision detection “probably maybe most importantly” the thing the lecture will examine. In Pong, collision is not a detail. It **is** the game:

- The ball collides with the **top and bottom walls** and bounces.
- The ball collides with a **paddle** and bounces.
- The ball passes a paddle and reaches the **left or right edge**, and a point is scored.

Collision detection is the mechanism that turns motion into rules. Without it, the ball would simply leave the screen and the game would have no consequences. With it, every boundary and every paddle becomes meaningful. This is why Pong is a good first game: the collision logic is simple enough to implement from scratch, but the *concept* — checking whether two shapes overlap and responding accordingly — is universal.


## 6. What “Day Zero” Means: Building Up from a Window

The lecture closes by framing the first coding milestone in a deliberately modest way. Before Pong can have paddles, a ball, or collisions, it needs a window. The first code example is called **Pong Zero**, the “day zero update,” and its goal is simply to draw a window onto the screen.

This is not a throwaway step. It is the smallest possible proof that the game loop is running: the window appears, the loop begins, and you have a place to draw. From there, the course builds upward — shapes, movement, input, collision, state — in the same order the lecture has just laid out.

Ogden also mentions a small stylistic convention: every code example in the course has a moniker, “the whatever update,” inspired by the way software is often released as “the X update”. This is lighthearted, but it reinforces the incremental structure of the course: each lecture and each code example is a deliberate step from the previous one, not a jump into a finished engine.


## 7. Summary: What You Should Take Away from Lecture 0

Lecture 0 is an orientation, but it is not merely motivational. It establishes the conceptual vocabulary you need for every later lecture.

**The big ideas:**

- **Pong is not trivial.** It contains the fundamentals of 2D game development: shapes, text, movement, input, state, collision, and object representation. Those ideas transfer directly to Breakout, Flappy Bird, and the rest of the course.
- **The game loop is the structural core of every real-time game.** Input → update → render, repeated continuously. Love2D calls your functions inside that loop, so you can focus on behavior rather than low-level windowing.
- **Delta time makes motion frame-rate independent.** Move by `velocity × dt`, not by a fixed number of pixels per frame.
- **State determines meaning.** The same key can do different things depending on whether the game is on a title screen, a serve screen, or in active play.
- **Collision is not an add-on; it is the rule system.** In Pong, bouncing off walls and paddles and scoring when the ball passes a paddle are all collision logic.
- **Lua and Love2D are the tools.** Lua is a lightweight, table-based scripting language; Love2D is a fast C++ framework that exposes a clean API to Lua. Together they let you build 2D games without fighting an engine’s editor or boilerplate.

**The first concrete milestone:** draw a window (`Pong Zero`). Everything else in Pong is built on top of that window and that loop.

If you understand why Pong is worth studying, what the game loop is, and why `dt` matters, you are ready to start writing the code that makes the window appear and the ball move. That is exactly where the next step of the lecture begins.
