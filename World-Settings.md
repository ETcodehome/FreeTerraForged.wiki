# Continent

***

## Continent Type

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>Controls the continent generator variant in use when generating the overworld.</strong>
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/53bc5d64-d44e-4361-8a4d-e7f0fd8d1b88" /></td>
      <td align="center">UPLIFT</td>
      <td>
        Generates continents with deterministic gradient that increases towards the center of the continent.
        Otherwise identical to MULTI_IMPROVED.
        Wider continent scales will result in larger uplifts at their center. 
        Required for 3D rivers.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/1004b432-f2e2-49df-aaa3-abe5ff3c9b97" /></td>
      <td align="center">MULTI-IMPROVED</td>
      <td>
        Generates naturally shaped continents that gives a good mix of organic shapes and general land form distribution.
        Does not support 3D rivers.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/194fb8c5-16ad-4312-8b75-fced8ce8c89d" /></td>
      <td align="center">SINGLE</td>
      <td>
        Generates a single continent surrounded by endless ocean.
        Does not support 3D rivers, skipping, size variance, noise octaves, noise gain or lacunarity customization.
        If you want 3D rivers and a single continent set skipping to 1.0 while using an uplift continent.
        Retained primarily for historic preset loading compatibility.
        Continent Shape setting values have a high impact on continent generation shape.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/41680c48-ddad-45ca-bf05-76fb67cf232b" /></td>
      <td align="center">MULTI</td>
      <td>
        Generates continents closely mapped to the underlying voronoi cell grid.
        Does not support 3D rivers, skipping, size variance, noise octaves, noise gain or lacunarity customization.
        Retained primarily for historic preset loading compatibility.
        Continent Shape setting values have a high impact on continent generation shape.
      </td>
    </tr>
</tbody>
</table>

***

## Continent Shape

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>Strongly influences the generation shape of legacy continents. Not available for UPLIFT or MULTI-IMPROVED continent types.</strong>
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/e1de51e5-cf92-4b87-9e94-45f696020b00" /></td>
      <td align="center">MANHATTAN</td>
      <td>
        Generates organic shaped continents with large oceans separating continents.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/54bdc2cb-3f7a-4269-bb0a-eddfe6e346cc" /></td>
      <td align="center">NATURAL</td>
      <td>
        Generates organic shaped continents with moderate oceans separating continents.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/955271a9-3b7a-44a2-8c1e-23284cba8517" /></td>
      <td align="center">EUCLIDEAN</td>
      <td>
        Mostly fills the underlying voronoi cells. Tends to generate blob shaped continents close to their neighbours.
        Typically oceans are compressed and do not compose a great proportion of the world.
      </td>
    </tr>
</tbody>
</table>

***

## Continent Scale

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>Controls the overall world footprint size of continents generated.
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/7e302179-6ebb-41f6-af8b-424ca281921d" /></td>
      <td align="center">10000</td>
      <td>
        Generates continents approximately 40000 blocks wide. Best for screen archery and high end rigs. Less friendly for survival play due to the significant travel distances involved. When combined with UPLIFT continent type requires high world height values to ensure terrain features don't get cut off in the middle of the continent. UPLIFT continents at this scale generate centroids approximately 400 blocks high at the continent centers.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/0291ba25-8bf7-4946-b419-90da43617f4e" /></td>
      <td align="center">4000</td>
      <td>
        Generates continents approximately 20000 blocks wide. Great for all purpose and survival play. UPLIFT continents at this scale generate centroids approximately 200 blocks high at the continent centers.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/c06a2804-ac78-4e57-8a87-4f795169fb88" /></td>
      <td align="center">2000</td>
      <td>
        Generates continents approximately 10000 blocks wide. Well suited for all purpose survival play. UPLIFT continents at this scale generate centroids approximately 100 blocks high at the continent centers. Underlying Voronoi cell noise begins to become noticable.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/2415ccf7-d02a-47e6-9384-15932b009752" /></td>
      <td align="center">500</td>
      <td>
        Generates continents approximately 2000 blocks wide. This size or lower tends to generate very degenerate terrain. Not recommended for general purpose play. As scales shrink lots of fundamental assumptions in the terrain generation pipelines start breaking down. Continents will tend to bleed together and yield undesirable worldgen results. UPLIFT continents at this scale generate negligible uplift. Underlying Voronoi cell noise is obvious.
      </td>
    </tr>
</tbody>
</table>

***

