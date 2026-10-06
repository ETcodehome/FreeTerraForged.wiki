# Climate Settings

This page shapes the temperature and moisture patterns used to choose surface biomes. It also
controls the size and irregularity of biome regions. [Terrain Settings](terrain-settings) and
[World Generation Settings](world-generation-settings) pages control land shape.

## Temperature and moisture

Temperature and moisture are separate maps. Together they help determine which biome fits each
location. The controls use the same terms in both maps.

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
      <td><strong>Seed Offset</strong></td>
      <td>Rolls a different temperature or moisture pattern. Each map has its own button.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Scale</strong></td>
      <td>Sets the width of the warm/cool bands or wet/dry patches. Higher values make broader patterns. Lower values make them change over shorter distances.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Falloff</strong></td>
      <td>Changes how much of the map sits near moderate values versus the warm/cold or wet/dry extremes. Higher values make the transition sharper and leave the extremes to smaller areas.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Min</strong> and <strong>Max</strong></td>
      <td>Set the lowest and highest allowed values for that map. Moving them closer together narrows the climate range. Moving them farther apart widens it.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Bias</strong></td>
      <td>Shifts the map toward one end of its range. Positive values favor warmer or wetter readings. Negative values favor cooler or drier readings. The Min and Max still limit the result.</td>
    </tr>
  </tbody>
</table>

These settings shape map patterns. Temperature Scale controls how broadly warm and cool areas
spread.

## Biome shape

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
      <td><strong>Surface Biome Size</strong></td>
      <td>Sets the typical width of surface biome regions. Higher values make the regions larger. Lower values make them smaller.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Macro Noise Size</strong></td>
      <td>Changes the size of a broad background pattern. Current world generation uses it for a rare Mushroom Fields biome on islands and one terrain adjustment around strong rivers.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Biome Warp Size</strong></td>
      <td>Sets how broad the bends are when biome regions are warped.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Biome Warp Strength</strong></td>
      <td>Sets how far those bends can shift biome sampling. Higher values make region outlines more strongly warped.</td>
    </tr>
  </tbody>
</table>

## Biome edge shape

These settings add irregularity near biome boundaries. Region size is set above. The edge settings
change which climate is sampled near a boundary.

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
      <td><strong>Type</strong></td>
      <td>Chooses the pattern used for the edge detail. The menu includes smooth, cellular, ridged, repeating, and random styles.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Scale</strong></td>
      <td>Sets the size of that pattern. Higher values make broader features. Lower values make finer detail.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Octaves</strong></td>
      <td>Sets how many layers of detail are combined for pattern types that support layered detail. More layers can make the pattern more detailed.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Gain</strong></td>
      <td>Sets how much each added detail layer contributes.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Lacunarity</strong></td>
      <td>Sets how much smaller each added detail layer becomes.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Strength</strong></td>
      <td>Sets the maximum distance, in blocks, that the climate sample can be shifted near a region edge. Higher values can make the edge detail more noticeable.</td>
    </tr>
  </tbody>
</table>

The pattern names are technical, so the biome preview is the clearest way to compare their
appearance. Newly generated chunks use the updated climate settings.
