# River Settings

This page controls river layouts, channels, widened river sections, wetlands, and effects on water
particles and boats. River layout and terrain controls shape the land. **River Flow Dynamics**
controls particles and boat movement.

## River layout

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
      <td>Rolls a different river layout from the same world seed.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>River Count</strong></td>
      <td>Sets how many main rivers are laid out for each continent. Branch rivers join these main routes.</td>
    </tr>
  </tbody>
</table>

## Main rivers and branches

Main rivers are the larger routes across a continent. Branch rivers are smaller channels that join
them. Each group has the same six controls, so you can tune the main channels and their branches
separately.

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
      <td><strong>Bed Depth</strong></td>
      <td>Sets how far the central channel cuts below the water line, measured in blocks.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Min Bank Height</strong> and <strong>Max Bank Height</strong></td>
      <td>Set the range used for the channel's banks and valley floor. Generation uses the gap between these values to set the vertical span.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Bed Width</strong></td>
      <td>Sets the width of the central river channel.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Bank Width</strong></td>
      <td>Sets how far the river's banks and surrounding valley extend beyond the central channel.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Fade</strong></td>
      <td>Sets how far along a river the channel and banks take to reach their full profile. Lower values reach the full profile sooner. Higher values extend the smaller starting profile farther along the river.</td>
    </tr>
  </tbody>
</table>

## Lakes

These controls widen and deepen a river where it crosses flatter terrain. This creates broad pools
along the river's route.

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
      <td><strong>Chance</strong></td>
      <td>Sets how often a qualifying flatter section is widened.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Min Start Distance</strong> and <strong>Max Start Distance</strong></td>
      <td>Set where widening begins and ends along the river. Values from 0 to 1 represent fractions of the route.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Depth</strong></td>
      <td>Controls how much deeper the widened section can become.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Size Min</strong> and <strong>Size Max</strong></td>
      <td>Set scale factors for how much the widened section expands.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Min Bank Height</strong> and <strong>Max Bank Height</strong></td>
      <td>The editor shows and saves both values. Current generation ignores them, so changing either value has no effect on terrain.</td>
    </tr>
  </tbody>
</table>

## Wetlands

Wetlands are broad, low, mounded areas alongside rivers.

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
      <td><strong>Chance</strong></td>
      <td>Sets how often a wetland is added along a river.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Size Min</strong> and <strong>Size Max</strong></td>
      <td>Set wetland length along the river. Generation chooses the wetland's width separately.</td>
    </tr>
  </tbody>
</table>

## River flow dynamics

These switches control particles and boat movement where FTF river flow data is available.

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
      <td><strong>Flow Particles</strong></td>
      <td>Shows moving water particles above flowing river water.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Flow Pushes Boats</strong></td>
      <td>Lets river current push boats while they are in flowing water.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Navigable Waterfalls</strong></td>
      <td>Lets a boat rise while submerged in a flowing area, helping it travel up waterfalls. This only takes effect when <strong>Flow Pushes Boats</strong> is also on.</td>
    </tr>
  </tbody>
</table>

Newly generated chunks use the updated river and wetland settings.
