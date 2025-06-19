# Final project Documentation
## Project Title - Sanctuary

<img width="962" alt="截屏2025-06-17 23 18 29" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/4653f32d-766b-4530-b1bf-79a9637d88af">

Team Members: Zijing Zou, Mingjie Li, Qingyi Gao, Boyang Zhao

Platform: Unity (3D & UI Interaction)

Theme: Surveillance Capitalism, Algorithmic Control, Behavioral Modeling

Format: Interactive narrative exploration game

---

## Overview & Project Description

### Project Introduction

Sanctuary is an immersive narrative-driven exploration game that critiques the hidden mechanisms of surveillance capitalism through seemingly mundane daily interactions. Players step into the shoes of a new tenant moving into an ordinary house. However, every action they take—from unpacking luggage to scrolling through social media—is monitored, analyzed, and used to reshape the environment to their inferred preferences. The home becomes a subtle algorithmic trap.


![8debcd77817b8bb943dfabec95e81ebc](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/0775994d-3abe-426a-b3a1-1ecc4312304c)


The game integrates elements such as activities, social media, preferences, and facial information in modern life, collects information through interactive functions for dynamic feedback, and constructs a virtual world where information is collected and the environment is changed under surveillance. When the curtains are opened, the player realizes that he has already been under "surveillance", everything he sees is controlled, and everything he does is recorded.


<img width="1490" alt="截屏2025-06-18 00 12 16" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/d31776a5-f808-4094-9539-d831a85a648f">


Eventually, players realize they are not a free resident—but a subject of constant observation and behavioral manipulation.

### Thematic Core: Surveillance Capitalism

I think surveillance capitalism collects and analyzes user behavior data, predicts and manipulates user behavior to make profits. User data is transformed into commodities, and platforms use algorithms to make personalized recommendations, secretly guiding user choices, resulting in information power inequality. User privacy is violated, and the right to make independent decisions is weakened.Our main points of convergence in the game are:

1.Choice as Illusion: Game missions give players options that appear free but are algorithmically driven paths.

2.Behavioral Modeling: Every action—from liking a video to organizing objects—feeds into a profiling system that reshapes the game world.

3.Awakening Mechanism: Only at the climax (power restored, curtain opened) do players realize the room is a simulated prison, not a home.

---

## Supplies & Materials

### Technology Used:

1.Engine: Unity

2.Graphics system: URP + Shader Graph/Handwritten Shader/Blender

3.Audio system: AudioMixer + Reactive sound effect

4.Data System : Custom DataTracker module (Simulation Algorithm Model Construction)

5.Technical Implementation Path

① Model in blender and export it for rendering in unity

![0e6c0cd6-6bd4-4609-9a1c-29357698aef2](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/1500be2e-82a1-4b89-a500-06a42c139307)

② Build the game UI and mobile phone UI using the figma platform

![76a3b66c-6482-4bc8-bf23-074bae873f50](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/e86ea29e-4d2b-4cbe-a373-55643bea87ff)

③ Complete the game interaction with Unity and design the algorithm

![a665b9bf-37c6-4a7d-a989-82463c0d6451](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/c7ab8286-2d6f-4a4e-b7af-64ff454d295f)

④ Complete some animations with blender

![5f4d8683-c7ac-443f-8f8b-2d43c6693253](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/9a95162e-71cb-41e4-9a08-f8b1875b5f6f)

### Why do we choose unity

The core focus of this project is "seemingly free behavior but actually manipulated data systems", rather than augmented reality or immersive experiences themselves; Compared with the "technical immersion" of AR/VR, Unity offers a kind of "institutional immersion" : players operate in a familiar screen environment, but gradually find themselves within an invisible power structure - this is completely in line with the indifferent and compliant state of people's algorithmic manipulation in reality; The PC game/web version built with Unity can be widely distributed, and any ordinary player can experience it without additional devices. However, AR/VR requires dedicated hardware (such as AR glasses and VR headsets), which greatly raises the experience threshold and is not conducive to the popularization of this project in stages such as user research and questionnaire evaluation. Low-threshold interaction can better simulate the "compliant interaction state" that real users are in in their daily online life. This project is set as a virtual rental house with a fixed structure, emphasizing the sense of spatial oppression and systematic monitoring rather than the superimposition of real Spaces or the movement of spatial positions. Although VR/AR has an advantage in enhancing "environmental immersion", it does not generate additional narrative value in this project and may even weaken the design focus of "invisible monitoring" due to technical gimmicks.

---

## My Responsibilities & Contributions in Sanctuary

