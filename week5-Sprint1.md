# Sprint 1 Documentation

**Project Title -** 
Bluespace
---

## Overview & Project Description

Boyang Zhao 24013372

>In the group project, I led the game's visual design, creating animations for scoring, victory, and game-over screens, as well as designing the overall aesthetic, including dynamic background "bubbles." I developed scripts for bubble movement, integrated Arduino with Unity for hardware interaction, and debugged and optimised the final demo.

Qingyi Gao 24013126

>For the group project, I combined hardware and software. Specifically, I was responsible for modelling the appearance of the joystick controller, developing the Arduino code and reading the orientation data from the BNO055 sensor and then transferring it to Unity via serial communication, while I created the Unity script to receive and interpret the sensor data and translate it into the movement of the ball in the game. Finally I tweaked the overall aesthetics of the game graphics and put together the controller.

Zijing Zou 24004769

>I completed the terrain construction of DEMO1/DEMO2/DEMO3 of the game, the parameter setting of the ball, the obstacle code and distribution, the collection code and distribution, the testing and adjustment of the physical system, the design style and music sampling, the Arduino design scheme diagram and the operation logic.

Mingjie Li 24012412

>I finished the interaction design and some functions of the game DEMO1/DEMO2/DEMO3. Specifically include: the calculation function and UI design of score and maximum score, the function and UI design of game victory and end, the implementation of acceleration and deceleration function between the ball and the floor, the particle effect of the ball colliding with the obstacles, the different visual effects of win/lose and the scoreboard, the optimisation of the overall code, and the creation of the physical model of the joystick controller.

---

## Overview & Project Description

The game is set in a future Earth where cities have extreme environments due to the long-term heat island effect, and the small balls symbolize the last vestiges of life. The city is shrouded in a Blue Energy grid (Bluespace), in which player-controlled balls traverse the desolate landscape in search of an energy source to reset the ecological balance.

---
### Game mechanics

Control the ball to move, avoid obstacles and pass through complex terrain, collect and reach the end

![2d9ff808-f5e0-4aa3-9cc4-2f7bb2e6c7ae](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/7551f861-468e-4e85-ad4b-e6f5785e809f)

The average game duration with keyboard as the operator is 30 seconds, and the average game duration with Arduino as the controller is 1 minute. The difficulty of operation determines the game duration.

Winning the game is determined based on two factors:

1.The number of points collected

![9c988b79-3714-440c-b1b6-1875fd69c730](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/bebab068-7c85-450d-b6ba-508a9a92670a)
![727f9188-6e93-4080-9a5e-469a3fc497b4](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/d0d3099b-6b81-42e9-b883-8d0d6f29e3b1)
![f87d9071-eeae-423d-8382-b5d92708426a](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/fc077c1d-7338-4974-9849-9949011f6c29)

2.Whether you can reach the end

![fe60aa47-5f00-410e-9b0a-f56271cbd316](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/620fc702-8b11-4bf9-983d-4cbd66492533)

Failure mechanism: The game ends automatically if you fall out of the game are

![0b6410cb-451a-4bdb-bc36-d0bfb77afdc8](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/d8ac27f1-481b-427a-b7a6-99db184e7c15)

### Terrian 

The whole terrain is cut into 11 pieces of two different colors, the main color is dark blue, combined with the theme of Bluespace, the purpose is to give people a sense of coolness and loneliness to escape the heat island effect, with suspended background squares and collected objects as visual effects, reflecting the future sense and the relaxed and immersive stream of consciousness of dreams

![21873a74-919d-44a9-b849-cabe830418f2](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/3cb434b3-fb84-4b84-ae31-3d8a9d5e6201)
![d2821d1b-b47a-49ae-ae9d-9957ebdaaf56](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/1fbba857-0198-4421-bc98-0fd34408fec8)

In addition to enriching the ball's trajectory and adding fun to the game, the terrain also uses gravity to appropriately accelerate or decelerate the ball, increasing the difficulty of the game.

Speed ​​bump or speed bump: Players will slow down or speed up when they reach this area Jumping platform: The player controls the ball to ride on objects to another step

![22d1c657-2e80-4ab1-b992-be427cebc9c4](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/8c332a6c-882e-4fb4-ad57-2fc09c4f3274)
![63b7c3eb-e497-4e26-bbb4-832c6a05649a](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/9dc3e644-b0dd-4139-9b30-2d95fc07344e)

### Obstacles
The game has fixed obstacles and moving and rotating obstacles.

Fixed obstacles： through the setting of left and right, prevent players from passing the level quickly and increase the difficulty

![b17e6706-7943-4628-afc7-b20e9a741eb4](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/4d4b2711-cc85-4842-beb9-62e56771c2a5)

Left and right moving obstacles: Interfere with the player's movement path through the movement of objects, increasing the difficulty of the game

