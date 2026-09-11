# FreeTerraForged 1.21.1 Post-Rename Test Plan

## 1. Package & Namespace Refactoring

### 1.1 Internal Package References
- [ ] Verify all Java package declarations use `com.freeterra` instead of RTF namespaces
- [ ] Confirm all import statements reference FTF packages exclusively
- [ ] Test that no RTF-prefixed classes remain in codebase
- [ ] Validate compiled jar contains no RTF namespace collisions

### 1.2 Mod ID & Resource Locations
- [ ] Verify mod ID in mods.toml is set to `freeterra`
- [ ] Confirm all advancement IDs use `freeterra:` prefix
- [ ] Test biome registry names use `freeterra:` namespace
- [ ] Validate feature registry paths use correct FTF identifiers
- [ ] Check loot table paths reference `freeterra:loot_tables/`
- [ ] Verify recipe paths use `freeterra:recipes/`

### 1.3 Legacy Mod Conflict Prevention
- [ ] Generate world with both RTF and FTF mods installed (if available)
- [ ] Confirm no namespacing conflicts in world generation
- [ ] Test mod messages/logs display FTF branding, not RTF
- [ ] Verify datapacks from RTF mods don't override FTF features
- [ ] Check that old RTF biomes and features remain separate from FTF equivalents

### 1.4 Datapack Export Naming
- [ ] Export custom preset as datapack
- [ ] Verify exported datapack folder structure uses `freeterra:` paths
- [ ] Confirm all internal datapack resources reference FTF namespace
- [ ] Test exported datapack integrates without conflicts
- [ ] Validate datapack.mcmeta lists correct namespace

### 1.5 Metadata & Branding
- [ ] Check modinfo.toml displays "FreeTerraForged" as display name
- [ ] Verify mod description reflects FTF branding
- [ ] Confirm credits list FreeTerraForged contributors (not RTF)
- [ ] Test in-game mod list shows correct mod name and version
- [ ] Validate all config file headers reference FTF, not RTF

---

## 2. Preset System & UI

### 2.1 Preset Loading & Management
- [ ] Load all default presets without errors
- [ ] Create new custom preset and verify it saves
- [ ] Load previously saved custom preset from disk
- [ ] Rename custom preset via UI text field
- [ ] Verify renamed preset persists after reload
- [ ] Copy default preset to create new custom variant
- [ ] Test copied preset is independent of original

### 2.2 Preset List Display
- [ ] Verify custom presets display with gold/warm color text
- [ ] Confirm legacy RTF presets (if migrated) display with grey color
- [ ] Test default FTF presets display with standard color
- [ ] Validate sort order of presets (defaults first, then custom)
- [ ] Confirm preset names are fully visible in list (no truncation issues)
- [ ] Test scrolling preset list if >8 presets exist

### 2.3 Preset Selection & Input
- [ ] Click on a preset to select it
- [ ] Verify preset name auto-populates in input field
- [ ] Confirm preview updates when preset is selected
- [ ] Test that selecting preset doesn't auto-apply changes (until Done clicked)
- [ ] Validate input field accepts typed preset names

