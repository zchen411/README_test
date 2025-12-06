# CS 1230 Project 6: Realistic Water Rendering

## Design Choices

### 1. Post-Processing Pipeline / FBOs (40 pts)

#### Frame Buffer Object (FBO) Architecture
To achieve realistic water effects, I moved beyond standard rendering by utilizing **Frame Buffer Objects (FBOs)**.
- **Concept:** Instead of rendering the scene directly to the default frame buffer (the screen), I bind an FBO to redirect the rendering output into a storage object.
- **Structure:** FBOs consist of a **Color Buffer** (storing RGB data) and a **Depth Buffer** (storing depth information).
- **Utility:** This allows it to save the rendered scene as a **2D Texture**, which can then be passed into shaders for further sampling and manipulation.

#### Water Implementation
I constructed two distinct FBOs to capture the environment from different perspectives required for the water shader:
1.  **Reflection FBO:** Captures the scene above the water surface (rendering to a texture).
2.  **Refraction FBO:** Captures the scene below the water surface (rendering to a texture).

#### Water Geometry (`WaterQuad`)
Unlike complex terrain meshes, the water surface is represented by a specialized geometry class, `WaterQuad`, which acts similarly to a Cube primitive but is optimized for texture mapping.
- **Mesh Generation:** I implemented `buildWaterQuad()` (a modification based on the standard `buildShape()` logic).
- **VAO Configuration:** This function configures the Vertex Array Object (VAO) specifically to handle position and **UV coordinate data**, ensuring the reflection and refraction textures map correctly onto the water surface.

---

### 2. Normal Mapping (40 pts)


#### Wave Simulation
Instead of modifying the actual geometry of the water plane (which is a simple quad), I rely on **Normal Mapping** to simulate the complex lighting interactions of waves.

#### Implementation Logic
- I sample a Normal Map texture in the fragment shader.
- **Distortion:** To prevent the water from looking like flat plastic, I use the values from a **DuDv Map** (derivative map) to distort the UV coordinates used to sample the Normal Map.

---

### 3. Scrolling Textures (20 pts)

#### Time-Based Animation
Static textures look frozen. To create the illusion of flowing water, I implemented texture scrolling.

#### Implementation
- I maintain a `moveFactor` variable in the C++ application that increments based on `deltaTime` (elapsed time).
- This factor is passed as a uniform to the water shader.
- The UV coordinates for both the DuDv Map and the Normal Map are offset by this factor.
- **Visual Trick:** By scrolling the distortion map (DuDv) and the Normal map at slightly different speeds or directions, we avoid a repetitive "conveyor belt" look and achieve a more chaotic, organic fluid motion.

---

### 4. Depth Buffers (20 pts)

**Files:** `shaders/water.frag`, `src/water/water_framebuffers.cpp`

#### Soft Edges & Depth Color
Without depth blending, the water plane intersects with the terrain creating harsh, ugly lines. I utilized the Depth Buffer to solve this.

#### Implementation
1.  **Depth Capture:** During the Refraction pass, we capture the scene's depth into a depth texture attached to the FBO.
2.  **Linearization:** In the shader, we sample this depth texture and linearize the non-linear depth values to get the actual distance in world units.
3.  **Water Depth Calculation:**
    `waterDepth = floorDistance - waterSurfaceDistance`
4.  **Effects:**
    - **Soft Edges:** I calculate an alpha value based on `waterDepth`. If the depth is close to 0 (shoreline), the water becomes transparent, blending smoothly with the terrain.

---

## Collaboration / References

### Learning Resources
This project refer to the techniques demonstrated by **ThinMatrix** in his OpenGL Water Tutorial series:
- **FBOs & Reflection/Refraction:** [OpenGL Water Tutorial 5: FBOs](https://www.youtube.com/watch?v=GqsJxqbfzPo)
- **Normal Mapping & Lighting:** [OpenGL Water Tutorial 7: Normal Maps](https://www.youtube.com/watch?v=6v2XqVhl6W4)
- **Depth Effects:** [OpenGL Water Tutorial 8: Soft Edges](https://www.youtube.com/watch?v=f4705XFz748)

### Textures
- **DuDv Map & Normal Map:** Sourced from the ThinMatrix tutorial assets (https://www.dropbox.com/scl/fo/iy0s5tg582vgh7ecbgzlk/AAczwDzvdAohU6gvYHHfv_Y?rlkey=438uay5aim0ffwv0f0lzlw2n8&e=1&dl=0)

---

## File Structure
├── resources/
│   ├── shaders/
│   │   ├── water.vert             # Water vertex shader 
│   │   ├── water.frag             # Main water logic (Normal, Depth, Fresnel)
│   │   └── default.vert/frag      # Standard terrain/object rendering
│   │   
│   └── water_images/                  # Water DuDv and Normal maps
│
└── src/
    ├── shapes/ Primitive tessellation (from Project 5)
    │   ├── WaterQuad.h   
    │   └── WaterQuad.cpp          # Water quad
    │   
    ├── utils/
    │   └── ...                    # Existing utility files
    ├── mainwindow.cpp             # UI connections
    └── realtime.cpp               # Main process