### Phone Interaction System & Core Mechanics

1.Designed and implemented the FaceID unlock interaction, using animation and mock camera capture to simulate facial recognition, with the player’s face dynamically displayed in in-game photo frames as a metaphor for passive surveillance.


<img width="959" alt="截屏2025-06-18 00 44 49" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/95fcf663-77ee-4a89-8dca-4c2614a1fde4">

<img width="926" alt="截屏2025-06-18 00 57 41" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/c26ca0cc-e2a9-44c9-a3c6-f594bd311cfa">


2.Developed a fully functional food ordering system inside the in-game smartphone UI, where player taste preferences affect the environment (e.g., fridge contents), illustrating how behavior feeds into environmental feedback loops.


<img width="926" alt="截屏2025-06-18 01 01 49" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/25b18b2b-1735-46c0-8263-125140e1ddd2">

<img width="941" alt="截屏2025-06-18 00 52 34" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/29f4a0a5-e101-48a3-ba44-baf87172137f">


3.Created a “Like → TV program change” logic, where liking Instagram-style videos triggers real-time updates on the room's TV content, enhanced with a transitional splash screen that foreshadows system instability.


<img width="941" alt="截屏2025-06-18 00 53 11" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/5a0fc96a-93b2-4241-aab4-3ecc26191a25">

<img width="1145" alt="截屏2025-06-18 01 25 06" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/c4b15e67-479f-4292-b56e-13cd0c506daf">


### UI Design & Flow Control

1.Built and organized mobile app UI pages, including the home screen, food ordering interface, payment pop-up, and order confirmation panel.


<img width="937" alt="截屏2025-06-18 00 46 58" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/59f391b6-374b-4f2d-9244-9eba7a110d3f">

<img width="937" alt="截屏2025-06-18 00 48 15" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/4949bdd5-0fc8-48d6-985b-af6689f072de">


2.Independently separated the "So Quickly" feedback pop-up into a standalone canvas and managed its display timing to follow the completion of key tasks.

3.Used Unity UI components (Canvas, Button, Image, Animator) and C# scripts to control transitions, visibility, and user interaction logic.


<img width="937" alt="截屏2025-06-18 00 45 46" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/0a5e4f74-c4d4-4124-83cb-270cf2af85c4">

<img width="937" alt="截屏2025-06-18 00 46 58" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/4989d615-584e-4b39-ba40-b3c7850a4fe2">

<img width="926" alt="截屏2025-06-18 01 23 54" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/14bab86c-945c-4def-a71a-93f7dce17a46">



### Technical Implementation

1.Used WebCamTexture and RenderTexture to capture and map the player's photo onto in-game objects dynamically.

2.Controlled animation-triggered UI transitions, such as triggering the smartphone model zoom-in after the character sits down.

3.Implemented responsive UI and feedback mechanisms based on player behavior, including object state changes, food type recognition, and real-time environmental updates.

---
## Process

### Design steps

1.Source of inspiration

2.Sceond-hand research

3.First-hand research

4.Define the problem

5.Design framework

6.Game mechanism

7.Storytelling

8.Visual design

9.Scene design

10.Design result

11.Evaluation

12.Reflection and improvement

### Source of inspiration

Our proposal was inspired by the question about Pokémon information surveillance in Shoshana Zuboff on surveillance capitalism | VPRO Documentary

![c83679cc-cd9b-4901-bc13-cc8e48ce8a79](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/b4a71df7-8e96-4a7c-b3fd-60f5c4b15b1a)

LINK：https://www.youtube.com/watch?v=hIXhnWUmMvw

![0c4f3a6a-1dac-4e1b-822f-2bb2f2effeec](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/00163de9-2c95-4a2e-bea8-ecfb9fc3c981)

It explains that under the commercial model, personal information cannot be hidden, even if the interactive logic seems simple and the audience is mostly children and teenagers.

AR games like Ingress and Pokémon Go bring advertising opportunities from online to offline, serving physical stores in the most direct and effective way: it no longer needs to apply complex algorithms to analyze players' movement trajectories to portray their behavior patterns, because it can directly take players to any location in real life through game settings. For example, in Pokémon Go, developers can bring business to stores by setting them as supply stations or gyms, and merchants can also attract Pokémon to gather around their stores by purchasing lures, thereby attracting players chasing Pokémon to enter the store for consumption. LINK : https://www.thepaper.cn/newsDetail_forward_1506267

