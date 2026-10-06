# Surface Settings

These controls adjust how exposed slopes are covered with grass, soil, loose gravel, and rock. They
are part of the surface erosion decorator. For river channels and hills, see
[River Settings](river-settings).

## Erosion decorator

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
      <td><strong>Erosion Decorator</strong></td>
      <td>Turns the surface material changes on or off. Turning it off disables the other controls on this page.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Rock Steepness</strong></td>
      <td>Sets how steep a slope must be before it gets exposed rock. Higher values reserve bare rock for steeper slopes.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Scree Steepness</strong></td>
      <td>Sets the slope threshold for loose gravel. Higher values limit it to steeper slopes.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Dirt Steepness</strong></td>
      <td>Sets the slope threshold for dirt and ground-cover changes. Higher values mean fewer slopes reach that threshold.</td>
    </tr>
  </tbody>
</table>

The editor keeps these thresholds in order. Rock must be at least as high as Scree. Scree must be at
least as high as Dirt. Together they create a gradual progression from gentler ground to scree and
then exposed rock as a slope gets steeper.

## Height transitions

The height controls are offsets from the generator's baseline. On uplifted continents, that baseline
rises with the landmass, so the settings follow the raised terrain.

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
      <td><strong>Rock Min</strong></td>
      <td>Moves the height where surfaces become fully rocky. A higher setting keeps soil and other cover on higher ground. A lower setting brings rock farther down the landscape.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Rock Variance</strong></td>
      <td>Widens or narrows the uneven transition into rocky surfaces around Rock Min. Higher values make the change less uniform across the landscape.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Dirt Min</strong></td>
      <td>Moves the height band where sloped ground changes between dirt and grass cover and more exposed material. A higher value keeps that cover on higher ground. It must stay at or below Rock Min.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Dirt Variance</strong></td>
      <td>Widens or narrows the uneven transition around Dirt Min. Higher values make the change less uniform.</td>
    </tr>
  </tbody>
</table>

Newly generated chunks use the updated surface settings.