### 2.4 Preset Action Buttons
- [ ] "Create Default" button creates new preset with default values
- [ ] Confirm "Create Default" button is enabled only when no preset selected
- [ ] "Copy" button creates duplicate of selected preset
- [ ] Verify "Copy" creates new preset (doesn't overwrite original)
- [ ] "Rename" button activates text field for renaming
- [ ] Test "Delete" button removes custom preset
- [ ] Confirm "Delete" is disabled for default presets
- [ ] Verify deletion requires confirmation (no accidental deletes)

### 2.5 Preset Metadata
- [ ] Display last-modified timestamp for each custom preset
- [ ] Verify timestamp updates when preset is modified
- [ ] Test timestamp format is human-readable (not epoch)
- [ ] Confirm timestamp persists across game restarts

### 2.6 Preset Classification
- [ ] Distinguish template presets (read-only) from custom (editable)
- [ ] Verify template presets cannot be deleted
- [ ] Test custom presets can be freely edited and deleted
- [ ] Confirm tooltip indicates preset type on hover

### 2.7 Seed & Randomization
- [ ] Test seed input field accepts numeric values
- [ ] Verify non-numeric input is rejected or cleared
- [ ] Test randomize button generates new random seed
- [ ] Confirm generated seed updates seed input field
- [ ] "Apply to parent" checkbox toggles visibility correctly
- [ ] Test that enabled "Apply to parent" affects parent world seed

---

## 3. Preview Rendering (2D & 3D)

### 3.1 2D Preview Rendering
- [ ] 2D preview loads and renders without flickering
- [ ] Verify preview updates when terrain settings change
- [ ] Test preview responsiveness (updates within 2 seconds)
- [ ] Confirm preview maintains aspect ratio
- [ ] Validate no visual artifacts or distortion in 2D map

### 3.2 3D Isometric Preview Rendering
- [ ] 3D isometric preview renders without lag
- [ ] Verify 3D preview updates when biome/terrain settings change
- [ ] Test preview quality at default render distance
- [ ] Confirm 3D render shows water, land, and structure features
- [ ] Validate lighting and shading appears correct

### 3.3 Preview Zoom Controls
- [ ] Scroll wheel zooms 2D preview in/out smoothly
- [ ] Test zoom limits (minimum and maximum bounds)
- [ ] Verify 2D preview zoom is intuitive and responsive
- [ ] Confirm 3D preview zoom works independently
- [ ] Test zoom persists during preview updates

### 3.4 Preview Pan Controls
- [ ] Click and drag pans 2D preview
- [ ] Test panning in all four directions
- [ ] Verify pan doesn't cause visual glitches
- [ ] Confirm 3D preview camera can be rotated/panned
- [ ] Test pan/rotation state persists during updates

### 3.5 Render Mode Selection
- [ ] Cycle through render modes: Biome, Hypsometric, Topography, etc.
- [ ] Verify each mode renders distinct visualization
- [ ] Confirm mode switching is instantaneous
- [ ] Test that mode selection persists in UI state
- [ ] Validate legend updates for each render mode

### 3.6 Preview Legend & Hover Info
- [ ] Legend displays current render mode colors
- [ ] Test mouse hover over preview updates legend info
- [ ] Confirm biome name displays on hover (Biome mode)
- [ ] Verify altitude/elevation displays on hover (Hypsometric mode)
- [ ] Test legend updates smoothly without lag
- [ ] Confirm hover info is accurate to mouse position

### 3.7 Spawn Point Selection
- [ ] Click on 2D preview to set spawn point
- [ ] Verify clicked location highlights on map
- [ ] Confirm spawn coordinates update in UI
- [ ] Test spawn point persists in preset
- [ ] Validate spawn point applies correctly to world generation

### 3.8 Preview Cache & State Management
- [ ] Navigate away from preview page and return
- [ ] Confirm preview cache preserves previous render
- [ ] Test no memory leaks with many preview generations
- [ ] Verify preview doesn't cause stuttering in other UI elements
- [ ] Confirm cache clears when seed/major settings change

### 3.9 Biome Preview with Pipeline
- [ ] Enable biome pipeline in advanced settings
- [ ] Verify 2D preview shows biome colors correctly
- [ ] Test 3D preview includes biome-specific features
- [ ] Confirm biome transitions render smoothly
- [ ] Validate custom biome colors display in preview

---

## 4. World Generation Settings

### 4.1 Terrain Configuration Page
- [ ] Access Terrain settings page via << >> navigation
- [ ] Verify all terrain sliders load with default values
- [ ] Test continental scale slider (Small/Medium/Large/Huge)
- [ ] Confirm erosion level slider affects terrain detail
- [ ] Validate terrain seed input field accepts/persists values
- [ ] Test preview updates when terrain values change

### 4.2 Surface Configuration
- [ ] Access Surface settings page
- [ ] Test surface density slider (affects terrain roughness)
- [ ] Verify beach material selection
- [ ] Test beach size slider
- [ ] Confirm surface decorator toggle enables/disables options
- [ ] Validate preview reflects surface setting changes

### 4.3 Underground Configuration
- [ ] Access Underground settings page
- [ ] Verify cavern size slider (affects cave dimensions)
- [ ] Test cavern density slider
- [ ] Confirm stratified block layer controls
- [ ] Test underground y-level controls
- [ ] Validate cave decorator options

### 4.4 Climate Configuration
- [ ] Access Climate settings page
- [ ] Test temperature distribution slider
- [ ] Verify humidity/rainfall slider
- [ ] Confirm biome scale slider
- [ ] Test climate seed input
- [ ] Validate biome distribution in preview

### 4.5 River Configuration
- [ ] Access River settings page
- [ ] Test river size slider
- [ ] Verify river density slider
- [ ] Confirm river seed input field
- [ ] Test flow particle visibility toggle
- [ ] Validate rivers render in 3D preview

### 4.6 Island Configuration
- [ ] Access Island settings page
- [ ] Test island generation toggle (enable/disable)
- [ ] Verify island size slider
- [ ] Confirm island density slider
- [ ] Test island scale restrictions
- [ ] Validate islands appear in preview only when enabled

### 4.7 Slider Constraints & Bounds
- [ ] Verify all sliders have min/max bounds
- [ ] Test slider cannot exceed bounds via dragging
- [ ] Confirm numeric input respects bounds
- [ ] Test slider lock/unlock toggle (if available)
- [ ] Validate constraint feedback in UI

### 4.8 Uplift Continent Type
- [ ] Test Uplift continent type availability
- [ ] Verify certain scale restrictions apply to Uplift
- [ ] Confirm terrain preview changes with Uplift enabled
- [ ] Test Uplift incompatible options are disabled
- [ ] Validate Uplift generates distinct tall mountains

### 4.9 World Dimensions
- [ ] Test world height adjustment slider
- [ ] Verify world depth adjustment slider
- [ ] Confirm sea level adjustment affects water placement
- [ ] Test dimension changes affect all biome sizes
- [ ] Validate preview updates with dimension changes

### 4.10 Ocean Depth
- [ ] Test ocean depth slider range (depends on sea level)
- [ ] Verify ocean depth minimum increases with lower sea level
- [ ] Confirm ocean depth maximum is clamped appropriately
- [ ] Test deep ocean biome generation with adjusted depth
- [ ] Validate ocean features scale with depth

---

## 5. Underground Biome System

### 5.1 Underground Biome Size Controls
- [ ] Access underground biome settings
- [ ] Test horizontal size slider (affects biome width)
- [ ] Verify vertical size slider (affects biome height)
- [ ] Confirm size changes affect cave biome frequency
- [ ] Test size constraints based on world depth

### 5.2 Underground Biome Coverage
- [ ] Test biome coverage percentage slider
- [ ] Verify coverage affects number of distinct cave biomes
- [ ] Confirm preview shows varying cave biome patches
- [ ] Test coverage slider range (0-100%)
- [ ] Validate realistic cave biome distribution

### 5.3 Underground Biome Climate
- [ ] Test climate influence toggle
- [ ] Verify surface biome climate affects cave biomes
- [ ] Confirm temperature distribution in caves
- [ ] Test humidity/moisture affects cave features
- [ ] Validate biome blending at transitions

### 5.4 Cave Biome Vertical Banding
- [ ] Test "allow vertical biome banding" toggle
- [ ] Disable toggle: confirm cave biomes consistent vertically
- [ ] Enable toggle: verify cave biomes vary at different depths
- [ ] Test banding generates visually distinct layers
- [ ] Validate banding doesn't cause cave instability

### 5.5 Underground Biome Preview
- [ ] Verify biome preview includes underground biomes
- [ ] Test underground biome colors display in legend
- [ ] Confirm preview shows cave biome distribution
- [ ] Test preview updates when underground settings change
- [ ] Validate underground biome names display on hover

---

## 6. River Flow Dynamics

### 6.1 Flow Particle System
- [ ] Enable flow particle visibility toggle
- [ ] Verify particles render in river/stream blocks
- [ ] Confirm particles flow in correct direction
- [ ] Test particle density is configurable
- [ ] Validate particles don't cause performance issues

### 6.2 Boat Flow Navigation
- [ ] Place boat in river with boats enabled
- [ ] Test boat moves downstream automatically
- [ ] Verify boat can be paddled upstream (with effort)
- [ ] Confirm boat flow respects water current direction
- [ ] Test boat physics realistic and responsive

### 6.3 Navigable Waterfalls
- [ ] Test navigable waterfalls toggle
- [ ] Enable toggle: verify boats can traverse waterfalls
- [ ] Disable toggle: confirm boats cannot go up waterfalls
- [ ] Test waterfall carving depth
- [ ] Validate waterfall aesthetics in 3D preview

### 6.4 3D River Carving
- [ ] Generate world with 3D river carving enabled
- [ ] Verify rivers carve proper valleys into terrain
- [ ] Test river depth is proportional to size slider
- [ ] Confirm river banks are steep and defined
- [ ] Validate river transitions smoothly into terrain

### 6.5 River Valley Aesthetics
- [ ] Test valley vegetation generation (trees, grass)
- [ ] Verify river banks include proper slope vegetation
- [ ] Confirm water doesn't appear to "float" above landscape
- [ ] Test canyon-like features for large rivers
- [ ] Validate oxbow lakes generate naturally

### 6.6 River Gasket Generation
- [ ] Test river gasket toggle (prevents water spillage)
- [ ] Enable gasket: confirm no water leaks from river floor
- [ ] Disable gasket: test for potential water leakage
- [ ] Verify gasket generation doesn't affect river appearance
- [ ] Test gasket performance overhead

### 6.7 River Networks
- [ ] Test tributary generation (smaller rivers feed larger)
- [ ] Verify river networks are hydrologically realistic
- [ ] Confirm rivers flow downhill toward lower elevation
- [ ] Test river intersection merging
- [ ] Validate river connectivity in preview

---

## 7. Compatibility & Integration

### 7.1 Biolith Integration
- [ ] Install Biolith mod alongside FTF
- [ ] Verify biome preview includes Biolith features
- [ ] Test custom Biolith biomes generate correctly
- [ ] Confirm Biolith structures integrate seamlessly
- [ ] Validate preview shows Biolith coloration correctly

### 7.2 C2ME Compatibility Guard
- [ ] Install C2ME mod alongside FTF
- [ ] Verify no density function conflicts occur
- [ ] Test chunk generation performance with C2ME
- [ ] Confirm world generation completes without errors
- [ ] Validate C2ME compatibility guard message displays

### 7.3 Nature's Spirit Compatibility
- [ ] Install Nature's Spirit mod (if applicable)
- [ ] Test custom Nature's Spirit biomes integrate
- [ ] Verify Nature's Spirit biomes appear in biome list
- [ ] Confirm biome transitions with NS biomes
- [ ] Validate features from NS mod generate correctly

### 7.4 Fabric vs NeoForge Parity
- [ ] Generate worlds on Fabric version
- [ ] Generate identical seed on NeoForge version
- [ ] Compare chunk outputs between versions
- [ ] Test all features generate identically
- [ ] Verify UI behaves consistently across loaders
- [ ] Confirm no loader-specific bugs

### 7.5 Custom Biome Features
- [ ] Create datapack with custom biome additions
- [ ] Test custom biome spawning in FTF world
- [ ] Verify custom features (trees, decorations) appear
- [ ] Confirm custom biome climate values respected
- [ ] Test custom biome transitions work smoothly

### 7.6 Biome Modifiers
- [ ] Create datapack with biome modifier
- [ ] Verify modifiers apply strata correctly
- [ ] Test decorator application on FTF biomes
- [ ] Confirm modifier priority/ordering respected
- [ ] Validate modifier feature loot tables function

### 7.7 Datapack Integration
- [ ] Load multiple datapacks alongside FTF
- [ ] Verify all datapacks load without conflicts
- [ ] Test datapack apply order (FTF loads appropriately)
- [ ] Confirm no resource conflicts between packs
- [ ] Validate datapacks modify FTF correctly

### 7.8 Resourcepack Compatibility
- [ ] Apply custom resourcepack to FTF world
- [ ] Test biome colors override if specified
- [ ] Verify texture replacements work
- [ ] Confirm font/UI changes don't break FTF GUI
- [ ] Validate resourcepack compatibility with features

---

## 8. Performance & Stability

### 8.1 Multiple World Generation
- [ ] Generate 5+ worlds with different presets
- [ ] Verify no crashes during world creation
- [ ] Test world generation completes within reasonable time
- [ ] Confirm saved worlds load without errors
- [ ] Validate no memory leaks after multiple generations

### 8.2 Rapid Preset Switching
- [ ] Switch between presets every 2 seconds
- [ ] Verify preview regenerates without lag
- [ ] Test UI remains responsive during preview updates
- [ ] Confirm no preview rendering artifacts
- [ ] Validate no resource accumulation

### 8.3 Preview Cache Memory
- [ ] Edit same preset 20+ times
- [ ] Monitor memory usage during edits
- [ ] Verify cache doesn't retain old previews
- [ ] Test cache cleanup after preset deletion
- [ ] Confirm stable memory footprint

### 8.4 Chunk Generation Speed
- [ ] Measure chunk generation time (baseline)
- [ ] Compare speed to previous version
- [ ] Test generation with various preset complexities
- [ ] Verify optimization didn't reduce quality
- [ ] Confirm seed generation produces expected terrain

### 8.5 Large World Generation
- [ ] Create large world (100+ chunks)
- [ ] Verify generation completes without crashing
- [ ] Test no stuttering during generation
- [ ] Confirm chunk loading smooth and responsive
- [ ] Validate terrain quality consistent across chunks

### 8.6 Preset Load Time
- [ ] Measure time to load preset list
- [ ] Verify list loads in <1 second
- [ ] Test no stuttering when opening preset dialog
- [ ] Confirm responsive with 30+ custom presets
- [ ] Validate preset search/filter performance

### 8.7 GUI Responsiveness
- [ ] Test all UI elements respond within 100ms
- [ ] Verify scrolling is smooth in lists
- [ ] Confirm slider dragging is fluid
- [ ] Test button clicks register immediately
- [ ] Validate no input lag in text fields

### 8.8 Crash Testing
- [ ] Set extreme slider values (min/max)
- [ ] Test invalid preset names (special characters)
- [ ] Attempt to delete preset during preview update
- [ ] Rapid click multiple buttons simultaneously
- [ ] Test out-of-memory handling gracefully

---

## 9. Datapack Export

### 9.1 Export Process
- [ ] Create custom preset
- [ ] Locate and click "Export as Datapack" button
- [ ] Verify export dialog appears
- [ ] Test datapack file is created successfully
- [ ] Confirm export location is user-selected directory

### 9.2 Exported Datapack Structure
- [ ] Verify pack.mcmeta file exists and is valid
- [ ] Test namespace folder structure (freeterra/)
- [ ] Confirm datagen output folder included
- [ ] Verify all resource files are present
- [ ] Test datapack.zip if compressed export enabled

### 9.3 Resource Paths in Export
- [ ] Verify all worldgen paths use freeterra: namespace
- [ ] Test dimension type paths are correct
- [ ] Confirm biome paths properly namespaced
- [ ] Verify feature paths are complete
- [ ] Test structure paths included if applicable

### 9.4 Datapack Functionality
- [ ] Copy exported datapack to world datapacks folder
- [ ] Test datapack applies to new world correctly
- [ ] Verify exported preset features generate identically
- [ ] Confirm no error messages in logs
- [ ] Test datapack can be deleted/disabled safely

### 9.5 Exported Preset Fidelity
- [ ] Create custom preset with specific values
- [ ] Export preset to datapack
- [ ] Generate world using exported datapack
- [ ] Compare terrain to in-UI generated world (same seed)
- [ ] Verify output is identical

### 9.6 Datapack Metadata
- [ ] Verify pack.mcmeta version matches game version
- [ ] Test pack.mcmeta description is accurate
- [ ] Confirm pack_format is correct
- [ ] Verify credits/authors listed correctly
- [ ] Test supported game versions documented

---

## 10. Migration & Backward Compatibility

### 10.1 Old RTF World Files
- [ ] Locate old ReTerraForged world save
- [ ] Load world in new FTF version
- [ ] Verify world loads without corruption
- [ ] Test chunks are accessible and navigable
- [ ] Confirm terrain features intact (mountains, rivers, etc.)

### 10.2 Legacy Preset Migration
- [ ] If legacy presets exist in old format
- [ ] Test auto-conversion to new format
- [ ] Verify converted presets display correctly
- [ ] Confirm no settings lost in conversion
- [ ] Test converted presets can be edited

### 10.4 Mod Author Compatibility Patches
- [ ] Install mod designed for old RTF
- [ ] Test mod features integrate with FTF
- [ ] Verify old RTF compatibility patches still function
- [ ] Confirm no namespace collision issues
- [ ] Test features from old mod appear in world

### 10.5 Datapack Backward Compatibility
- [x] ✅ Locate datapack from legacy RTF file location
- [x] ✅ Locate datapack from legacy TF file location
- [x] ✅ Load datapack from new FTF location
- [x] ✅ New presets save into correct ftf folders.
- [x] ✅ Test datapack applies without conflicts
- [x] ✅ Confirm namespace doesn't cause issues

### 10.6 Seed Stability
- [x] ✅ Confirm world shape remains unchanged when modifying biomes via biome and library mods.
- [x] ✅ Test river generation consistently matches configurations
Issues with river forks not obeying branch settings. Not super bothered by this personally.

---

## 11. Critical Regression Tests

### 11.1 3D River Generation
- [ ] Generate world with rivers enabled
- [ ] Verify rivers carve proper 3D valleys
- [ ] Test river depth appropriate to size
- [ ] Confirm water flows correctly downhill
- [ ] Validate river intersections merge properly
- [ ] Test waterfalls generate at elevation changes
- [ ] Confirm river aesthetics pleasing and realistic

### 11.2 Island Generation
- [ ] Enable island generation toggle
- [ ] Verify islands spawn in ocean biomes
- [ ] Test island size appropriate to slider value
- [ ] Confirm island density matches setting
- [ ] Validate vegetation on islands generates
- [ ] Test island scale restrictions enforced
- [ ] Verify islands don't overlap terrain chunks

### 11.3 Strata & Block Palette Decoration
- [ ] Verify stone strata layers generate correctly
- [ ] Test ore distribution within strata
- [ ] Confirm dirt/gravel/sand layers present
- [ ] Test mineral vein generation
- [ ] Validate block palette diversity
- [ ] Confirm decorative block placement

### 11.4 Trail Ruins & Structure Burial
- [ ] Generate world with structures enabled
- [ ] Verify Trail Ruins generate in appropriate biomes
- [ ] Test Trail Ruins are partially buried
- [ ] Confirm structure loot is accessible
- [ ] Validate no floating structures
- [ ] Test structure spacing/frequency appropriate

### 11.5 Cave Carving & Water Sealing
- [ ] Generate world with caves enabled
- [ ] Verify caves carve large open spaces
- [ ] Test water sealing (no water flooding caves)
- [ ] Confirm cave floors have solid blocks
- [ ] Validate cave entrances appropriate
- [ ] Test lava lakes form in caves

### 11.6 Swamp Wetland Generation
- [ ] Generate world with swamp biome
- [ ] Verify wetland terrain generates (shallow water)
- [ ] Test mangrove/dark oak trees in swamps
- [ ] Confirm lily pads and water plants
- [ ] Validate water level appropriate for swamps
- [ ] Test vegetation density realistic

### 11.7 Swamp Tree Placement
- [ ] Test tree generation in swamp biomes
- [ ] Verify tree roots extend into water
- [ ] Confirm tree variety (oak, mangrove, etc.)
- [ ] Test tree density not too sparse/dense
- [ ] Validate tree heights and shapes realistic

### 11.8 Biome Transitions & Edges
- [ ] Test smooth transitions between biomes
- [ ] Verify biome boundaries aren't harsh
- [ ] Confirm adjacent biome climate affects edges
- [ ] Test biome-specific features at boundaries
- [ ] Validate transition zones are realistic
- [ ] Test edge cases (biome triangles, rare borders)

### 11.9 Terrain Height Continuity
- [ ] Generate large world (200+ chunks)
- [ ] Test terrain height doesn't have discontinuities
- [ ] Verify no "sudden cliffs" between chunks
- [ ] Confirm noise-based generation is smooth
- [ ] Test mountain ranges flow naturally
- [ ] Validate plateaus and valleys seamless

---

## 12. UI Polish & Edge Cases

### 12.1 Language & Localization
- [ ] Test all UI text keys render correctly
- [ ] Verify no untranslated placeholder keys visible
- [ ] Test multiple language options (if available)
- [ ] Confirm tooltips are translated consistently
- [ ] Validate special characters display properly
- [ ] Test right-to-left language support (if applicable)

### 12.2 Tooltips & Help Text
- [ ] Hover over each setting to trigger tooltip
- [ ] Verify tooltips appear within 500ms
- [ ] Test tooltip text is readable and helpful
- [ ] Confirm tooltips don't obscure content
- [ ] Validate tooltip positioning correct

### 12.3 GUI Scale Support
- [ ] Test GUI at 1x scale (small text)
- [ ] Verify GUI at 2x scale (standard)
- [ ] Test GUI at 3x scale (larger)
- [ ] Confirm GUI at 4x scale (very large)
- [ ] Validate all elements readable at each scale
- [ ] Test no layout issues at extreme scales

### 12.4 Preset Name Validation
- [ ] Test preset name with spaces (allowed)
- [ ] Verify preset name with numbers (allowed)
- [ ] Test preset name with special characters (rejection)
- [ ] Confirm preset name length limit enforced
- [ ] Test empty preset name rejected
- [ ] Verify duplicate preset names prevented (or warned)

### 12.5 Empty Preset List
- [ ] Delete all custom presets
- [ ] Verify "no presets" message displays
- [ ] Test "Create Default" button available
- [ ] Confirm UI doesn't break with empty list
- [ ] Validate action buttons disabled appropriately

### 12.6 No Selection States
- [ ] Don't select any preset
- [ ] Verify "Apply", "Copy", "Rename", "Delete" disabled
- [ ] Test preview shows placeholder or last viewed
- [ ] Confirm "Create Default" enabled
- [ ] Validate input field is empty or placeholder

### 12.7 Category Headers & Labels
- [ ] Verify all section headers display
- [ ] Test headers are visually distinct
- [ ] Confirm section labels (Terrain, Surface, etc.)
- [ ] Validate headers don't get cut off
- [ ] Test header styling consistent

### 12.8 Input Field Validation
- [ ] Test numeric fields reject non-numeric input
- [ ] Verify text fields accept all valid characters
- [ ] Confirm input focus/blur behavior correct
- [ ] Test cursor positioning in text fields
- [ ] Validate input field width adequate

### 12.9 Button State Management
- [ ] Test buttons change state (enabled/disabled)
- [ ] Verify button colors indicate state
- [ ] Confirm disabled buttons don't respond to clicks
- [ ] Test button hover effects display
- [ ] Validate click animation/feedback

### 12.10 Dialog & Modal Behavior
- [ ] Test "Done" button saves changes
- [ ] Verify "Cancel" button discards changes
- [ ] Test ESC key closes modal appropriately

### 12.11 Edge Case: Extreme Values
- [x] ✅ Set scale to Huge with high erosion
- [x] ✅ Test with sea level at max/min
- [x] 😐 Test with lava level at max/min: 
> lava above world height eats bedrock wtf
- [x] ✅ Verify extremely small island size still works
- [x] ❌ Test zero coverage cave biomes
> All noise weights at zero and caves are still spawning (regression)
- [x] ✅ Confirm negative seed handling
- [x] 😐 Test maximum numeric precision preserved
> Only known issue with high gain / lacunarity encountered
- [x] ✅ Check bedrock is solid / complete

### 12.12 Edge Case: Special Seed Values
- [x] ✅ Test seed value 0
- [x] ✅ Verify string seeds work
- [x] ✅ Verify large seed values (max long)
- [x] ✅ Test negative seed values
- [x] ✅ Test seed randomization produces variety

### 12.13 Structure validation
- [x] ✅ Each variety of villages spawns, and appears to spawn sensibly
- [x] ✅ Ocean Monuments spawn sensibly, on the sea floor, with no extra water flaoting in the sky above
- [x] ✅ Trail ruins spawn sensibly
- [x] ✅ Trial chambers spawn sensibly
- [x] ✅ Strongholds spawn sensibly
- [x] ✅ Mineshafts generate
- [x] ✅ Jungle temples spawn
- [x] ✅ Woodland mansions spawn

### 12.14 Cross dimensional testing
- [x] ✅ Validate the nether isn't full of overworld nonsense by spawning in and flying ~5-10k. check for floating rivers.
- [x] ✅ Validate the end isn't full of overworld nonsense by spawning in and flying ~5-10k. check for floating rivers.
- [x] ✅ Validate biomes / noise gen isnt touched or otherwise cooked in both.

### Mobs
- [x] ✅ Mobs spawn everywhere expected
- [x] ✅ Spawner small dungeons generate