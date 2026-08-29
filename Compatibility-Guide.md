Broadly, FTF is compatible with anything that doesn't significantly alter or try to outright control terrain generation.
Specific advice around mod compatibility is captured below in an attempt to concretely capture tribal knowledge from the terrain generation community about what does and doesn't play nicely.

## Performance mods

<table>
<tr>
<td>
C2ME
https://github.com/RelativityMC/C2ME-fabric
https://github.com/RelativityMC/C2ME-neoforge
</td>
<td>
Strong recommendation
</td>
<td>
**If you install no other optimization mod, this should be the one you choose.**
Versions 0.4 or later require toggling "useDensityFunctionCompiler" in config file to false.
https://github.com/ETcodehome/FreeTerraForged/issues/91
This mod makes the single biggest difference by unblocking and preventing multithreading issues in minecraft world generation.
</td>
</tr>
<tr>
<td>
FastNoise
https://codeberg.org/ZenXArch/FastNoise
</td>
<td>
Avoid
</td>
<td>
Causes network protocol error on complex mod stacks / deep / tall worlds due to biome count tied unsafe optimizations
https://codeberg.org/ZenXArch/FastNoise/issues/36
</td>
</tr>
</table>

##