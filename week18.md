# Week 18

### Labs

Summarize what you accomplished in the lab exercise this week. Include images

---

### Reading & Reflections

fill in with your thoughts

---

### Peer Support

fill in with your own summary of what you discussed

---

### Project Development

This week, I have been assisting Qingyi with her work. Unfortunately, when we were finally integrating the content from all members of our group, Qingyi's section on circuit breaker games encountered many integration issues, forcing us to abandon this excellent content.

In order to maintain the integrity of the project after discarding a large amount of content, we needed to temporarily develop simple content as a substitute for the story. A password system with nothing much to say made its dazzling debut.

Yes, it's as simple as that. Once you enter the correct password, the ending CG will play immediately.

![Screenshot 2025-06-19 175708](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/2d20905a-f7f1-47ca-8d55-7c7f269ab1e2)

---

### Peer Support

This week Qingyi started working on Scenario 4 - Power Restoration System

She designed a classic electrical box minigame where the player needs to connect wires by rotating cubes - similar to a pipe connection puzzle.

She used models with a functional rotation mechanism to build this electrical box. Each square can be rotated individually and the player needs to plan the shortest and neatest connection path.

<img width="292" alt="ac960ad83163789655d82cf05456e74" src="https://git.arts.ac.uk/24013126/Responsive-Environments-Blog-2024/assets/1218/773bfc31-68d8-4972-a43f-9317d070cdef">

The PipesPuzzle.cs she created is a complex controller for the Pipes Puzzle game for electric gates, containing the core of the entire electric gate logic: UI, puzzle state, trigger mechanism, rotation determination, sound feedback, completion determination and animation control.
This electric gate game flow is:

* The player clicks on an electric gate entrance and enters the puzzle interface;

* Each Tile has a rotation state;

* The player rotates the Tile to connect the "start point" to the "end point";

Once a complete path is formed, it will be judged as successfully energized and the ending will be triggered.


```bash
{
public List<int> PipesTypeList;
public List<int> PipesPositionList;
public List<int> PipesSolutionList;
}
```
* PipesTypeList: the type of each tile (e.g. Straight, Elbow, Tee, Cross)

* PipesPositionList: initial rotation angle of each tile (e.g. 0°, 90°, 180°, 270°)

* PipesSolutionList: target angle for correct connection (used to determine victory)


Event triggered components after puzzle completion：

```bash
{
public actionsWhenPuzzleIsSolved _actionsWhenPuzzleIsSolved;
}
```
<img width="192" alt="b7e6d7ff466f32b36867ddbc70c9daf" src="https://git.arts.ac.uk/24013126/Responsive-Environments-Blog-2024/assets/1218/37719519-642a-4222-aad8-db2d970d8504">

Only when the lines are completely and correctly connected will the power be restored and the story move towards its conclusion.

<img width="176" alt="8bbe872f10fc41dd61101fcb7fef324" src="https://git.arts.ac.uk/24013126/Responsive-Environments-Blog-2024/assets/1218/a2ac4575-2334-4cb7-8a20-9affd47524ca">

Unfortunately, we encountered a large number of errors in the final stages of integration. While the electric gates were being made, she recreated a new file and got the gates working smoothly in it, however when we packaged them into the final complete file, the system kept displaying an error report, and we asked the professionals who told us it was a problem caused by different rendering methods and the use of an external system, coupled with the fact that different parts of the project were being made by different teammates and the code was conflicting.

---
