# Claude Fable 5: Sidi Bou Said 3D prompt

Write a complete, production-ready, single-file HTML/JavaScript application that renders a highly detailed, photo-realistic, navigable 3D scene of the iconic cliffside village of Sidi Bou Said, Tunisia using Three.js.

## CRITICAL INSTRUCTIONS - NO LAZY CODE

- **No external assets:** Do NOT use any external asset URLs (.gltf, .obj, .jpg, or .png files). All textures, heights, and models must be generated dynamically and procedurally within the script (e.g., using HTML Canvas for textures, procedural noise algorithms for plaster and stone, or mathematical structures for 3D meshes).
- **No placeholders:** Do NOT write placeholder comments, truncated code blocks, "// TODO" markers, or "left as an exercise" shorthand. Every single function, shader, loop, and variable must be written out in its entirety.
- **Single file:** The output must be a single, copy-pasteable HTML file that runs perfectly immediately when opened in a browser.

## TECHNICAL REQUIREMENTS & FEATURES

1. **Libraries:** Load Three.js and OrbitControls via a reliable CDN (cdnjs or unpkg).

2. **Iconic Architecture (Sidi Bou Said Style):**
   - **White-Washed Plaster Walls:** Buildings with flat roofs, rounded corners, and traditional domes (koubba). Implement a procedural stucco texture.
   - **Sidi Bou Said Blue Accents:** Distinctive vibrant blue doors, arched frames, and window grates.
   - **Ornamental Windows & Doors:** Procedurally generate arched wooden doors with black ornamental stud patterns and blue wooden window screens (mushrabiya).

3. **Cliffside Terrain & Cobblestone Alleyway:**
   - Establish a winding, sloped pedestrian alleyway representing the steep streets of the village, ending at a viewpoint overlook.
   - Use a procedural cobblestone texture for the street.
   - Add a rustic stone retaining wall/barrier at the edge of the cliff.

4. **The Mediterranean Overlook (Background Sea & Sky):**
   - Provide a dramatic view of the Gulf of Tunis below the cliff.
   - **Water:** Use a custom shader or a deep-blue MeshStandardMaterial with layered scrolling normal maps.
   - **Sky:** A warm, bright Mediterranean sky with atmospheric scattering and a powerful sun source.

5. **Procedural Flora (Vibrant Bougainvillea & Olive Trees):**
   - **Bougainvillea:** Create climbing vines with thousands of tiny, vibrant magenta/pink petals clustered together.
   - **Potted Plants:** Place terracotta pots along the alleyway with small green plants and flowers.

6. **Mediterranean Lighting & Shadows:**
   - Setup a high-intensity DirectionalLight for the intense Tunisian sun, casting sharp but soft-edged shadows.
   - Use a HemisphereLight with a sky-blue hemisphere color and a warm sandy ground color.
   - Configure ACESFilmicToneMapping to handle high contrast.

7. **Navigation & Exploration:** Implement OrbitControls or a first-person WASD/PointerLock setup. Restrict the camera height and boundary limits to keep the user at human scale.

8. **Optimization:** Maintain 60 FPS on standard desktop GPUs by employing instanced geometry for repeating elements.

Generate the full, un-truncated, single-file HTML code now.
