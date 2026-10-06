# Terrain Settings

This page shapes where different landforms appear and how tall, broad, or varied they are.
[Climate Settings](climate-settings) controls the temperature and moisture patterns used to choose
biomes.

## General terrain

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
      <td>Rolls a different terrain pattern from the same world seed.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Terrain Region Size</strong></td>
      <td>Sets how large the areas of each terrain style are. Larger values make broader regions.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Global Vertical Scale</strong></td>
      <td>Makes landforms across the world taller or flatter. Uplift uses its own raised land height.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Global Horizontal Scale</strong></td>
      <td>Makes landforms across the world broader or more tightly spaced.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Fancy Mountains</strong></td>
      <td>Adds an extra shaping pass to mountains for more detailed forms. Turning it off can save some processing.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Legacy Mountain Scaling</strong></td>
      <td>Uses an older formula for mountain width and height. This changes how the Mountain sliders are interpreted.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Mountain Variety</strong></td>
      <td>Adds differences between mountain regions. At zero, ranges use the same settings. Higher values allow more variation in height, width, starting elevation, and ruggedness.</td>
    </tr>
  </tbody>
</table>

## Terrain styles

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
      <td><strong>Weight</strong></td>
      <td>Adjusts this style's chance of selection relative to the others. A value of zero removes the style from selection.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Base Scale</strong></td>
      <td>Raises or lowers the style's underlying height.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Vertical Scale</strong></td>
      <td>Makes the style's hills and peaks taller or flatter.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Horizontal Scale</strong></td>
      <td>Makes its landforms broader or more closely packed.</td>
    </tr>
  </tbody>
</table>

The style groups are listed below.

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
      <td><strong>Steppe</strong></td>
      <td>Broad, mostly flat open ground with gentle height changes.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Plains</strong></td>
      <td>Open, gently rolling lowlands.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Hills</strong></td>
      <td>Rounded, rolling rises and dips.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Dales</strong></td>
      <td>Softer rolling hills and valleys.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Plateau</strong></td>
      <td>Raised areas with broad tops and stepped slopes.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Badlands</strong></td>
      <td>More broken, ridged, and terraced ground.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Torridonian</strong></td>
      <td>A mix of flatter ground and rough, terraced hills.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Mountains</strong></td>
      <td>Tall, rugged mountain ranges.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Volcano</strong></td>
      <td>Forms volcanic cones and their surrounding slopes. <strong>Weight</strong> affects how often they appear. The visible <strong>Base Scale</strong>, <strong>Vertical Scale</strong>, and <strong>Horizontal Scale</strong> sliders currently have no effect.</td>
    </tr>
  </tbody>
</table>

When **Uplift** is selected on the [World Generation Settings](world-generation-settings) page, the
editor locks some height controls to keep land above its raised continental floor.

Newly generated chunks use the updated terrain settings.