## Continent Jitter

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>Applies a jitter to the continent centers generated. Higher values make continents less aligned to the underlying Voronoi cell grid.</strong>
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/53465b6a-4043-423d-9225-8ecff9f60ece" /></td>
      <td align="center">0.50</td>
      <td>
        Can see some of the underlying Voronoi cell grid lines.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/e2c4287f-2df1-4085-aba7-50875af2a902" /></td>
      <td align="center">0.65</td>
      <td>
        Distorts the grid generating reasonable and practical continent offsets to disguise grid noise.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/fb94b298-532f-47ac-bbdb-27c10457d05f" /></td>
      <td align="center">0.80</td>
      <td>
        Distorts the grid about as much as is safe to do so.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/b3a184ed-1720-42d9-b61d-21529960cd19" /></td>
      <td align="center">1.00</td>
      <td>
        Distorts the grid so far that occasionally continents will bridge across to each other. This is generally undesirable as it can result in bad results where rivers meet the ocean, only instead of ocean there's more continent there instead.
      </td>
    </tr>
</tbody>
</table>

***

## Continent Skipping

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>Controls the chance for each independent continent to be skipped instead of generating a landmass. Useful for introducing large open ocean areas between continents.</strong>
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/1bd5c85f-34b0-4081-bcbc-2dab89a55fea" /></td>
      <td align="center">0.00</td>
      <td>
        No continents are skipped.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/0368253c-39e8-4539-b193-ad34cd9309fc" /></td>
      <td align="center">0.25</td>
      <td>
        25% of continents are skipped.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/ae784837-0aa8-421d-8c91-76421af83476" /></td>
      <td align="center">0.50</td>
      <td>
        50% of continents are skipped.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/30f7576d-e87d-43d2-be96-81c9a652a4c0" /></td>
      <td align="center">0.75</td>
      <td>
        75% of continents are skipped.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/f39f6124-129a-45b8-9461-2af621ce9c61" /></td>
      <td align="center">1.00</td>
      <td>
        100% of continents are skipped, except for the continent closest to the world center. This is a great way of configuring a world for a single large continent surrounded by islands or open ocean for a seafaring / piracy style play through, especially when combined with islands.
      </td>
    </tr>
</tbody>
</table>

***

## Continent Size Variance

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>Controls the percentage smaller that continent scales can potentially be reduced to.</strong>
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/1cb78985-58cd-4b28-8ab5-7e7f4a4c98c1" /></td>
      <td align="center">0.00</td>
      <td>
        All continents generated use the full Voronoi cell dimensions (based on their control point values / continent shape))
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/ead4fd42-dbcd-46ad-8a79-1ade8975514a" /></td>
      <td align="center">0.25</td>
      <td>
        25% of continents generated can be up to 25% smaller.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/31f1a8a6-e843-4acb-abf3-6fd89aa7e00d" /></td>
      <td align="center">0.50</td>
      <td>
        50% of continents generated can be up to 50% smaller.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/a26266cb-8126-4c6f-a201-278517abdc97" /></td>
      <td align="center">0.75</td>
      <td>
         75% of continents generated can be up to 75% smaller.
      </td>
    </tr>
</tbody>
</table>

***

## Continent Noise Octaves

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>Controls the number of noise octaves applied distorting the continent base terrain height. Lower values generate smoother terrain transitions and more organic overall shapes. Higher values (when combined with Continent Noise Gain and Continent Noise Lacunarity) generate more detailed profiles with more rapid transitions over shorter distances. Each octave adds smaller details than the previous one, so as you step up octave counts you get finer details generating. Coastal regions can look better with fewer octaves due to the smoothing effect that water has in the real world, but there is significant visual interest added to terrain generation (continent wide) by including additional octaves.</strong>
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/278ac2e4-9313-42c4-a55f-be08dbc669a8" /></td>
      <td align="center">1</td>
      <td>
        Smooth organic continent shapes are generated in coastal regions. Because the noise is applied at a grid level some mirroring of features on adjacent continents can be visible.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/fef9d2fd-573a-4237-9819-8f5de0126b76" /></td>
      <td align="center">3</td>
      <td>
        Detailed coastal regions (when combined with noise gain, lacunarity)
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/dea1786b-b587-4034-b10f-e247f4dbebd2" /></td>
      <td align="center">5</td>
      <td>
         Highly detailed coastal region profiles with fine grained variation.
      </td>
    </tr>
</tbody>
</table>

***

## Continent Noise Gain

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>Modifies the distortion contribution strength of each octave impacting continent coastal profiles. Higher values tend to shift continents towards blobbier shapes with more erratic noise profiles around shorelines.</strong>
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/a07cf322-11f0-4696-b835-a61b4270d534" /></td>
      <td align="center">0.00</td>
      <td>
        Breaks distortion approach resulting in rigid Voronoi cell derived continent shapes.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/18a80461-716a-4fde-9291-00d0222e5606" /></td>
      <td align="center">0.125</td>
      <td>
        Leans towards heavily organic continent shapes.
      </td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/4dd94005-b795-4390-b60f-0877bf60bd18" /></td>
      <td align="center">0.25</td>
      <td>
         Good shape, keeps organic profile but gains interest.
      </td>
    </tr>