Shoshana Zuboff’s new book, The Age of Surveillance Capitalism, the author holds the augmented reality game up as just one example of a new form of capitalism – one that trades predictions about our seemingly innocuous behaviour, such as where we’ll go, what we’ll see on our way and what we’ll do, for profit. “I think everyone is kind of feeling this problem, without knowing what to call it, or to think about it,” Zuboff says. “There’s nothing inevitable about technology or capitalism. The idea that digital surveillance is inevitable – that’s just invalid, and we can’t let them get away with it.”

Zuboff’s central argument is that technology corporations, building on the data extraction and predictive power originally demonstrated by Google, have found a way to turn human behaviour into raw material that can be used to make predictions about future behaviour. That predictive capability is sold onto other corporations, and increasingly encompasses not just our behaviour online but everywhere – from where we go after work to what kind of clothes we like, the coffee we buy and the people we know. That means turning our behaviour – even the intimate, personal moments, such as a wedding proposal or a miscarriage – into something that can be monetised, used to direct us towards certain locations or to act in certain ways.

![c884d80a-f8c0-41a9-a306-46431a8aed5f](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/118c5450-e6e3-4970-905b-6a2f6e441027)

### Second-hand research
Colin J. Bennett et al. pointed out that most people assume by default that "surveillance is targeted at others" and are not worried about themselves. Therefore, they seldom reflect on its normalization mechanism. The algorithm is not transparent. People do not know what kind of data of theirs has been collected, and they believe that the algorithm based on preference recommendation will not threaten their cyber security. When everyone bears similar risks, risks become normalized, Shoshana Zuboff pointed out in "The Age of Surveillance Capitalism" (2019). Since monitoring behaviors are usually packaged as "free services" or "personalized experiences", users gradually get used to and accept this kind of data exchange by default

Data are widely collected through search records, click ads, social media interactions, etc. Advertising companies construct "behavioral surplus" through algorithms and then sell it to third parties. In scenarios such as smart buildings and wearable devices, the system continuously collects location information, physiological data, and environmental parameters. Many users are unaware of this. As Tu Le et al. Points out, about half of the respondents have no idea how IoT collects and uses their data. Frank Pasquale's "The Black Box Society" (2016) analyzes how various business and government systems (such as credit scoring, recruitment algorithms, law enforcement risk control) process data and make decisions in an opaque manner, and then sell them as services

#### Reference
[1] Comer, L., Donelle, L., Marionette Ngole, Shelley, J., Kothari, A., Smith, M.J., Shelley, J.M., Stranges, S., Hiebert, B., Gilliland, J.A., Burkell, J., Cooke, T., Hall, J. and Long, J.A. (2023). An investigation of media reports of digital surveillance within the first year of the COVID-19 pandemic. Frontiers in digital health, 5. doi:https://doi.org/10.3389/fdgth.2023.1215685.

[2] Le, T., Wang, A., Yao, Y., Feng, Y., Arsalan Heydarian, Sadeh, N. and Tian, Y. (2023). Exploring Smart Commercial Building Occupants’ Perceptions and Notification Preferences of Internet of Things Data Collection in the United States. arXiv (Cornell University). doi:https://doi.org/10.1109/eurosp57164.2023.00064.

[3] Pasquale, F. (2016). The Black Box Society — Harvard University Press. [online] Harvard University Press. Available at: https://www.hup.harvard.edu/books/9780674970847.

[4] Stuart, A. and Levine, M. (2017). Beyond ‘nothing to hide’: When identity is key to privacy threat under surveillance. European Journal of Social Psychology, 47(6), pp.694–707. doi:https://doi.org/10.1002/ejsp.2270.

[5] Zuboff, S. (2019). The Age of Surveillance Capitalism: The Fight for a Human Future at the New Frontier of Power. [online] Harvard Business School. Available at: https://www.hbs.edu/faculty/Pages/item.aspx?num=56791.

### First-hand research

#### Questionnaire results

![b0a1a8d8-367a-42c7-843c-5c525b73433d](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/81e6758c-b9fb-462e-9415-c5e2458d1566)

![a70955ae-27b7-4432-8bdc-c8886f584f07](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/0e979319-90ce-4de2-945a-0d9cdfa800ce)

From the selected survey result, we observe that the participant is aware that apps collect data (score 5) but only somewhat understands which companies do so (score 2) and has limited engagement with privacy policies (score 2). They believe their data is likely to be sold (score 3) and have a moderate understanding of algorithmic recommendations (score 4). While they show some indifference toward data being used for ads (score 4), they do not believe privacy is unnecessary (score 1) and are moderately concerned about data misuse (score 3). Behaviorally, they occasionally use privacy tools like ad blockers, incognito mode, and frequently modify app permissions, suggesting partial but not fully active privacy defense.

