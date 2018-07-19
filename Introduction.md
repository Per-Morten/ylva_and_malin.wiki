# Introduction
Hello, and welcome to the development blog for Ylva and Malin  
If you have looked at the code before reading this post you are probably horrified, but good on you for going in here to read anyway :)  

The point of this post is to try to give a little context to the aforementioned code. What is it trying to do, why is it written the way it is, etc.  
So, without further ado.

## What is this?
Ylva and Malin (ym) is a hobby project I have been working on and (mostly) off with since the summer of 2017. It is a 2D RPG running on Windows and Ubuntu (or at least, insanely optimistically, it aims to be, sometime in the distant future). Together with the game are some tools, written to help with development.  

### Guidelines
The game and the tools are written with certain self-imposed restrictions/limitations/guidelines.  

#### Quality
The only indicator of quality is that the code works on my computer. The code does not have to be readable, scalable, testable, future proof, etc, unless I feel any of those aspects are really important for that piece of code. If some piece of code becomes a problem later down the line, I will change it then.  

#### Game
The game is written in C with minimal support from third-party libraries. Ideally, it should only use code supplied by the operating systems, and some OpenGL stuff. All memory will come from pre-allocated pools, leaving me in total control of the memory being used. C was chosen as a language mainly so I would not be tempted to fall back on the C++ standard library, and working with pre-allocated memory was decided out of curiosity.  

#### Tools
Tools are usually written in C++ or some other more high-level language. Additionally, restrictions on memory usage and third-party libraries are lifted. 

## Why do this?
Ever since I started coding I was very focused on writing nice clean code. Most of my problems were solved through established patterns, and I tried following a lot of best practice advice. However, I noticed that in my pursuits I often became paralyzed when confronted with a problem. Usually, this was because I wanted to solve the problem "perfectly" the first time, and I quickly fell into an unproductive loop where I struggled to call myself finished with a piece of code. It could always be better named, a bit more abstract, generalized or functional, etc. It could also be that I met a problem that I could not just slap a pattern or established algorithm onto, and I wouldn't know how to approach the problem as I was so used to applying standardized solutions. I, therefore, decided to create the Ylva and Malin project. This project is here to allow me to toy around with problems, focus on just solving them, and nothing else. I can guarantee that none of my solutions are optimal in any way, the solutions are usually me naively solving the problem.  

## Feeling So Far
So far the project has been a success. It feels quite liberating to just do stuff, and not care about the consequences. Some of my choices have come back to bite me though, for example, I had a fun out of bounds access bug in a global array which resulted in another global variable in a different file being overwritten.

## Future
My intention is that future posts will have more specific topics and discuss some of the choices I have made, however, I have put off writing the blog for far too long so I just had to start. Currently, I am working on the basic functionality of the level editor so that I can start loading proper levels into the game. Once the editor is finished I am moving over to create a simple profiler, following that I will look into a way of doing hot reloading. Once these tools are done, I am moving back to working on the game. I don't really have a clear roadmap for the game, but some of the features I want are dynamic loading of levels/content, some minor 3D effects (to play more around with shaders), and a multi-threaded entity component system.

With that I close my first ever development blog post, hopefully, it won't be too long before the next one shows up.
