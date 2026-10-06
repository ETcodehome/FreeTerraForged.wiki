# Island Settings

This page shapes the small island groups, called **archipelagos**, that can appear away from the
main continents. They are blended into ocean and coastal terrain. Turn **Spawn Archipelagos** on to
use the other controls on this page. When it is off, the archipelago layer stays disabled.

## Where islands can appear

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
      <td><strong>Spawn Archipelagos</strong></td>
      <td>Adds or removes the island layer. It is the master switch for the rest of this page.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Island Density</strong></td>
      <td>Controls how often island shapes pass the local density check. Higher values make islands more likely within areas that are open to them.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Landmass Percentage</strong></td>
      <td>Controls how much of the ocean is open to island landmasses. Higher values make the broad eligible areas more common or larger.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Average Island Size</strong></td>
      <td>Sets the broad scale of the island shapes. Higher values make larger islands.</td>
    </tr>
  </tbody>
</table>

Island Density and Landmass Percentage affect different steps. Density controls how readily islands
form inside an eligible area. Landmass Percentage controls how much ocean is eligible.

## Island height and shape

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
      <td><strong>Island Height</strong></td>
      <td>Sets how much the island rises above its surroundings. It scales the main island relief.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Island Base Scale</strong></td>
      <td>Raises or lowers the broad interior of an island before its taller features are added.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Vertical Feature Scale</strong></td>
      <td>Scales the height of island peaks and other vertical features.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Smoothness</strong></td>
      <td>Sets the horizontal size of several island details. Higher values make those shapes broader and smoother. Lower values allow smaller, tighter details.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Mountain Influence</strong></td>
      <td>Controls how strongly mountain peaks affect islands.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Mountain Scale</strong></td>
      <td>Changes the shape of mountain peaks, from rounder forms toward more concentrated, steep peaks. It also changes the amount of small variation near their tops.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Mountain Horizontal Scale</strong></td>
      <td>Sets the horizontal size of mountain features independently of the island's overall scale.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Volcanism Influence</strong></td>
      <td>Controls how often volcanic peaks appear across island interiors.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Volcanism Scale</strong></td>
      <td>Controls the height of the sharp volcanic peaks when they appear.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Volcanism Horizontal Scale</strong></td>
      <td>Sets the horizontal size of volcanic features independently of the island's overall scale.</td>
    </tr>
  </tbody>
</table>

## Underwater edge and beaches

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
      <td><strong>Offshore Depth</strong></td>
      <td>Sets the depth of the shallow underwater shelf around an island. This is separate from the overall ocean depth on the <a href="world-generation-settings">World Generation Settings</a> page.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Shallows Width</strong></td>
      <td>Sets how wide the underwater shelf and shallow transition are around an island.</td>
    </tr>
    <tr>
      <td width="380"></td>
      <td><strong>Beach Coverage</strong></td>
      <td>Controls how much of the island's outer edge is classified as beach. Higher values extend the beach zone farther inland.</td>
    </tr>
  </tbody>
</table>

These controls shape terrain. Newly generated chunks use the updated island and coastline settings.