#### One-on-one interview mind map

![06c1099d-e546-4cab-bc9b-db5ea3110469](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/fc5cda3a-258d-4f6e-b438-1d6b3335d3dc)

The research results show that users generally ignore the information collection behavior when using platforms such as Instagram and Uber Eats. The main reasons include cognitive ambiguity, default acceptance, convenient exchange and information burden. Although most users know that the platform collects data, they are not clear about the specific content and purposes. They often accept permission requests by default and do not read the privacy terms. The convenience provided by the platform (such as accurate recommendations and smooth operation) enables users to downplay their concerns about privacy. Meanwhile, the complex terms and the lack of guidance in the interface have exacerbated the information burden. Even if users are occasionally alert to precise push notifications, they will still continue to use the platform. This state of "knowing but not feeling" constitutes the social psychological basis for the normalization of monitoring.

#### Problem Space
In the contemporary platform-dominated digital life, users constantly generate data that can be tracked and analyzed in their daily operations (such as giving likes, placing orders, and watching recommended content), but most people maintain an "unconscious" or "default acceptance" attitude towards this. This attitude not only intensifies the development of surveillance capitalism, but also blurs the behavioral responsibility and freedom of choice of individuals in the digital space.

#### Research Question
How can an interactive narrative game reveal the mechanisms of everyday data surveillance and challenge users’ passive acceptance of being monitored? emotion. It is often used to express nostalgia and family affection.

---

## Design framework

### Project Goal

This project aims to reveal the naturalized logic of surveillance capitalism in contemporary society through an immersive interactive narrative game set in a virtual rental house. Through the correlation between game mechanisms and user behaviors, this paper explores how individuals are tracked, predicted and manipulated by the data system in their daily choices. The goal is to prompt players to reflect on their own data situation through experiential game design and evoke a sense of crisis regarding the transparency of digital identities.

### Theoretical Grounding
The Theory of Surveillance Capitalism (Shoshana Zuboff)
The game system serves as the "behavioral future market" for predicting and transforming user behaviors.

#### Participatory Social Critical Play Design (Mary Flanagan, Critical Play)

Games are not only a medium of entertainment, but also an experimental field for revealing the systematic power structure.

#### Behavior Manipulation Model (Fogg Behavior Model)

The game mechanism induces users to authorize and comply by using rewards, convenience and emotional drives.

#### Interface Politics

The game interface design simulates "beautified control", enabling players to actively cooperate with the system modeling.

#### Player Persona

The player takes on the role of an ordinary individual renting a highly digitalized and intelligent rental house

At the beginning of the game, they were indifferent to privacy/data

As the game progresses, you will gradually experience how daily choices are tracked, predicted and labeled

### Core Mechanics

![915dd27b-eac8-460f-a07f-ab5d64c3295f](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/d3b4383d-0927-4cd5-9af2-d137b443b7c5)

---
## Game Mechanics 

### Interactive Daily Behavior System

Players interact in seemingly ordinary daily activities (such as ordering takeout, liking videos, packing luggage), and the system records these behaviors and feeds them back to the environment, reflecting the concept of "behavior is data".

### Behavior Feedback System (Behavior-Driven Environment)

1. Arrange items → scene style (neat/messy) changes
   
2. Ordering behavior → refrigerator content changes
   
3. Liking videos → TV content updates synchronously
   
These changes are controlled by Unity scripts and use Animator to implement gradient animation and switching.

### Task-Driven Progression

Each action is connected to the next task, such as:

1. After entering a new room, pack your luggage → guide the luggage game
 
2. After ordering, find that there are no dishes → guide to the refrigerator
   
3. The voltage is unstable when browsing the video → trigger the power switch task

### Storyteliing

![WechatIMG3249](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/19682a52-3cfa-4aa8-ad86-2071da483636)

The player takes on the role of a tenant who has just moved into the Shelter Apartment. The Shelter Apartment adheres to the principle of serving all customer needs. By investigating the player's data, it forms a behavioral prediction model to create a personalized experience for the tenant's life. When the tenant submits an information form upon moving in, her information will play a crucial role in the construction of the house. Besides the information submitted voluntarily by the tenant, When the tenant is organizing her belongings, ordering takeout on her mobile phone or watching videos on her phone, the house will automatically generate corresponding changes based on her actions (but none of these contents will be told to the tenant). In the later stage of the game, the tenant gradually discovers that this apartment is actually collecting her information. By cutting off the power and drawing the curtains, she realizes that she is not in the apartment but in a panoramic prison that is constantly under surveillance
   
