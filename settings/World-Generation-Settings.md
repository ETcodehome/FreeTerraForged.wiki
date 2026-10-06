# World Generation Settings

Return to the [World Settings guide](World-Settings) to browse all nine settings screens.

This page controls the world map, coastlines, spawn location, and vertical limits.

## Continents

### Continent Type

Chooses the broad continent layout. MULTI_IMPROVED and UPLIFT share the newer continent controls.
UPLIFT also creates raised continents and supports 3D rivers.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="UPLIFT continent example" src="https://github.com/user-attachments/assets/53bc5d64-d44e-4361-8a4d-e7f0fd8d1b88" /></td>
      <td><strong>UPLIFT</strong></td>
      <td>Raises each continent toward its center. It shares the organic layout of MULTI_IMPROVED and supports 3D rivers.</td>
    </tr>
    <tr>
      <td width="380"><img alt="MULTI_IMPROVED continent example" src="https://github.com/user-attachments/assets/1004b432-f2e2-49df-aaa3-abe5ff3c9b97" /></td>
      <td><strong>MULTI_IMPROVED</strong></td>
      <td>Creates organically shaped continents with varied sizes and coastlines.</td>
    </tr>
    <tr>
      <td width="380"><img alt="SINGLE continent example" src="https://github.com/user-attachments/assets/194fb8c5-16ad-4312-8b75-fced8ce8c89d" /></td>
      <td><strong>SINGLE</strong></td>
      <td>Creates one continent surrounded by ocean. This older option supports existing presets, and Continent Shape has a strong effect on its outline.</td>
    </tr>
    <tr>
      <td width="380"><img alt="MULTI continent example" src="https://github.com/user-attachments/assets/41680c48-ddad-45ca-bf05-76fb67cf232b" /></td>
      <td><strong>MULTI</strong></td>
      <td>Shapes continents around the underlying cell grid. This older option supports existing presets, and Continent Shape has a strong effect on its outlines.</td>
    </tr>
  </tbody>
</table>

### Continent Shape

Controls continent edges for MULTI and SINGLE. The editor enables it for those types.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="MANHATTAN shape example" src="https://github.com/user-attachments/assets/e1de51e5-cf92-4b87-9e94-45f696020b00" /></td>
      <td><strong>MANHATTAN</strong></td>
      <td>Tends to create angular continent edges with wide stretches of ocean between them.</td>
    </tr>
    <tr>
      <td width="380"><img alt="NATURAL shape example" src="https://github.com/user-attachments/assets/54bdc2cb-3f7a-4269-bb0a-eddfe6e346cc" /></td>
      <td><strong>NATURAL</strong></td>
      <td>Mixes the available distance patterns for organic outlines and moderate ocean gaps.</td>
    </tr>
    <tr>
      <td width="380"><img alt="EUCLIDEAN shape example" src="https://github.com/user-attachments/assets/955271a9-3b7a-44a2-8c1e-23284cba8517" /></td>
      <td><strong>EUCLIDEAN</strong></td>
      <td>Tends to create rounded continents close to their neighbors, with narrower oceans.</td>
    </tr>
  </tbody>
</table>

### Continent Scale

Sets the typical size of continents. Larger values create broader continents and longer travel
distances.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="Continent Scale 10000 example" src="https://github.com/user-attachments/assets/7e302179-6ebb-41f6-af8b-424ca281921d" /></td>
      <td><strong>10000</strong></td>
      <td>Creates continents about 40,000 blocks wide. This scale suits large exploration worlds and screenshots. UPLIFT can raise the centers about 400 blocks, so allow extra World Height.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Scale 4000 example" src="https://github.com/user-attachments/assets/0291ba25-8bf7-4946-b419-90da43617f4e" /></td>
      <td><strong>4000</strong></td>
      <td>Creates continents about 20,000 blocks wide. This scale suits general play and survival. UPLIFT can raise the centers about 200 blocks.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Scale 2000 example" src="https://github.com/user-attachments/assets/c06a2804-ac78-4e57-8a87-4f795169fb88" /></td>
      <td><strong>2000</strong></td>
      <td>Creates continents about 10,000 blocks wide. The cell pattern may become visible in the coastlines. UPLIFT can raise the centers about 100 blocks.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Scale 500 example" src="https://github.com/user-attachments/assets/2415ccf7-d02a-47e6-9384-15932b009752" /></td>
      <td><strong>500</strong></td>
      <td>Creates continents about 2,000 blocks wide. Very small scales can distort terrain and make continents run together.</td>
    </tr>
  </tbody>
