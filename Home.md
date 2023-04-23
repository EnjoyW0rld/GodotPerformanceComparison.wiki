# Godot C# and C++ comparison
## Brief description:
Godot is a free and open-source game engine that is used by game developers to create 2D and 3D games for various platforms, including desktop, mobile, and web.
Godot supports multip le programming languages- 
* C#
* GDScript
* Visual scripting (not anymore used in the newest verison)

Engine itself is written using C++ and allows user to add modules or change existing ones.
To create this prototype I red [official documentation](https://docs.godotengine.org/en/3.5/) of Godot 3.5, and explicitly [documentation on C# in Godot](https://docs.godotengine.org/en/stable/tutorials/scripting/c_sharp/c_sharp_basics.html) to learn how to connect and use it. To learn how to build and work with an engine itself I watched [this video](https://www.youtube.com/watch?v=RinPLX_Ei_o) to find out how to build Godot with C# module and [this playlist](https://www.youtube.com/playlist?list=PLZ2NyOcFnfQOko5ZysZeGkH3bfw2UtbOK) to understand how to implement and connect your own C++ modules

**Evaluation proposal:** Implement the same task solution on C++ and C# in Godot game engine to compare it efficiency in time it took to complete the task. As a testing task I will implement N-Queen solver.

**N-Queen problem:** The N-Queens problem is a classic puzzle and mathematical problem in which a set of N chess queens have to be placed on an N x N chessboard, such that no two queens threaten each other.

**Relevance:** Godot game engine is free and open-source, which makes it accessible and affordable for indie developers and game studious (Salmela.T.(2022)). It is being constantly updated and improved since 2014 till current moment(2023) not only by developers, but also by the community who are adding modules, documentation and tutorials (Flomén, R.,Gustafsson, M.(2020)).
* Salmela, T. (2022). Game development using the open-source Godot Game Engine.
* Flomén, R., & Gustafsson, M. (2020). Game developer experience: A cognitive task analysis with different game engines.

## Comparing N-Queen scale
For this test I compared time it takes to solve N-Queen problem with different amount of queens on both C# and C++ languages. I ended solving at size of 15 because after that amount of queens it takes way too much time for any possible game to do during runtime. Graph starts from 6 queens because for both languages solving queens from 1 to 5 takes one or less milliseconds.

![image](https://user-images.githubusercontent.com/94446951/233853168-ad42888a-58fe-421d-8696-fe2cf560fdeb.png)

Average time scale factor for C++ is 5.28 and for C# is 5.77 (this means that every next queen count will take approximately 5.28 or 5.77 more time then previous). 
## 