### Final Reveal Mechanic

The player restores the power by connecting the power switch, and the camera rotates to reveal the "truth outside the window" - the whole house is actually a surveillance facility.

### Visual design
This game adopts a red and black color scheme and a collage UI style, aiming to create a continuous sense of tension and visual disturbance, imitating the fragmented information bombardment and emotional manipulation mechanisms in real digital platforms. The low-polygon modeling style provides an abstract, flat but highly metaphorical virtual space, making the entire "rental house" no longer a warm private residence but a behavior collection container reconstructed by algorithms. The overall art language serves the core concept of "systematic control beneath the surface of daily life", enhancing the critical gaming experience of players.

#### Why adopt the red and black color combination
This game adopts a red and black color scheme, aiming to convey the psychological oppression and behavioral manipulation brought about by surveillance capitalism through high-tension visual language. Red and black, as a strong contrast color combination, can effectively evoke players' unease and tension, intensifying their anxiety and alertness in the monitored situation. Black symbolizes systems, concealed power structures and intangible algorithmic control, while red represents warnings, emotion capture and exposed data prompts. The interweaving of the two presents a state of "being seen but unable to resist". At the interaction level, high-contrast color schemes help guide players' gaze, highlighting key interactive elements such as cameras, permission pop-ups, and system feedback, enabling players to focus their attention on the controlled behavioral nodes.

![f3fd21ce-2045-4735-bc14-11f524592945](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/5b81559a-d87d-414d-8585-b06a0c0ae650)

![bf12bca5-97f1-4f4d-927e-58a718187a41](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/49975d25-f75e-4dce-8d63-869656e17c98)

#### Why use Collage-style UI

This project adopts the Collage UI style, aiming to metaphorically represent the nonlinear and fragmented information input and emotional manipulation in the information age through fragmented visual language. The user interface in reality is filled with mixed contents such as pop-ups, advertisements and recommendations, which is essentially a kind of systematic visual control. The collage UI not only restores this chaotic state, but also breaks the conventional neat business interface through its anti-aesthetic features, creating a sense of incongruity and triggering critical thinking among players. Meanwhile, the collage images have good composability and symbolic power, and are suitable for presenting system feedback such as data tracking and sentiment analysis, making the interface not only functional but also enhancing the metaphorical expression of the monitoring theme.

![db9212d6-574f-4dc0-a966-a4c42dd1222f](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/dc9360d5-f0b3-492d-8c53-aa273a714a71)
![5ebb495f-3c42-486d-a333-918932fed35e](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/cdfe2049-81db-4738-a213-7ea5c18da053)
![9546369d-b38d-45ca-9341-f3b255535f16](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/5e9087a3-2283-4670-841b-bc4182fc7844)


### Scene design

#### Reference

This game selects "Panoramic Prison" as the scene design in order to concretely monitor the power structure in capitalism through spatial metaphor. The panoramic prison originated from Foucault's theory of power. Its characteristic is that the central control tower may always be watching each individual, and the individual cannot confirm whether they are being observed, thereby generating self-disciplinary behavior. This asymmetric observation structure is highly similar to the collection, prediction and induction of user data by contemporary platform algorithms. In the game, although players are in a rented house, they are always in a state of being "watched", and every action they take will be recorded, fed back and modeled. The various spatial blocks in the scene (such as permission gates, rating walls, training mirrors, etc.) have strengthened the mechanism of "compliance is privilege", causing players to gradually lose their sense of freedom in the process of constantly pursuing convenience and levels. The panoramic prison not only creates a sense of oppression and psychological anxiety, but also allows players to personally experience the omnipresence of systematic control, revealing a core truth: You think you are a free individual, but in fact, you have been precisely model and predicted by the data system. This spatial design becomes the key link between the game mechanism and the narrative.

![cb0c35cc-7bc7-4149-a59d-725fa68b7ab8](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/697de813-98f9-443f-b5ff-5c55b02966db)
![b76845d1-62ed-4fbf-a983-4eb8cb7ac53d](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/fc96b741-a8bb-43a8-8b79-70ce41ef9084)

#### Draft

![32638f83-ba71-4160-a038-ae4a1bfdbb9b](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/c143cd3a-4d07-4e94-a50d-d9d975212e8d)
![c4367f9f-4b57-49d8-a2f3-c02f5c89ba1d](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/f4843014-b30e-4fa6-8284-f3cc1bd1ffd5)

#### Outcome