</table>

### Continent Jitter

Moves continent centers away from a regular grid. Higher values make placement less regular.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="Continent Jitter 0.50 example" src="https://github.com/user-attachments/assets/53465b6a-4043-423d-9225-8ecff9f60ece" /></td>
      <td><strong>0.50</strong></td>
      <td>Some of the regular grid pattern remains visible.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Jitter 0.65 example" src="https://github.com/user-attachments/assets/e2c4287f-2df1-4085-aba7-50875af2a902" /></td>
      <td><strong>0.65</strong></td>
      <td>Adds practical offsets that help disguise the regular pattern.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Jitter 0.80 example" src="https://github.com/user-attachments/assets/fb94b298-532f-47ac-bbdb-27c10457d05f" /></td>
      <td><strong>0.80</strong></td>
      <td>Creates strong variation in continent placement.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Jitter 1.00 example" src="https://github.com/user-attachments/assets/b3a184ed-1720-42d9-b61d-21529960cd19" /></td>
      <td><strong>1.00</strong></td>
      <td>Continents can bridge together and change where rivers reach the coast.</td>
    </tr>
  </tbody>
</table>

### Continent Skipping

Sets the share of continent positions left as ocean. Higher values create wider open-water areas.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="Continent Skipping 0.00 example" src="https://github.com/user-attachments/assets/1bd5c85f-34b0-4081-bcbc-2dab89a55fea" /></td>
      <td><strong>0.00</strong></td>
      <td>Generates a continent at every position.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Skipping 0.25 example" src="https://github.com/user-attachments/assets/0368253c-39e8-4539-b193-ad34cd9309fc" /></td>
      <td><strong>0.25</strong></td>
      <td>Skips about one quarter of the continent positions.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Skipping 0.50 example" src="https://github.com/user-attachments/assets/ae784837-0aa8-421d-8c91-76421af83476" /></td>
      <td><strong>0.50</strong></td>
      <td>Skips about half of the continent positions.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Skipping 0.75 example" src="https://github.com/user-attachments/assets/30f7576d-e87d-43d2-be96-81c9a652a4c0" /></td>
      <td><strong>0.75</strong></td>
      <td>Skips about three quarters of the continent positions.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Skipping 1.00 example" src="https://github.com/user-attachments/assets/f39f6124-129a-45b8-9461-2af621ce9c61" /></td>
      <td><strong>1.00</strong></td>
      <td>Leaves only the continent closest to the world center. This creates a large central landmass surrounded by ocean.</td>
    </tr>
  </tbody>
</table>

### Continent Size Variance

Sets how much continent sizes can vary. Higher values allow more positions to produce smaller
continents.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="Continent Size Variance 0.00 example" src="https://github.com/user-attachments/assets/1cb78985-58cd-4b28-8ab5-7e7f4a4c98c1" /></td>
      <td><strong>0.00</strong></td>
      <td>Continents use the full size available at each position.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Size Variance 0.25 example" src="https://github.com/user-attachments/assets/ead4fd42-dbcd-46ad-8a79-1ade8975514a" /></td>
      <td><strong>0.25</strong></td>
      <td>About a quarter of continents can be up to a quarter smaller.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Size Variance 0.50 example" src="https://github.com/user-attachments/assets/31f1a8a6-e843-4acb-abf3-6fd89aa7e00d" /></td>
      <td><strong>0.50</strong></td>
      <td>About half of continents can be up to half their full size.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Size Variance 0.75 example" src="https://github.com/user-attachments/assets/a26266cb-8126-4c6f-a201-278517abdc97" /></td>
      <td><strong>0.75</strong></td>
      <td>About three quarters of continents can be up to three quarters smaller.</td>
    </tr>
  </tbody>
</table>

### Continent Noise Octaves

Sets how many layers of coastline detail are combined. More layers add finer detail.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="Continent Noise Octaves 1 example" src="https://github.com/user-attachments/assets/278ac2e4-9313-42c4-a55f-be08dbc669a8" /></td>
      <td><strong>1</strong></td>
      <td>Creates smoother coastlines with broad shapes. Similar details can appear on neighboring continents.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Noise Octaves 3 example" src="https://github.com/user-attachments/assets/fef9d2fd-573a-4237-9819-8f5de0126b76" /></td>
      <td><strong>3</strong></td>
      <td>Adds more detail to coastal regions. Noise Gain and Noise Lacunarity also affect the result.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Noise Octaves 5 example" src="https://github.com/user-attachments/assets/dea1786b-b587-4034-b10f-e247f4dbebd2" /></td>
      <td><strong>5</strong></td>
      <td>Creates fine variation along the coastline.</td>
    </tr>
  </tbody>
