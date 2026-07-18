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

## Continent Scale

<table width="100%">
<thead>
    <tr>
      <td colspan="3" padding="10px">
        <strong>Modifying this changes the overall world scale of continents generated. Modifies the size of the Voronoi cells that underpin continent generation to achieve this. Very low values break stuff.</strong>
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