![c39bde87-a290-4a7b-beb3-017e7b7d3959](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/a2149f64-9cda-4b21-837a-dc6c09a490fc)
![fb3dc17a-0919-4578-9333-66be35d8d847](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/0b285e82-ec8c-4ce4-84f8-a6cabb63f76b)

#### Interior design of the house

This game selects "rental houses" as the main interaction scene in order to create a sense of dislocation where "private Spaces are fully monitored". The rental house symbolizes the most personal and safest space in daily life, but in the game, it is filled with smart devices and data feedback systems, metaphorically suggesting that under surveillance capitalism, even the most basic living space cannot escape algorithmic modeling and behavioral prediction. When players act in a familiar and limited space, the more relaxed they are, the more likely they are to expose their true habits, thereby deepening the system's learning and control over their behaviors. In addition, the game adopts a "third-person perspective" to simulate the monitoring perspective of the platform, allowing players to gain a detached awareness in the process of "seeing themselves being seen". This perspective design breaks the traditional immersive experience, placing players in the position of being observed, creating a sense of alienation and oppression, making them realize that they have been framed by the system as "predictable users". Through the distortion of private Spaces and the intervention of others' perspectives, the game reveals the monitoring mechanisms behind seemingly free life in modern society and intensifies the critical experience of the platform's control logic.

![548204e0-846a-4080-9802-55dccbc0de0f](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/0d46999a-19d8-4b2d-82df-fc8f11a74b3c)

![bf12bca5-97f1-4f4d-927e-58a718187a41](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/076d556f-52e8-4c83-adb0-439c01315a4b)

![2e81c44c-03c6-4a4e-b5a9-f7aa42d4e8a4](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/5824a4f0-1620-4c02-a27a-5d48fac932b7)


### Cinematic Language

#### Black Screen Dialogue

1. Function: used to introduce background, provide plot hints and psychological guidance.
   
2. Implementation method: Use Canvas + Text components + Animator to fade in and out; typically at the beginning of the game or before the task switch.
   
3. Effect: Create immersion, let the player feel the existence of "guidance" or "system prompts".


<img width="942" alt="截屏2025-06-18 01 53 02" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/7ff67c68-cfb1-4333-9cdb-cd1126be3d58">

<img width="942" alt="截屏2025-06-18 02 00 06" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/531eebe8-8cc1-494b-bfae-78259b13e56d">


#### Surveillance Camera View

1. Function: Show space through fixed or high-position camera perspectives, and create a sense of being observed.
 
2. Implementation: Use Unity's Top-Down camera or set a post-processing Shader lens effect (such as scan lines, black and white filters).
   
3. Effect: Simulate the surveillance screen to suggest that the player is in a "surveillance state".


<img width="942" alt="截屏2025-06-18 01 55 54" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/55162eb3-cf9f-433e-8c96-a029486ba13a">



#### Phone to Fridge Transition)

1. Function: Promote the close-up of the lens to enhance the gaming experience.
   
2. Implementation: Use UI Button → Change the material map of the model in the scene (such as food in the refrigerator).
   
The lens switch from UI to 3D scene maintains a fixed angle of looking down to enhance the feeling of "algorithm controlling reality".

3. Effect: Emphasize the interactive mixing of reality and virtuality, facilitate interactive games, see feedback clearly, and increase the experience.


<img width="926" alt="截屏2025-06-18 01 01 49" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/943fec9f-4928-4756-85ff-42bd2893357c">

<img width="941" alt="截屏2025-06-18 00 52 34" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/3df13ea4-7a26-4d86-82bb-de760122fee2">


#### Rotating Reveal Shot

1. Function: The truth is revealed-the curtains open after the switch is turned on, and the camera rotates to show the real world.
   
2. Implementation: Match sound effects and UI flash screen to enhance the emotional impact of the "awakening moment".
   
3. Effect: Rescue the player from the surveillance state, and use the rotating camera to give a panoramic view of the entire environment, which also symbolizes "cognitive change", reveals the truth, and sticks to the theme


<img width="1490" alt="截屏2025-06-18 00 12 16" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/f60962e5-ca49-48fd-a863-f2f07f09cde0">

---

## Design result

### Scene 1 - Check in

When a tenant moves into a rented house, the landlord requires them to fill out an information form to collect tenant information (submitted voluntarily). The landlord then introduces the house to the tenant. For the first time, the tenant finds that the interior decoration style suits their preferences