</table>

### Continent Noise Gain

Sets how strongly each detail layer changes the coastline. Higher values create more irregular
coastal shapes.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="Continent Noise Gain 0.00 example" src="https://github.com/user-attachments/assets/a07cf322-11f0-4696-b835-a61b4270d534" /></td>
      <td><strong>0.00</strong></td>
      <td>Leaves continent edges close to the regular cell pattern.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Noise Gain 0.125 example" src="https://github.com/user-attachments/assets/18a80461-716a-4fde-9291-00d0222e5606" /></td>
      <td><strong>0.125</strong></td>
      <td>Creates strongly organic continent shapes.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Noise Gain 0.25 example" src="https://github.com/user-attachments/assets/4dd94005-b795-4390-b60f-0877bf60bd18" /></td>
      <td><strong>0.25</strong></td>
      <td>Keeps organic outlines and adds more detail.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Noise Gain 0.375 example" src="https://github.com/user-attachments/assets/fefe63a9-d4c1-4749-b8ad-7403b956fdbd" /></td>
      <td><strong>0.375</strong></td>
      <td>Adds strong coastal detail. Similar coast shapes can begin to appear.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Noise Gain 0.50 example" src="https://github.com/user-attachments/assets/72225109-cd52-41b8-bf73-a9b7745529fc" /></td>
      <td><strong>0.50</strong></td>
      <td>Creates rounded outlines with many irregular edge details.</td>
    </tr>
  </tbody>
</table>

### Continent Noise Lacunarity

Sets how much smaller each added detail layer becomes. Higher values add finer details over shorter
distances.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="Continent Noise Lacunarity 1.00 example" src="https://github.com/user-attachments/assets/f415ba5b-993d-4fa3-8050-9a2f9bcd7d54" /></td>
      <td><strong>1.00</strong></td>
      <td>Creates very little coastline variation.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Noise Lacunarity 2.50 example" src="https://github.com/user-attachments/assets/c407633c-c22a-4541-b54e-28d32a1a3d81" /></td>
      <td><strong>2.50</strong></td>
      <td>Adds a small amount of coastline variation.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Noise Lacunarity 5.00 example" src="https://github.com/user-attachments/assets/1c6bb3bd-d55e-49d2-8f66-c2b97c0d7137" /></td>
      <td><strong>5.00</strong></td>
      <td>Adds a moderate amount of coastline variation.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Noise Lacunarity 7.50 example" src="https://github.com/user-attachments/assets/4c7412f4-46af-43cf-b0a9-17b0f4d44c44" /></td>
      <td><strong>7.50</strong></td>
      <td>Adds heavy coastline variation.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Continent Noise Lacunarity 10.00 example" src="https://github.com/user-attachments/assets/7433d5ee-aaba-4870-9dcc-3bda086b03c5" /></td>
      <td><strong>10.00</strong></td>
      <td>Creates very fine, erratic terrain detail.</td>
    </tr>
  </tbody>
</table>

## Ocean, coast, and inland boundaries

These sliders mark positions along the map from ocean to inland. The editor keeps them in order. The
gaps between values set transition widths. Wider gaps create gradual transitions.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"></td>
      <td><strong>Island Inland</strong></td>
      <td>Sets where the raised island interior begins. Raising it shrinks the interior and widens the shore.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Island Coast</strong></td>
      <td>Sets where the island coast ends. The gap from Island Inland controls island beach width.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Deep Ocean</strong></td>
      <td>Sets where deep ocean ends and shallow ocean begins. Raising it extends deep ocean toward land.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Shallow Ocean</strong></td>
      <td>Sets where shallow ocean ends and the coastal zone begins. Its gap from Deep Ocean controls underwater slope.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Beach</strong></td>
      <td>Sets where the beach strip ends. Its gap from Shallow Ocean controls beach width.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Coast</strong></td>
      <td>Sets the transition from coastal land to interior land. It also shifts where coastal biomes give way to inland biomes.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Inland</strong></td>
      <td>Sets where the full interior begins. Wider spacing from Coast stretches the coastal transition.</td>
    </tr>
  </tbody>
</table>

## Spawn and vertical world shape

### Spawn Type

