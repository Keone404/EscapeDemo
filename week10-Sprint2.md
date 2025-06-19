# Sprint 2 Documentation

**Project Title - Memory Circle** 

<img width="1000" alt="8ab9c61ab129f684ae92e0f1735900c" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/8a948990-426d-4fb2-8982-a14cb0620e4d">


## Overview & Project Description

Providing music interactive healing experience performances for Mongolian elderly people (especially those with Alzheimer's disease and cognitive impairment)

Combining Mongolian traditional gesture culture, Leap Motion gesture tracking technology and TouchDesigner's music generation capabilities to establish a gesture-based, multi-sensory music healing system. The system aims to evoke familiar Mongolian music pattern elements such as horse-head fiddle, Hoomii, Mongolian drums and natural soundscapes through specific gestures, thereby activating memories, regulating emotions and maintaining cultural belonging.

Activate memory: Through familiar melodies and timbres, the elderly can recall their grassland life and promote brain activity.

Emotional stability: The soothing effect of the unique low-frequency resonance in Mongolian music (such as Humming) can be used to reduce anxiety and stabilize emotions.

Enhance interactivity: Through simplified and intuitive gesture operations, patients are encouraged to actively participate, improve their attention and willingness to communicate.

Strengthen cultural connections: Help patients maintain cultural identity and sense of belonging in an environment of cognitive decline or far away from home.

### contribution to the project
I configured four distinct gesture recognition methods, linking Leap Motion input to scene transitions. I combined gestures, visual patterns, and audio into integrated interaction files.

---

## Supplies & Materials

### Components Used:  
- **Input Components**:  TouchDesigner
- **Output Components**: Leapmotion


### Technical Implementation Path
① Leap Motion gesture tracking module
Responsible for capturing the gestures of the elderly and mapping them into input signals that can be recognized by the system;

<img width="1000" alt="02b77dde5812647006d111ed6ed9091" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/83daa0d3-f01e-4310-b928-19334563f31c">


② TouchDesigner music generation module
Build a music generation system based on trigger events and call the Mongolian music database (including horse-head fiddle, huma, natural sound effects, etc.);

<img width="1000" alt="cea2df00d76954591241b61a364db5c" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/63f2d2fb-3f05-41ab-9355-404bbb4be47e">



## Process
### Design steps
1. Design pattern
2. Visualize pattern with Touchdesigner
3. Overlay effect
4. Design audio
5. Connect audio
6. Design gesture
7. Combine gesture, pattern and audio
   
### 1. Design pattern
Design pattern and color specifications based on Mongolian traditional patterns

#### Reference

>(https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/73f98e42-e9ea-4d29-9cce-03bffaadaccf)

#### Design Specifications
>(https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/c6691efd-ee2e-46ec-bab0-9b2b5b465d64)

### 2. Visualize pattern with Touchdesigner
<img width="1000" alt="fa6a52f797ca277ba4b5ead1effa171" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/ba8f11a2-b792-4f98-96d6-a16e4c6f4e6e">

### 3.Overlay effect
Design different effects corresponding to different audio and gesture switching
#### Original

<img width="1000" alt="6e6e46cd755a56047f10a51a3979cac" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/b176448d-77dc-474a-8ac3-d4b70411a59b">

#### Brighten
String sound ✕ color deepens (orange, green, red) Sound characteristics:

String sound is often glissando, continuous short sound, with penetration and direction, like a thread pulling emotions forward.

Visual feedback:Each time you make a gesture, the screen color gradually deepens, bringing a sense of spatial focus and introversion.
The deepening color symbolizes entering the inner world, such as meditation, memory, and spiritual depths.

Emotional effect:The gradually deepening color helps to create a quiet and contemplative atmosphere, allowing users to find their "sense of existence" in themselves;
Provide a path for emotional sinking and introspection, suitable for initial contact to stabilize the rhythm.

Technical implementation:
Use Ramp → Level in TouchDesigner to control the brightness/contrast of the screen;
Leap Motion recognizes the "whip" hand shape and binds the audio and color gradient sequence.

<img width="1000" alt="8981619dfebffd800b9dc8245cd2264" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/4cda816a-9734-4387-99f8-c85eda214360">

#### Color Transformation
Matouqin ✕ Element color change (hue change)

Sound characteristics:The Matouqin has a unique low-frequency long tone, a wide range, and is rich in emotion. It is often used to express nostalgia and family affection.

Visual feedback:A certain visual element in the scene (such as a circle, a totem, a figure outline) rotates in hue at each bow rhythm, such as from green → blue → orange → purple.

Color change is like the flow of mood, symbolizing the changes in life and the release of emotions.

Emotional effect:Color change is one of the most sensitive visual forms for the elderly;

Dynamic color activates the visual cortex, and with familiar melodies, it enhances brain excitement and strengthens the sense of participation in "I am creating".

Technical implementation: Use TouchDesigner's Ramp Adjust TOP to implement hue cycling;
Ensure that the bow rhythm and hue changes are in phase synchronization to enhance the sense of connection.

<img width="1000" alt="4b37ffbecbb7f74d7b85d81d8908b9f" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/99148137-24b3-4e93-a1e7-995673108215">

#### Rounded outline
Mongolian drum ✕ contour becomes round (shape becomes rounded)

Sound characteristics:Mongolian drum is a highly rhythmic percussion sound, used in celebrations, war dances and other situations.
Visual feedback:The outline of the characters or totems in the system changes from sharp to round under the rhythm of the drum beats;

Graphics such as petals, flames, badges, etc. are dynamically bent and rounded, symbolizing softening, acceptance, and belonging.

Emotional effect:The sharp angle becomes blunt and the contour becomes rounded, which can make the elderly feel "surrounded by security";
Especially suitable for users who are restless, anxious or lonely to adjust their psychology.

Technical implementation :Use Mirror changes to drive the edge line to bend;
The drum beats are gradually guided to become rounded through sound recognition or gesture triggers;
Spring CHOP can be added to create a sense of elastic visual delay.

<img width="1000" alt="e9a41c2b286456d6ccac4b9bc345695" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/3b67243a-f4b7-4f30-b499-4264318b093b">

#### Add glow and smear
Humming ✕ Glow + Motion Trail

Sound characteristics:Humai is a low-frequency sound with strong resonance, usually with multiple tones, and the sound is like a surge from the depths.

Visual feedback:When Humming is triggered, a glowing effect appears on the screen/object surface, and the character's movements are accompanied by a glow trail (Glow Trail), like a trace of the soul in the air.

Emotional effect:The glow + motion trail effect creates a sacred and solemn atmosphere, which induces inner peace in the viewer;
The motion trail strengthens the sense of time extension, helping people with cognitive impairment perceive "continuous" rather than "instantaneous" events.

Technical implementation : Use Feedback TOP in TouchDesigner to generate motion trails;
Glow TOP increases the sense of luminescence;
Bind with the "hollow fist" gesture to trigger a long tail, so that the visual delay and sound resonance unfold synchronously.

<img width="1000" alt="e43a94fd0a6d126ded369e02e08a410" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/ed969f9c-41da-4440-9c5d-9d0f8a4bfa5c">

### 4. Design audio

Combining string music, horse-head fiddle, huma, and Mongolian drums to create healing music
<img width="1000" alt="9041aed0692440c5b25318a85914b2d" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/2a7fc74a-fe02-48be-a971-638fd0a0facf">
<img width="1000" alt="fbf48767583684f425af731173613cc" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/9a492b2e-7ff1-41fe-bb77-bbbc206ca004">

### 5. Connect audio

Use math functions to analyze music data and assign it to noise

<img width="1000" alt="42fe0bb0bb927fee23eeef451a76a3c" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/51eb387e-9815-4437-bac8-00fedd4d11d9">

### 6. Design gesture
#### * 1. Whip Hand ✕ Horsehair Strings
Cultural logic: 

>"Whip Hand" symbolizes the lifestyle of horse herding peoples, and is common in daily life such as riding, grazing, and going to war.

>The strings come from the horse-head fiddle made of horsetail, which is inseparable from the life of herders.

Body-sound connection:

>The hand shape holding the whip simulates the preparation action of playing the strings, creating a visual and intuitive association.

>This gesture triggers the sound of the strings sliding, enhancing the perception of "I am controlling the music".

Cognitive activation: 

>The elderly associate the familiar action of "holding the whip" with nomadic life and youth.

>The sound of the piano stimulates their memory nodes of rituals, weddings, riding and other situations.

Emotional healing:

>The high frequency and glissando of the strings have a sense of lightness and fluidity, which helps to relieve heavy emotions and evoke a sense of freedom and galloping.

---

#### * 2. Hollow Fist ✕ Khoomei Throat Singing
Cultural Logic:
>Hollow fist is a restrained and deep posture in Mongolian dance and etiquette, symbolizing restraint and awe.

>Khoomei is a highly resonant throat art, derived from the connection between man, nature and heaven and earth.

Body-sound connection:
>The fist is empty, symbolizing **"storing energy and reverberation"**, which corresponds to the structure of throat resonance.

>The triggering method is also suitable for low-frequency vibration feedback, emphasizing the synchronization of body and sound waves.

Cognitive Activation:
>Khoomei is often used in rituals or ancestor worship, and the elderly have deep cultural memories of this timbre.

>It can stimulate the emotional memory area and inspire respect, solemnity, and a sense of belonging.

Emotional Healing:
>The low-frequency resonance of Khoomei can produce a sense of vibration inside the body, which helps to stabilize the heart rate and reduce anxiety.

>Hollow fist also avoids excessive gestures, which is suitable for users with cognitive impairment to perform naturally.

---

#### * 3. Hands on hips ✕ Long-tune melody of horse-head fiddle
Cultural logic:
>Hands on hips is a typical posture of Mongolian women, often seen in solemnities, celebrations, and song and dance performances.

>The horse-head fiddle is the symbol of the strongest national emotions, closely related to motherhood, grasslands, and emotional memories.

Body-sound connection:
>The outstretched arms are stable and open, suitable for triggering continuous long notes and slow melodies.

>Paired with long-tune fragments of horse-head fiddle, such as "Distant Mother", it is gentle and powerful.

Cognitive activation:
>Female users may recall weddings, festivals, and performance memories of girlhood through this posture.

>The corresponding timbre helps to strengthen gender identity and self-worth.

Emotional healing:
>Long-tune slow rhythm, wide range, and free melody help to soothe emotions and awaken memories.

>Putting your hands on your hips is also a stable standing action, which strengthens the sense of self-control.

---

#### * 4. Natural Palm ✕ Mongolian Drum (Rhythm + Natural Environment Sound)
Cultural Logic:
>"Natural Palm" is a gesture of welcoming guests, praying, and touching nature, emphasizing openness and tolerance.

>Mongolian drums are used for war dances and sacrifices, with a strong sense of rhythm, and are often combined with natural sound effects (wind, horse hooves, flowing water).

Body-sound connection:
>Opening the palm is a gesture of accepting and touching the earth, symbolizing the connection with heaven and earth.

>When the Mongolian drum is triggered, the sound of wind, birdsong, and grassland echoes can be generated synchronously to create an immersive feeling.

Cognitive Activation:
>The rhythm of the drum can help patients locate their physical presence and promote the synchronization of body rhythm and nerves.

>Natural sounds mobilize sensory associations, allowing them to recall the environment they have lived in and feel safe.

Emotional Healing:
>Rhythmic sounds combined with natural environment can relieve anxiety and rebuild a sense of direction and presence.

>It has a potential intervention effect on loneliness symptoms and agitated behavior.

![hand](https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/dd8e2083-190b-4a30-967f-8f415381c81b)


### 7. Combine gesture, pattern and audio
<img width="1000" alt="015b7fd84c7a25e1d8faf165b945b12" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/818f7c9d-6ddf-4470-b0f4-467b652328c4">
<img width="1000" alt="4704a3ec55b18a3b71123d0423b3aab" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/6fb1a424-1ef5-4e6f-b1ee-e34ed91ebb8b">
<img width="1000" alt="60ca9a4883011bf7c32d1254f89805d" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/9efe5be0-a8bb-4d04-b35d-cd77b16c3f93">
<img width="1000" alt="7e92dd73d9c5d85a34b508a34ac09bd" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/d9bb7307-af54-4e59-ae5e-718204a7b874">

---

## Video Demonstration




https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/3f2e5b06-8ac5-4576-8179-81b70dcd38fc




---

## Final Images
<img width="1000" alt="4e9a8d83cddf7a2b94f9fc05875c791" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/402cb52c-6fd3-41cc-9d46-2f2832ca8142">
<img width="1000" alt="1e082bb78d70d480fd284905a2f4840" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/69439303-92ad-4d2f-87d8-595223bcf0d4">
<img width="1000" alt="fdf40f15ea7e5bbf697cc1b753f68be" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/d8ea1acb-1441-4f68-bdbd-4e203f0d13f7">
<img width="1000" alt="9656484e885ea16e381b3d317531f12" src="https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/assets/1260/2555ca7e-7b21-4d2b-b492-91ff3f75e5b5">

---

## Link to TouchDesigner Files
[Memory circle.zip](https://git.arts.ac.uk/24004769/Responsive-Environments-Blog-2024/files/250/Memory.circle.zip)

---

## Design Justification 
This project is aimed at elderly people with cognitive impairment of the Mongolian ethnic group. It aims to provide them with an interactive experience with cultural connection and emotional healing functions through the linkage of gesture recognition and music/visual feedback. Based on Leap Motion, we recognize traditional Mongolian gestures (such as holding a whip, akimbo, hollow fist, and natural palm), trigger the corresponding sound and visual feedback in TouchDesigner, and build a triple sensory pathway to activate memory, stabilize emotions, and enhance the willingness to interact.

Each interactive element has been considered from both cultural and neurobehavioral perspectives: for example, the "holding a whip" gesture triggers the sound of the strings and the deepening of the color of the picture, symbolizing the introversion and calmness of emotions; "akimbo" corresponds to the melody of the horse-head fiddle and the visual color change, guiding the flow of emotions and self-expression; "hollow fist" triggers the throat singing and luminous shadows, creating a sacred atmosphere and helping to concentrate; "natural palm" activates the Mongolian drum beats and the outline of the graphic becomes round, strengthening the body's sense of rhythm and psychological security.

These designs not only restore the cultural symbols in Mongolian music (such as huma, long tune, and horse-head fiddle), but also visualize abstract sounds through visual forms, so that patients with cognitive impairment can still perceive the meaning of interaction through intuitive feedback even if their language function declines, thereby improving their participation in treatment. We simplified the interactive operation to reduce the cognitive and operational burden and ensure that users can form a positive response to the system in a familiar and controllable environment.

The overall design emphasizes the principles of "cultural embedding, sensory synchronization, and emotional regulation" to build a digital healing experience suitable for the elderly.
