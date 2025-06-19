# Week 17

### Labs

Summarize what you accomplished in the lab exercise this week. Include images

---

### Reading & Reflections

fill in with your thoughts

---

### Peer Support

We have always wanted to enable the shader to support multi-light rendering, but this exceeded the capabilities of our modified Unlit Shader using HLSL. I had been stuck in the mindset that it was achievable and wasted a lot of time on this. With the help of my team members, I gave up on further developing the shader in this direction and instead focused on debugging the current shader to achieve the best possible results.

---

### Project Development

This week we started rendering the scene, because in the early stages our team member Zijing Zou rendered a proposal in blender that everyone was happy with, which was to create a flat, two-toned visual effect, similar to a manga or anime style shading effect. So me and Qingyi were tasked with replicating this style in Unity.
![598e9b1b2248a689f527ad86e2f7998](https://git.arts.ac.uk/24013126/Responsive-Environments-Blog-2024/assets/1218/61e4f90d-6407-4fa6-b5da-c918fdbb3a44)


Since the early rendering diagrams were completed using Blender's built-in pipeline, directly porting them to Unity did not produce good results. Therefore, we plan to use URP to recreate a shader to mimic the artistic expression of the scene in Blender's shader.

Because I am currently learning URP Shader Graph, me and Qingyi plan to use URP to create new shaders.

We used an Unlit Shader Graph and wrote HLSL code with the help of ChatGPT to obtain the direction, colour, attenuation, and shadow information of the main light source for lighting calculations in the shader to achieve the desired toon rendering, hard-edged shadows, stylised effects, etc.

Then we started creating our own Shader Graph, as shown in the image, which mainly implements the following functions:
Main Colour controls the base surface colour;
Uses the direction of the main light to determine hard-edged shadows;
Adds rim light/reflection;
Uses noise or step operations to create stylised shadows;
Finally, composes the colours and outputs them to Base Colour;
Supports URP lighting models.

![5d3170b334b9574a0acd76b2011b68f](https://git.arts.ac.uk/24013126/Responsive-Environments-Blog-2024/assets/1218/a9b17252-33e1-469a-95de-0d7c200f052a)

This achieves an artistic effect where areas illuminated by light in the scene are rendered red, while darker surfaces are rendered black. Unfortunately, the only scene light source that Unlit can recognise through code is directional light, and such ‘daylight’ light sources cannot achieve the beautiful effects seen in Blender. Fortunately, our URP allows us to place some Lit items in the scene so that the scene does not appear completely dark.

![Screenshot 2025-06-16 193423](https://git.arts.ac.uk/24013372/Responsive-Environments-Blog-2024/assets/1215/19390c6f-df05-48bb-b6e3-2e0b1e36c550)
