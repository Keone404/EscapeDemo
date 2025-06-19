# Week 15

### Labs

Summarize what you accomplished in the lab exercise this week. Include images

---

### Reading & Reflections

fill in with your thoughts

---

### Peer Support

Zijing Zou experimented with different art styles in Blender and we finally agreed to use red as the main color.

![5a7d125cc39dd850908092a27c00f3b](https://git.arts.ac.uk/24013126/Responsive-Environments-Blog-2024/assets/1218/9b1b185f-ba40-458c-a7f9-4e3fbb2d101e)

---

### Project Development

At the same time, Me and Qingyi started to set up surveillance cameras in the scene for the main use case. We created a CUBE as a trigger, and when the player walks into this area, the camera will switch to create a sense of realism that the player is being watched.

![4a8c053670bc05741ecb1f87f1032d7](https://git.arts.ac.uk/24013126/Responsive-Environments-Blog-2024/assets/1218/7cd8aaab-c5a1-4271-8b88-8e36d79d2c14)

It was also here that we encountered issues with the player controller we had originally created. This was a basic WASD control script, which was unable to adapt to consistent movement directions after multiple camera switches. We needed to modify it to ensure that after a camera switch, the direction controlled by the keys would not be inconsistent with the direction in the game, which would have been counterintuitive.

We added a cameraReference variable to monitor the current camera orientation in real time, ensuring that character movement is intuitive.

![Screenshot 2025-06-19 162559](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/34ec2990-57d6-4c02-8fab-0247f649d02e)

Then we found an animation asset that could be used to move characters.

![Screenshot 2025-06-19 163942](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/6a5f70f9-815c-4123-bbc7-7996046d45d7)

In the controller, calculate the angle between the character's current orientation and the target direction, then determine whether it exceeds the threshold. This controls the playback of the turn animation: use RotateTowards to gradually face the target direction, with a fixed rotation speed of 360 degrees per second, smooth but fast.

![Screenshot 2025-06-19 163808](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/24148967-9d61-4819-89e9-d71b0278633f)

