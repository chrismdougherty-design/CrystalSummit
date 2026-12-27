
# CrystalSummit

*A fantasy environment and shader development project built in Unreal Engine 5.*

---

## Project Information

| | |
|---|---|
| **Developer** | Chris Dougherty |
| **Course** | GDT-225 |
| **Engine** | Unreal Engine 5.8.2 |
| **Platform** | PC |
| **Project Type** | Fantasy Environment Showcase |

## Overview

Crystal Summit is a fantasy environment centered around ascending a small mountain by following a river upstream toward a giant crystal at the summit.

The environment combines natural scenery with magical crystal formations that have spread throughout the landscape. Crystals grow from trees, plants, cliffs, bridges, torii gates, and other structures, while others float freely in the air.

The overall goal was to create a peaceful but mysterious environment through shader development, lighting, and environmental design.

Throughout the project, I worked on improving the terrain, adding procedural generation, creating materials, and using post-processing effects to give the environment a more stylized appearance.

## Visual Direction

My main inspiration comes from the **Tree of Beginning** in *Pokémon: Lucario and the Mystery of Mew*, particularly its crystal formations and the idea of a living ecosystem.

Additional inspirations include:

- **Avatar:** glowing natural environment.
- **Pokémon: Lucario and the mystery of Mew:** Environmental scale and Crystals.

The color palette focuses on teal, cyan, blue, and purple, with nighttime lighting to emphasize the glowing elements.

I also decided to give the environment more of a stylized anime-inspired game appearance instead of focusing on realism.

## Shader and Material Development

Throughout the course, I worked on different materials and shaders to improve the overall appearance of the scene.

| Feature | Implementation |
|---|---|
| Crystal Materials | Glowing materials that help the crystals stand out |
| River Water | UV-mapped animated water texture |
| Procedural Forest | Trees generated throughout the surrounding environment |
| Nighttime Post Processing | Darker lighting and colors for a nighttime atmosphere |
| Pixelation Shader | Stylized post-processing effect for a more game-like appearance |
| Atmosphere | Lighting and environmental effects to help create depth |

### Water Material

I created a water material for the river using UV mapping.

The UV coordinates are animated to make the texture appear as if it is flowing without having to manually animate the water.

This helped add movement to the environment and made the river feel more natural.

### Glowing Crystals

I used glowing materials to make the crystals stand out against the surrounding environment.

The crystals are an important part of the scene's appearance, so I wanted them to be noticeable throughout the landscape.

They also work well with the darker nighttime lighting.

### Nighttime Post Processing

I added a nighttime post-processing effect to change the overall lighting and atmosphere.

This made the scene darker and helped emphasize the glowing crystals and other fantasy elements.

### Pixelation Shader

I also added a pixelation shader using Unreal Engine's post-processing system.

I wanted the environment to look more like a stylized fantasy game rather than something completely realistic.

The effect is applied to the scene through post processing instead of needing to change the individual materials on every object.

## Procedural Generation

I used Unreal Engine's **Procedural Content Generation (PCG)** tools to create a forest surrounding the main environment.

Instead of placing every tree individually, I used procedural generation to distribute trees throughout the surrounding landscape.

This helped fill in empty areas and made the environment feel larger.

One thing I had to consider was the placement of the trees so the forest wouldn't become too crowded or cover important parts of the scene.

## Shader Optimization

For the optimization milestone, I used Unreal Engine's profiling tools to check how the scene was performing.

The tools I used included:

- **Stat FPS:** To check the frame rate.
- **Stat GPU:** To identify expensive rendering operations.
- **Shader Complexity:** To see which materials were more expensive to render.

My initial testing showed that shadows, lighting, and postprocessing were some of the more expensive parts of the scene.

Since my materials were already fairly simple, I focused on adjusting Unreal Engine's rendering settings instead of removing shader nodes.

### Final Optimization Settings

After testing different commands, I decided to use the following settings:

```text
sg.ShadowQuality 2
sg.PostProcessQuality 2
sg.GlobalIlluminationQuality 2
sg.ReflectionQuality 2
sg.ViewDistanceQuality 2
```

These settings helped reduce rendering costs while keeping most of the visual appearance I wanted.

### Performance Results

| Measurement | Original | Optimized |
|---|---:|---:|
| FPS | 10.16 | 17.54 |
| GPU Time | 94.79 ms | 54.54 ms |
| Frame Time | 98.42 ms | 57.02 ms |
| Shadow Depths | 29.95 ms | 3.56 ms |

During testing, the scene showed an FPS increase of approximately **72.6%**, while GPU time decreased by approximately **42.5%**.

These results are based on separate profiling screenshots. Since the testing conditions weren't completely identical, the improvements are approximate.

### Changes I Didn't Keep

Not every optimization I tested improved performance.

I also experimented with foliage density, culling distances, screen percentage, grass shadows, and volumetric fog.

Some changes made very little difference, while others actually showed worse results.

For example, lowering the foliage culling distance resulted in the FPS dropping from around 16.74 to 14.77 during testing.

Because of this, I decided to leave out changes that weren't showing a clear improvement or weren't worth the possible loss in visual quality.

## Challenges

One of the bigger challenges was getting the different shaders and lighting effects to work well together.

I wanted the nighttime and pixelation effects to give the environment a unique appearance without making it too dark or difficult to see.

Another challenge was creating a larger environment using procedural generation while keeping performance reasonable.

The optimization milestone was also difficult because some changes I expected to help didn't make much of a difference.

I had to test different settings and compare the results instead of assuming every optimization would improve performance.

## What I Learned

Throughout this project, I got more experience working with materials, shaders, lighting, and procedural generation in Unreal Engine.

I learned how UV mapping can be used to create movement in materials and how post-processing effects can change the appearance of an entire scene.

I also learned more about procedural generation and how it can make building larger environments easier.

One of the biggest things I learned was the importance of performance testing.

Before this assignment, I mostly focused on getting the environment to look the way I wanted. Now I have a better understanding of how different rendering effects can affect performance.

## Future Improvements

If I continued developing Crystal Summit, I would like to improve a few things:

- Optimize the procedural forest further by reducing the detail of distant trees.
- Continue improving shader and lighting performance.
- Add more environmental effects without making the scene too expensive to render.
- Expand the environment with more areas to explore.
- Add environmental sounds and more interactions to make it feel like a complete game.

I would also like to expand the idea of exploring the mountain and discovering the different crystal formations throughout the environment.

## Project Setup and Version Control

The project was developed in Unreal Engine 5.8.2 for PC.

GitHub is used for version control to track changes to the environment, materials, shaders, and project files throughout development.

The repository includes an Unreal Engine `.gitignore` configuration to exclude unnecessary generated files such as `Intermediate`, `Saved`, and `DerivedDataCache`, while retaining the project configuration and content files.

### Running the Project

1. Download or clone the repository.
2. Open the Unreal Engine `.uproject` file.
3. Open the main level.
4. Press Play to explore the environment.

The shader materials and environmental effects are included in the project.

The final rendering quality settings are listed in the optimization section above.

## Final Project Presentation

**Video Presentation:** https://www.loom.com/share/e4b8f3c37d834486a284ac91952333fe - https://www.loom.com/share/c2f195475cc3453696e340771e777e10

**Development Report:** https://docs.google.com/document/d/1Of6i-ksEkE6_xkhbbYREo9dSRAPZa7xGQi5wENaVWFc/edit?usp=sharing

## Final Reflection

Overall, Crystal Summit helped me better understand several different parts of environment development in Unreal Engine.

I was able to combine terrain, materials, procedural generation, lighting, and post-processing effects into one fantasy environment.

Even though there are still things I could improve, I think the project has come a long way from the original environment.

I also learned that making a scene look good is only part of the process. It is just as important to make sure everything works together and performs as well as possible.

---

**Crystal Summit — Chris Dougherty | GDT-225**
