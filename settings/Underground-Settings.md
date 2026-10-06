# Underground Settings

This page controls underground cave shapes and which biomes appear below the surface. Cave shapes
decide where air-filled spaces form. Underground biome settings decide what those spaces look like
and which surface biomes can continue underground.

## Cave shapes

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
      <td><strong>Entrance Cave Chance</strong></td>
      <td>Changes how often larger cave openings form near the surface.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Cheese Cave Depth Offset</strong></td>
      <td>Sets the depth boundary where broad, roomy caves can begin to form.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Cheese Cave Chance</strong></td>
      <td>Changes how much broad, roomy space is carved underground.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Spaghetti Cave Chance</strong></td>
      <td>Changes how often narrow, winding tunnels form.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Noodle Cave Chance</strong></td>
      <td>Changes how often long, thin tunnels form.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Large Ore Veins</strong></td>
      <td>Turns Minecraft's larger underground ore deposits on or off.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Ravine Carver Probability</strong></td>
      <td>The editor shows and saves this slider. Current generation ignores its value, so changing it has no effect on ravines.</td>
    </tr>
  </tbody>
</table>

Each cave chance slider controls a different cave shape. Underground biome settings control biome
choices. Cave generation also uses the world height and depth chosen on
[World Generation Settings](world-generation-settings).

## Underground biomes

These settings choose biome regions for underground spaces. The cave-shape settings above control
where caves form.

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
      <td><strong>Underground Biome Horizontal Size</strong></td>
      <td>Sets how wide underground biome regions are. Larger values make broader areas. It also affects ordinary surface biomes that continue underground.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Underground Biome Vertical Size</strong></td>
      <td>Sets how tall those underground areas can be. The maximum is limited by the world's height and depth.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Cave Biome Coverage</strong></td>
      <td>Sets what share of underground space uses cave biomes. At 0%, none uses cave biomes. At 100%, they fill eligible underground areas.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Cave Climate Influence</strong></td>
      <td>Sets how strongly temperature and moisture guide cave biome choice. At 0%, climate has no influence. Higher values favor a closer climate match.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Vertical Cave Biome Banding</strong></td>
      <td>Spreads cave biomes across broad bands at different underground heights. Turning it off confines them to their usual depths. Surface biome placement is controlled separately.</td>
    </tr>
  </tbody>
</table>

Newly generated chunks use the updated underground biome settings.