Chooses where the world places you. Safe spawn checks can move the final position to a nearby
suitable location.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"></td>
      <td><strong>CONTINENT_CENTER</strong></td>
      <td>Searches near the nearest continent&#x27;s center for a suitable point.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>ISLANDS</strong></td>
      <td>Starts its search at the origin. The selected point may fall outside an island.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>WORLD_ORIGIN</strong></td>
      <td>Places you at coordinates 0, 0.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>USER_SELECTED</strong></td>
      <td>Uses the location you most recently clicked in a world preview.</td>
    </tr>
  </tbody>
</table>

### World Height

Sets the highest Y level in the world. Taller worlds leave more room for mountains and raised
continents.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"></td>
      <td><strong>320</strong></td>
      <td>Matches vanilla Minecraft&#x27;s world height.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>640</strong></td>
      <td>Leaves more room for tall terrain.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>1024</strong></td>
      <td>The top of the current slider range. Very tall worlds can take more processing and storage.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Preview highlighting terrain above the world height" src="https://github.com/user-attachments/assets/9a49deca-8770-42aa-9650-a2108b278d89" /></td>
      <td><strong>TOO LOW</strong></td>
      <td>Pink areas in the preview show terrain above the selected height. Raise World Height or lower terrain scales to bring it inside the limit.</td>
    </tr>
  </tbody>
</table>

### World Depth

Sets how far the world extends below Y=0. Greater depth leaves more room for deep caves and
underground terrain.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"></td>
      <td><strong>64</strong></td>
      <td>Matches vanilla Minecraft&#x27;s world depth.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>128</strong></td>
      <td>A deeper setting that leaves more room underground.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>1024</strong></td>
      <td>An extremely deep setting that can require more processing and save storage.</td>
    </tr>
  </tbody>
</table>

### Ocean Depth

Sets how far the ocean floor can extend below the waterline. The range adjusts with Sea Level and
World Depth. Ocean Depth can be set as shallow as 10 blocks below Sea Level or as deep as 10 blocks above World Depth.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="Ocean Depth 10 example" src="https://github.com/user-attachments/assets/bfce0a6a-bb17-4b99-a7a2-c1e8c08d6360" /></td>
      <td><strong>63</strong></td>
      <td>The most shallow ocean possible, 10 blocks below whatever Sea Level is set to. At this depth, ocean structures will protrude out of the ocean.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Ocean Depth 63 example" src="https://github.com/user-attachments/assets/7cd45f5b-4bd4-4fae-a08e-8785dcaf5f03" /></td>
      <td><strong>63</strong></td>
      <td>If Sea Level is set to 63, then an Ocean Depth of 63 matches vanilla Minecraft&#x27;s depth. With these settings, the lowest possible value for the ocean floor is `y = 0`</td>
    </tr>
    <tr>
      <td width="380"><img alt="Ocean Depth 1077 example" src="https://github.com/user-attachments/assets/b371141f-7917-4e0f-9664-e879557d8420" /></td>
      <td><strong>63</strong></td>
      <td>If Sea Level is set to 63 and World Depth is set to 1024 then this is the deepest the ocean can get. With these settings, the lowest possible value for the ocean floor is `y = 1014`, 10 blocks above the World Depth. At this depth the ocean floor becomes more itneresting, with underwater mountains, valleys, and deep trenches possible.</td>
    </tr>
  </tbody>
</table>

### Sea Level

Sets the Y level of the main waterline. This also affects how the coastline transitions into the
ocean.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="Sea Level 0 example" src="https://github.com/user-attachments/assets/859164b7-50cf-4f41-9b18-674f040de66b" /></td>
      <td><strong>0</strong></td>
      <td>Creates an ocean-free world. River ends can look unusual at this level.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>63</strong></td>
      <td>Matches vanilla Minecraft&#x27;s water level.</td>
    </tr>
  </tbody>
</table>

### Lava Level

Sets the general height below which underground spaces can fill with lava. Sea Level also limits the
result.

<table width="100%">
  <thead>
    <tr>
      <th width="380">Screenshot</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="380"><img alt="Lava Level above sea level example" src="https://github.com/user-attachments/assets/4d21d24d-2b54-42f8-a7a2-7ae89002f074" /></td>
      <td><strong>Above sea level</strong></td>
      <td>Can create heavily distorted terrain.</td>
    </tr>
    <tr>
      <td width="380"><img alt="Lava Level below zero example" src="https://github.com/user-attachments/assets/52d059c6-b052-4675-a2f3-b8fd4ee47a0c" /></td>
      <td><strong>Below 0</strong></td>
      <td>Places lava deeper underground and can create deep lava lakes.</td>
    </tr>
  </tbody>
</table>

These settings affect newly generated chunks.
