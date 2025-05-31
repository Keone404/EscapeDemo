# Week 4

### My Work

This week, I took over the game that had been initially developed by my teammates and made some adjustments to the art assets. I began thinking about how to make the game look better. I realised that adding some randomly generated geometric shapes along the sides of the "track" could be a simple yet effective way to achieve this.

I needed the cube generation to be easily adjustable for debugging purposes, so I created a cube generation script. I designed two classes for this: BubbleSpawner, which is responsible for spawning cubes within a defined area — both initially and at regular intervals; and BubbleMovement, which controls the behaviour of each cube, including upward movement, rotation, opacity transitions, and lifespan.

![Screenshot 2025-05-31 213406](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/a76455a4-99b8-40b4-b5ae-39f533d40252)

The initial cube generation didn’t quite meet expectations — there were either too many or too few cubes, some appeared directly on the “track” causing clipping issues, and others continued spawning without disappearing, eventually overcrowding the scene. Fortunately, after revising the code and fine-tuning the generation parameters, these issues were successfully resolved.

![Screenshot 2025-05-31 212932](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/8f39cc55-e948-4833-bf92-7e160fb172c1)

---

### Reading & Reflections

fill in with your thoughts

---

### Peer Support

This week, according to last week's test, in order to keep the game time from being too fast or too slow, Zijing Zou reduced the acceleration belt , changed the ladder terrain, and adjusted the gravity of the ball, so that there would be no acceleration or jumping out of the screen to quickly pass or end, so as to make the game flow more stable

At the same time, She also adjusted the difficulty of the game according to the operation characteristics of arduino, so that the distribution of obstacles is more regular and diversified, and the trajectory test of the ball is more in line with the operation habits of the controller

![73070843-a0db-4cf5-b8ce-2460443848f1](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/e722096e-25d6-4b78-ae10-73258403edd4)

Qiying borrowed all the required ARDUINO modules from the college and initially wrote the code for them. She then connected the Arduino modules and uploaded the code. After testing, the sensor data was found to be fully functional.

https://git.arts.ac.uk/24013126/Responsive-Environments-Blog-2024/assets/1218/18f98c62-ab19-431d-894c-fe61e87bce41

---

### Project Development

Include ideas you had this week for your first project 