![bbe4d1f5-4bd9-4068-a7d5-0cddf97d74ee](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/347b8f56-6977-46e2-b5b1-bb27575a3a24)
![23bdf980-5031-47a8-b573-f8643579c8fe](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/dd369148-0004-4ab5-88cd-e8aaf7518356)
![ca9c0c10-6922-4255-98eb-67216a663c7e](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/9799a5b0-74b8-475e-9180-d093772ff55e)

After the tenant has visited the room, they try to tidy up their clothes. The game system determines whether the player is an organized person or a casual one based on the placement of their items, and generates a personalized house appearance according to this behavior

1.Put things neatly -- trigger scene clean


<img width="942" alt="截屏2025-06-18 01 58 58" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/355c4650-e740-40b3-a759-744206e931c8">
<img width="942" alt="截屏2025-06-18 01 55 54" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/abdf48be-e7f0-431a-8cfd-8379a4730c2f">


Pile things randomly -- trigger scene messy


<img width="942" alt="messy" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/1c25826d-77fb-422f-8300-d7d84253e94f">

<img width="883" alt="截屏2025-06-18 02 41 41" src="https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/ade0ed86-b7d3-4800-a3ae-13320c917e2f">

### Scene 2 - Order takeout

Players are guided to order takeout through the dialog box on their mobile phones. The phone recognizes the player's face and feeds it back in the photo frame of the furniture. The game system will infer the player's dietary preferences based on the player's food choices and feed it back in the scene items. These changes are all silent and the player won't notice them immediately

#### Face recognition generates photo frames

Original photo frame

![3a40f21d-edce-417d-afc7-b2b8c3ec37a3](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/fc03bc93-20a4-4d37-8bc9-1ab17eeaf348)

After identification

![96af1daa-b56a-4bfa-bad5-8425bb497b20](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/40b2db36-35c9-48d0-944a-48a328600a17)

![41944119-fab4-4bcf-81a4-54d518eecda8](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/4d6e8953-2454-4cea-abee-c6d6fe73a1d3)

#### Ordering food generates the food on the refrigerator and the cabinet table

Original
![ba52a679-036c-4f7c-bc1f-6307b1cb1198](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/059f7f0a-aa4d-4c09-bc91-99630f063b71)
![80d172ea-f289-4801-bec6-4f24ae7df039](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/e1a35ff0-bb32-49c3-b18d-07d4a9f59325)

After ordering

![710ad4b9-e8a1-496b-9567-55a9f3981381](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/cda85e7c-1ffe-4db8-ac82-1840ac4eef7a)
![23b71edf-485e-4d70-8bb6-de096f8c84a5](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/d3a64145-e416-4826-9a2b-8b52304c6abc)
![b7232d80-bc24-4a9c-86a0-2cf55061f637](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/2d442140-31ca-473d-8529-1f4a938183ae)


![3b213fa6-2ade-4917-9866-351ba7f84ba2](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/7d4c409f-19ed-4d0c-9fbf-41b6640d07a5)
![09513be9-223f-4215-9064-0214c6501749](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/94cb6acc-9d23-4f56-9a79-dd16e196468e)
![15bd7a5c-a278-4ad6-a9f4-c4df2d3adb5a](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/884a8ed2-cea2-4c4b-b948-a16980ca1b73)


![7fef5ac1-0acd-41e6-b511-3a4aa1fc2c4b](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/8dbe5d25-1551-412f-bbd3-b7632bf1b80b)

![a381c224-3b6a-41ac-a660-34e3e7bfce77](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/a5dd4cdc-ef0a-4930-8434-1d8c72c454ed)

![6c47dc96-372a-43c5-a569-3158a204d0e0](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/e5faa867-6aae-4e6a-8293-91abf6f2d898)

### Scene 3 - Browse social media
Browsing social media, it was found that the TV suddenly pushed personalized content

Before give a thumbs up
![c7dfda5b-260e-4d79-a336-b305cae7b8e0](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/4f48793c-fee2-402d-b0d9-fe1b6b85086c)
After giving a thumbs up（There are four videos, taking only one of them as an example）

![800b74d3-c364-4c97-8357-ea6d38cb29b5](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/77e4166c-0b9b-4447-9fa9-f18636f99447)
![8f4abce9-a17f-4588-8172-eaf38c0ca323](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/bd97218d-2f39-47b7-84bd-f8932a33288e)
![3cba9571-707f-4923-b3c1-03cd3afaacd0](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/6782858a-631e-4c09-a0f4-796f7de38cd9)

### Scene 4 - Enter the password to activate the power switch

