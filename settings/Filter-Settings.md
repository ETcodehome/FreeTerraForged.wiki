# Filter Settings

These controls shape terrain during world generation. **Hydraulic Erosion** simulates small drops of
water moving downhill. They carry material away from higher ground and leave some in lower places.
**Smoothing** then softens nearby height differences.

## Hydraulic erosion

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
      <td><strong>Droplets Per Chunk</strong></td>
      <td>Sets how many simulated water paths start in each chunk. More paths give erosion more opportunities to reshape the ground and require more processing.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Droplet Lifetime</strong></td>
      <td>Sets how many steps each drop can travel before it stops. Longer paths can affect a larger area.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Droplet Volume</strong></td>
      <td>Sets how much water each drop starts with. This affects how much loose material it can carry.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Droplet Velocity</strong></td>
      <td>Sets how quickly each drop starts moving. This affects the path it follows and how much material it can carry.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Erosion Rate</strong></td>
      <td>Sets how strongly moving drops cut material from the ground.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Deposit Rate</strong></td>
      <td>Sets how strongly drops leave carried material behind when they can no longer carry as much. The current English UI spells this label “Deposite Rate.”</td>
    </tr>
  </tbody>
</table>

The number of drops and their lifetime control how much simulation runs. The other four settings
shape each drop's behavior. Erosion and deposit rates control how much simulated material movement
is applied.

## Smoothing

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
      <td><strong>Smoothing Iterations</strong></td>
      <td>Sets how many times the smoothing pass repeats. Zero skips the pass. More passes strengthen its effect.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Smoothing Radius</strong></td>
      <td>Sets how far around a point the pass looks when comparing nearby heights. A wider radius spreads the comparison over a larger neighborhood.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Smoothing Rate</strong></td>
      <td>Sets how strongly each pass moves heights toward the neighborhood's average. Lower values keep more of the original bumps and dips.</td>
    </tr>
  </tbody>
</table>

These filters shape new terrain generated from the preset.