<tr>
      <td><img src="https://github.com/user-attachments/assets/fefe63a9-d4c1-4749-b8ad-7403b956fdbd" /></td>
      <td align="center">0.375</td>
      <td>
         Lots of visual interest, some homogenisation of coastal profiles beginning.
      </td>
    </tr>
<tr>
      <td><img src="https://github.com/user-attachments/assets/72225109-cd52-41b8-bf73-a9b7745529fc" /></td>
      <td align="center">0.50</td>
      <td>
         Continent shape starting to be more bloblike, but lots of erratic details in edges.
      </td>
    </tr>
</tbody>
</table>

***

## Continent Noise Lacunarity

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>Modifies the frequency of each noise octave.</strong>
<br>‣ Higher frequencies effectively reduce the scale of noise adding more variation over shorter distances.
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/f415ba5b-993d-4fa3-8050-9a2f9bcd7d54" /></td>
      <td align="center">1.00</td>
      <td>Very little evidence of noise variance.</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/c407633c-c22a-4541-b54e-28d32a1a3d81" /></td>
      <td align="center">2.50</td>
      <td>Small amounts of noise variance.</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/1c6bb3bd-d55e-49d2-8f66-c2b97c0d7137" /></td>
      <td align="center">5.00</td>
      <td>Moderate noise variance.</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/4c7412f4-46af-43cf-b0a9-17b0f4d44c44" /></td>
      <td align="center">7.50</td>
      <td>Heavy noise variance.</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/7433d5ee-aaba-4870-9dcc-3bda086b03c5" /></td>
      <td align="center">10.00</td>
      <td>Extreme noise evidence. Broken, erratic terrain is generated.</td>
    </tr>
</tbody>
</table>

***

# Control Points

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>These points control the layout composition of the world at the highest level.</strong>
<br>‣ They are basically relational sliders, with each step relating to the ones either side of it.
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td></td>
      <td align="center">Island Inland</td>
      <td>Where island interiors begin. Raising it shrinks island interiors and widens island shorelines.</td>
    </tr>
	<tr>
      <td></td>
      <td align="center">Island Coast</td>
      <td>Where island coast ends. The gap between <i>Island Inland</i> and <i>Island Coast</i> controls island beach width.</td>
    </tr>
	<tr>
      <td></td>
      <td align="center">Deep Ocean</td>
      <td>Where deep ocean ends and shallow ocean begins. Lowering it shrinks deep ocean. Raising it extends deep ocean further toward land.</td>
    </tr>
	<tr>
      <td></td>
      <td align="center">Shallow Ocean</td>
      <td>Where shallow ocean ends and the coastal zone begins. The gap between <i>Deep Ocean</i> and <i>Shallow Ocean</i> controls how steep underwater slopes are. A narrow gap makes a steep cliff while a wide gap makes a gradual continental shelf.</td>
    </tr>
	<tr>
      <td></td>
      <td align="center">Beach</td>
      <td>Where the beach/shore strip ends. The gap between <i>Shallow Ocean</i> and <i>Beach</i> controls beach width.</td>
    </tr>
	<tr>
      <td></td>
      <td align="center">Coast</td>
      <td>Transition from coastal land to interior land. Affects where coast-influenced biomes give way to fully inland biomes.</td>
    </tr>
	<tr>
      <td></td>
      <td align="center">Inland</td>
      <td>Where full interior begins. Lowering it compresses the coast-to-inland gradient, raising it stretches it out over a wider band.</td>
    </tr>
</tbody>
</table>

***

# Properties

***

## Spawn type

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>Controls where the player will spawn in the world.</strong>
<br>‣ Is not 100% reliable due to how Minecraft handles safe spawning behavior, but will make a best effort which is usually pretty good.
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td></td>
      <td align="center">CONTINENT_CENTER</td>
      <td>Spawns the player at the center of the nearest continent center to the currently set spawn coordinate.</td>
    </tr>
    <tr>
      <td></td>
      <td align="center">ISLANDS</td>
      <td>Deprecated? Broken? TBC. Currently just sets you at x0 z0.</td>
    </tr>
    <tr>
      <td></td>
      <td align="center">WORLD_ORIGIN</td>
      <td>Spawns the player at x0 z0</td>
    </tr>
    <tr>
      <td></td>
      <td align="center">USER_SELECTED</td>
      <td>Spawns the player at the most recent left clicked location in either of the preview panels.</td>
    </tr>