The player was panicked by the sudden power outage and began to look for the power switch. After finding it, they discovered that a password was needed to turn it on, but the landlord didn't tell them what the password was. With a sense of guess and continuous trial and error, the player found that the password was his birthday. After turning on the power switch, the few light sources in the room disappeared instead. The player decided to obtain the light source by opening the curtains. But I found myself in a panoramic prison, being watched by the guards on the surveillance tower, and at the same time, my actions just now were also recorded in the archive

![7c49d4b1-06fd-42ce-aa8c-c22e217b3a9f](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/e7c69c34-462b-43e8-9043-3edf9b131ea3)
![3f7ac8b2-ac1e-493d-b8d5-d6596d6a34bf-1](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/e9e310e7-2bf9-403a-8986-69af1784b9f9)
![3f0f3e48-e954-4a7f-9de1-eec7f42e09ca](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/8b5633a5-bc00-4294-bed9-aa3215216c0d)
![ad326071-4a87-4248-91be-bbcf2ad77752](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/b7e25e5e-f103-4895-a66e-e35a65f1f05f)
![b20e7553-b7bb-4631-8efd-a5cf124e1af8](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/cc423996-021a-4287-b000-ffc88de04ec0)
![7b89fa71-c445-4f1f-848e-f302ae3750ca](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/f96c4d36-d561-4353-b648-9c3ce66c7161)


---
## Video Demonstration

https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/16795747-839e-4ae9-9ab7-c3b1cd732082


YouTube：https://youtu.be/AVxx0FGg2Yw

## Link to Unity Files

https://www.dropbox.com/scl/fi/mtbdxk71ua268p2s4fv5d/Project_SC.rar?rlkey=01oxavooekvkixklz4sfo3t3d&st=pzb4cgcx&dl=0

---
## User Testing Summary (5 Participants)

We invited 5 users to test the game and used the Think-Aloud Protocol to observe their reactions and thoughts:

1. Gameplay vs. Critical Thinking

Most users felt that the interactions (ordering food, liking videos, browsing the phone) were smooth, but the gameplay was too linear and predictable, lacking depth for further exploration.

2. Usability Issues

Some users accidentally walked the character out of the fixed camera view and couldn’t figure out how to return, which disrupted immersion.


3. Understanding the Metaphor

Most players understood the core idea: that actions like ordering and liking are being tracked and reflected in the environment.

However, 2 users misunderstood the game as a "futuristic smart home simulator", missing the intended critique of surveillance capitalism.

Revision Plan


Based on the testing, we propose the following revisions:

### Enhance Gameplay Depth & “False Freedom”

1.Add more fake choices where outcomes are the same, highlighting the illusion of freedom.

2.Allow players to repeat behaviors (e.g. liking similar videos) and simulate an algorithmic echo chamber.

### Improve Usability

1.Add visual borders or arrows to show the camera limits, and include a mini-map or direction indicator.

2.Strengthen UI feedback with clearer transitions and animations—for example, after payment, show a success cue and sound.

### Strengthen the Metaphor

1.Add inner monologue or small comments like: “Do I really like this? Or was I supposed to?”

3.Include ironic or satirical messages on TVs, fridges, or phones such as “Preference synced” or “Profile updated.”

![WechatIMG3067](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/ae2effca-26c7-4085-96f8-4f37f87b7939)

![WechatIMG3069](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/95482b47-c67f-4398-b388-acc6d7c7964d)

![WechatIMG3070](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/b823f790-4238-4e4c-a438-7ad778f6621b)

![WechatIMG3068](https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/assets/1360/2a47939c-1d46-486b-9391-5de002d2feea)

---

## ChatGPT 

I use chatgpt when writing some scripts and fixing some unity bugs.

https://chatgpt.com/c/683f3013-0a74-800c-90e6-557bdb965a68

---
## Sprint1 & Sprint2

https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/blob/main/week5-Sprint1.md
https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/blob/main/week10-Sprint2.md

---
## lab 3

1.
https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/blob/main/week1.md

Although the game in the first week was just a simple tabletop game, our team at that time had a very comprehensive idea from the game story to the concept discussion, the determination of the game mechanism, the testing method, etc. I think this helped me to design the game of the final project.

2.
https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/blob/main/week3.md

This is an interactive process in my sprint1. This interactive attempt allowed me to learn the basic logic and methods of interaction in uniy.

3.
https://git.arts.ac.uk/24012412/Mingjie-Li-Environments-Blog-2024/blob/main/week8.md

This is my attempt at the visual part of touch designer when I was doing sprint 2. I divided the directions I was considering into modules according to their functions, and roughly mentioned the problems I encountered and the thoughts on the settings of each node.
