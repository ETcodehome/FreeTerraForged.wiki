## Continent Type
Controls the continent generator variant in use when generating the overworld.

<table>

<tr>
<td><img src="https://github.com/user-attachments/assets/53bc5d64-d44e-4361-8a4d-e7f0fd8d1b88" /></td>
<td>UPLIFT</td>
<td>
Generates a continent that has a deterministic gradient that increases towards the center of the continent.
Otherwise identical to MULTI_IMPROVED.
Wider continent scales will result in larger uplifts at their center. 
Required for 3D rivers.
</td>
</tr>

<tr>
<td><img src="https://github.com/user-attachments/assets/1004b432-f2e2-49df-aaa3-abe5ff3c9b97" /></td>
<td>MULTI-IMPROVED</td>
<td>
Generates naturally shaped continents that gives a good mix of organic shapes and general land form distribution.
Does not support 3D rivers.
</td>
</tr>

<tr>
<td><img src="https://github.com/user-attachments/assets/194fb8c5-16ad-4312-8b75-fced8ce8c89d" /></td>
<td>SINGLE</td>
<td>
Generates a single continent surrounded by endless ocean.
Does not support 3D rivers, skipping, size variance, noise octaves, noise gain or lacunarity customization.
If you want 3D rivers and a single continent set skipping to 1.0 while using an uplift continent.
Retained primarily for historic preset loading compatibility
Continent Shape setting values have a high impact on continent generation shape.
</td>
</tr>

<tr>
<td><img src="https://github.com/user-attachments/assets/41680c48-ddad-45ca-bf05-76fb67cf232b" /></td>
<td>MULTI</td>
<td>
Generates continents closely mapped to the underlying voronoi cell grid.
Does not support 3D rivers, skipping, size variance, noise octaves, noise gain or lacunarity customization.
Retained primarily for historic preset loading compatibility
Continent Shape setting values have a high impact on continent generation shape.
</td>
</tr>


</table>

***

## Continent Shape
Strongly influences the generation shape of legacy continents. 
Not available for UPLIFT or MULTI-IMPROVED continent types.

<table>

<tr>
<td><img src="https://github.com/user-attachments/assets/955271a9-3b7a-44a2-8c1e-23284cba8517" /></td>
<td>EUCLIDEAN</td>
<td>
Mostly fills the underlying voronoi cells. Tends to generate blob shaped continents close to their neighbours.
Typically oceans are compressed and do not compose a great proportion of the world.
</td>
</tr>

<tr>
<td> <img src="https://github.com/user-attachments/assets/e1de51e5-cf92-4b87-9e94-45f696020b00" /> </td>
<td>MANHATTAN</td>
<td>
Generates organic shaped continents with large oceans separating continents.
</td>
</tr>

<tr>
<td> <img src="https://github.com/user-attachments/assets/54bdc2cb-3f7a-4269-bb0a-eddfe6e346cc" /> </td>
<td>NATURAL</td>
<td>
Generates organic shaped continents with moderate oceans separating continents.
</td>
</tr>

</table>