</tbody>
</table>

***

## World Height

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>This is the maximum build height of the world being generated above y0.</strong>
<br>‣ Has one of the largest performance impacts on a world of all settings. 
<br>‣ Excessive values may require additional mods to stabilize depending on your mod stack. 
<br>‣ Peset configurations that are configured to generate above this height will just result in vast, flat featureless surfaces. 
<br>‣ It's your responsibility as a user to ensure modified terrain scales at the most extreme locations are configured to never exceed this value. 
<br>‣ High values will significantly increase your world save sizes.
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td></td>
      <td align="center">320</td>
      <td>Vanilla Minecraft Height</td>
    </tr>
    <tr>
      <td></td>
      <td align="center">640</td>
      <td>Modern Default Preset Height</td>
    </tr>
    <tr>
      <td></td>
      <td align="center">1024</td>
      <td>Screenarchery style values, heavy performance impact</td>
    </tr>
    <tr>
      <td></td>
      <td align="center">2032</td>
      <td>Must be edited in preset file directly (not exposed by deliberate design choice). Here there be monsters, ye be warned.</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/9a49deca-8770-42aa-9650-a2108b278d89" /></td>
      <td align="center">TOO LOW</td>
      <td>v0.0.6006 onwards: If noise configurations for a preset result in terrain being generated taller than the world limits, the truncated terrain will be highlighted in bright pink to draw attention to this fact so that terrain scales or world heights can be suitably adjusted.</td>
    </tr>
</tbody>
</table>

***

## World Depth

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>This is the distance to the floor of the world below y0.</strong>
<br>‣ Has one of the largest performance impacts on a world of all settings. 
<br>‣ Excessive values may require additional mods to stabilize depending on your mod stack. 
<br>‣ Solid chunks such as underground layers are significantly computationally expensive relative to air filled chunks, both at generation time and ongoing. 
<br>‣ High depth values will significantly increase your world save sizes.
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td></td>
      <td align="center">64</td>
      <td>Vanilla Minecraft Depth</td>
    </tr>
    <tr>
      <td></td>
      <td align="center">128</td>
      <td>Modern Default Preset Depth</td>
    </tr>
    <tr>
      <td></td>
      <td align="center">1024</td>
      <td>Balrogs</td>
    </tr>
    <tr>
      <td></td>
      <td align="center">2032</td>
      <td>Must be edited in preset file directly (not exposed by deliberate design choice). Here there be monsters, ye be warned.</td>
    </tr>
</tbody>
</table>

***

## Sea level

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>This is the distance to the surface of the ocean relative to y0.</strong>
<br>‣ Air blocks below this y level will be water filled oceans unless they're a cave.
<br>‣ Increasing sea levels will not result in oceans overflowing onto generated continents (this is otherwise best managed via control points).
<br>‣ Increasing the sea level will increase the y height that continents transition from shallow ocean to continent shoreline.
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/859164b7-50cf-4f41-9b18-674f040de66b" /></td>
      <td align="center">0</td>
      <td>
Generates an ocean free world.
<br>River terminations will look weird (either disable rivers or live with it).</td>
    </tr>
    <tr>
      <td></td>
      <td align="center">63</td>
      <td>Vanilla Minecraft Water Level</td>
    </tr>
<tr>
      <td><img src="https://github.com/user-attachments/assets/94200011-d638-4f7e-a712-e80141c746e2" /></td>
      <td align="center">BELOW 63</td>
      <td>Values less than the minecraft default will regualrly expose vanilla generated structures in strange ways such as ocean monuments and trial chambers.</td>
    </tr>

</tbody>
</table>

***

## Lava level

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>This is the distance below y0 that air and water will be replaced with lava.</strong>
<br>‣ Generates lava lake like results.
<br>‣ Lava levels set below world depth have no impact.
      </td>
    </tr>
    <tr>
      <th width="30%">Screenshot</th>
      <th width="15%" align="center">Value</th>
      <th width="55%">Description</th>
    </tr>
</thead>
<tbody>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/4d21d24d-2b54-42f8-a7a2-7ae89002f074" /></td>
      <td align="center">Above sea level</td>
      <td>Breaks many underlying assumptions of the world generation.
<br>Generates a broken, degenerate world with a lava ocean repalcing oceans and many artifacts.
<br>Interesting but do not recommend for a real playthrough.
</td>
    </tr>
    <tr>
      <td><img src="https://github.com/user-attachments/assets/52d059c6-b052-4675-a2f3-b8fd4ee47a0c" />
</td>
      <td align="center">Below 0</td>
      <td>Tune to taste, some people like having lava lakes in the deeps (Handy for Create playthroughs)</td>
    </tr>
</tbody>
</table>