![879dfeee-4bb1-4932-bd3b-5f30496775f1](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/1ccc22fa-cbf3-46eb-8db2-15168efb713f)
![1266f7e2-b3c5-4627-8225-05e5ebed5f4b](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/fbe7a4f3-5027-41a3-8b7e-1e23b854a07e)

Rotating obstacles: The rotation of objects causes the player to change the route of thinking and time to stop, increasing the difficulty of the game.

![235c3c17-f777-4db4-bdb3-c3799fd4b9ce](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/34ac4fe3-d055-4e7c-a0eb-9a86e68fd84c)
![a606b30a-f1cf-4ecd-983f-20e21e96d31c](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/9437bd37-ce43-4afc-bd3f-7fbb0d232816)

---

## Supplies & Materials

### Components Used:

Arduino Board: Arduino UNO
Input Components: Arduino 9 Axis Motion Shield BNO055
Additional Materials: wires, breadboard, Cardboard,tape

### Images:

![7e68db59-369c-4f55-8b3a-8b3ae1a85bb9](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/abf87a81-321e-43dc-acd3-a933e46d5cbe)

---

## Process
During the project workshop, we finalised the overall art style, and my role was to give our low-fidelity demo a complete makeover in line with that style.

<img width="398" alt="微信图片_20250531205518" src="https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/57753235-c907-4380-9fd6-6f0c9e1b91ab">

I started by adjusting the overall colour tone, steering it towards a more minimalist style. Then I noticed that the existing game scene felt too plain. I thought perhaps a few simple geometric shapes, gently floating in the background at random, could achieve the desired effect — making the scene feel more substantial without being too resource-intensive.

![21873a74-919d-44a9-b849-cabe830418f2](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/90add0b8-0961-4c4c-92d2-b274b3eefed0)

I implemented a script for generating cubes, giving us full control over their behaviour in the background — including their spawning, motion, and removal.

![Screenshot 2025-05-31 210033](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/eb0a1f2b-ad46-4cfe-ad01-cc2daee4a601)
![Screenshot 2025-05-31 210305](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/73c16fdd-d715-4d98-80e6-74d5edd7f140)

To make the game feel more complete, we needed more than just the core gameplay — elements like a scoreboard, victory and failure prompts were also essential. Some motivating or discouraging visual effects helped make this part more engaging (these effects were created collaboratively with other team members). A simple number showing the highest score might be enough to spark a player's competitive spirit. I also chose a pixel-style font that matched the game's visual aesthetic perfectly — it looks fantastic in-game.

![Screenshot 2025-05-31 205331](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/05b8c6b1-0dbf-4f44-b390-32b53a9e7bc4)
![Screenshot 2025-05-31 210713](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/3ad51eb1-9491-4bdd-99b2-0298afa3bb17)
![Screenshot 2025-05-31 210724](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/79513a4a-a63b-4ec5-9e8b-9abfd2e6536f)
![Screenshot 2025-05-31 205250](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/cca3e401-8eb4-4161-91cc-22c6f73b1da4)
![Screenshot 2025-05-31 205318](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/5d0ab95f-537a-4cab-a518-1e64ad14c384)
![Screenshot 2025-05-31 210820](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/e6f26d3e-673a-4c38-961e-33bc05785ff9)

---

## Video Demonstration

https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/b69105c1-0da2-4244-adc9-1530c102ac6a

---

## Final Images

![65cae7af-176b-458d-ad0a-34eda1ee8a02](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/2221d5a3-1818-4f0d-90ef-ec367dd78210)
![758592d4-150f-4c45-a6b2-20cab1247628](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/2db67747-520d-46a3-ae9e-c31aca5868e8)
![825f8378-4097-4fa7-b2de-65d9b02d93a3](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/0ea8c103-d03e-4b0c-aef9-5be1bd94e4c9)
![e877ccb8-1335-4244-ac1d-48a733ba2388](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/5ab32a8f-fbd4-4b6f-93b8-ed315e75f504)

---

## Arduino Code
The Arduino code for this project is available [here](https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/blob/main/arduino-code/controller.ino).

## Link to Unity Files

https://www.dropbox.com/scl/fi/joxzdzgwdmekzjbyyl93x/Sprint-1.rar?rlkey=gjtrduy1ip4padt4jmftlrqmp&st=kif9pbe5&dl=0

---

## Design Justification 

How to create a complete game with existing resources in a short time and simulate the existing game carrier is our choice. Based on the rolling sky, we changed the design style and game mechanism. Collecting blocks and avoiding obstacles seems simple. In order to make the game flow simple and the completion rate simple and easy to get started, we conducted five iterations through testing. Constantly modify the parameters and distribution of obstacles to make the game more interesting, and abandon the use of external resources but completely rely on their own basic modeling, which is definitely a good technical level improvement and exercise
