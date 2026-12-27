# KSA modding notes

Everything here comes out of the shipped assemblies of **KSA build 2026.9.10.5438**, read with
`tools/apidump`, or out of the StarMap sources, and was rechecked against **2026.9.22.5482**,
**2026.10.7.5541**, **2026.10.10.5554**, **2026.10.13.5602**, **2026.10.19.5638**, **2026.10.25.5707**, **2026.11.10.5801**, **2026.11.16.5901**, **2026.11.25.5949**, **2026.12.7.6067** and **2026.12.16.6121** wherever each changed a type this mod uses. KSA is pre-release and unofficially moddable:
none of this is documented by RocketWerkz, and **it will drift between game builds**. Re-run
the dumper rather than trusting this file after an update.

## The stack

| Thing | Value |
| --- | --- |
| Language / runtime | C#, **.NET 10** (the game ships `mscordaccore_..._10.0.*`) |
| Engine | **Brutal** — RocketWerkz's in-house engine (Vulkan renderer, FMOD audio, GLFW windowing) |
| Physics | **BepuPhysics v2** |
| Game assembly | `KSA.dll` (~1100 public types in the `KSA` namespace) |
| UI | Dear ImGui via `Brutal.ImGui.dll`, namespace `Brutal.ImGuiApi` |
| Maths | `Brutal.Numerics` — `double3`, `float3`, `float4`, `doubleQuat`, System.Numerics-style statics |
| Code mod loader | **StarMap** (community) — <https://github.com/StarMapLoader/StarMap> |
| Patching | Harmony (`Lib.Harmony` 2.4.3), shipped in StarMap's folder |
| Compiled against | `StarMap.API` 0.5.3 and `Lib.Harmony` 2.4.3 from NuGet, byte for byte StarMap 0.5.3's copies |

There is **no official code-modding API**. Part/asset mods are the supported path (XML + GLB +
DDS); everything else goes through StarMap.

## StarMap

Mods live in `Documents/My Games/Kitten Space Agency/mods/<ModName>/` or
`<install>/Content/<ModName>/`. The game must be launched via `StarMap.exe`, not `KSA.exe`.

`mod.toml` beside the DLL:

```toml
name = "FastAndPurrious"

[StarMap]
EntryAssembly = "KSACars"     # StarMap loads "<EntryAssembly>.dll"
```

StarMap loads that assembly and instantiates **the first type carrying `[StarMapMod]`** — the
class name is irrelevant. It then dispatches to attributed methods. Signatures are validated,
and a mismatch means the hook is silently skipped:

| Attribute | Required signature | When |
| --- | --- | --- |
| `[StarMapImmediateLoad]` | `void M(KSA.Mod mod)` | as this mod finishes loading |
| `[StarMapBeforeMain]` | `void M()` | before the game's main |
| `[StarMapAllModsLoaded]` | `void M()` | after every mod has loaded — do Harmony patching here |
| `[StarMapAfterOnFrame]` | `void M(double currentPlayerTime, double dtPlayer)` | postfix on `OnFrame`, **the per-frame tick** |
| `[StarMapBeforeGui]` / `[StarMapAfterGui]` | `void M(double dt)` | around ImGui rendering |
| `[StarMapUnload]` | `void M()` | teardown |

Mods are loaded into separate `AssemblyLoadContext`s, so dependencies do not collide.

`Console.WriteLine` reaches the KSA console.

**A profile of its own: `-InstancePath <folder>`.** StarMap reads it, or `STARMAP_INSTANCE_PATH`, and
patches `Constants.DocumentsFolderPath` to answer that folder, so KSA reads its mods, saves, vehicles,
settings and logs from there. That is how Borea runs an instance, and how two copies of the game run on
one machine at once, each with its own log and the mod's own bridge (`tools/two-games.sh`). The folder
needs a `manifest.toml` and a `mods` folder; KSA lists the saves when it starts, so a save copied in
afterwards is not found until it is restarted. Two copies at a player's settings fill a 12 GB card, and
one then draws a frame every few seconds.

### Porting to a different loader

The bound surface is small — six attributes and a `KSA.Mod` parameter, all in one entry class, so
a different loader is a new entry point calling the same methods rather than a rewrite. What does
not port automatically is **when the hooks fire**, and that is load-bearing:

| Requirement | Why |
| --- | --- |
| A hook **between the gizmo reset and the render** | `GizmosRenderer.ResetInstances()` runs near the top of `OnFrame`. Anything submitted outside that window is cleared before it is drawn. `[StarMapAfterGui]` sits there; a hook that only fires after the render draws nothing at all. |
| A hook that can run **on the main thread mid-frame** | Destroying a vehicle mutates a list KSA's solver jobs enumerate on workers, so a mod destroying one has to join the solver jobs first, from somewhere the scheduler can be joined. |
| Simulated, not player, time available | Anything a mod steps itself steps on `Universe.GetLastSimStep()`. A loader that only offers a wall-clock delta is not sufficient. |

The first is the dangerous one: a loader without a pre-render hook leaves the mod **compiling,
loading and silently drawing nothing**, with no error anywhere. The fallback there is
Harmony-patching `Program.OnDrawUiViewports` directly, which is what StarMap does for the mod.

**Only the code half needs a loader.** `mod.toml`'s `assets` array, the part XML, meshes and
textures are KSA's own content system: without any loader the part still appears in the editor and
renders, it simply does nothing. A package manager — a CKAN equivalent — sits above all of this
and distributes the archive; it neither loads code nor changes any of the above.

## Key types

### Entry points into world state — `KSA.Program : App`

All static:

```csharp
public static Vehicle? ControlledVehicle { get; set; }     // the vessel the player flies
public static ReadOnlySpan<Vehicle> VehiclesInFrame { get; }  // every loaded vehicle
public static GizmosRenderer GizmosRenderer;              // field; debug line/sphere drawing
public static IGameViewport MainViewport { get; }
public static Camera GetMainCamera();
public static Program Instance { get; }
```

### `KSA.Vehicle : Astronomical` — a vessel

```csharp
double3 GetPositionEcl();  double3 GetVelocityEcl();      // ecliptic, inertial, metres
double3 GetVelocityCce();  double3 GetVelocityCci();      // other frames
IParentBody Parent { get; }                               // body it is bound to
PartTree Parts { get; set; }
float TotalMass { get; }  double MeanRadius { get; }
bool IsDisposed { get; private set; }                     // check before touching a stored ref
string Id { get; }                                        // via IObjectId
doubleQuat Body2Cce { get; set; }
Span<Vehicle> NearbyVehicles { get; }                     // same physics bubble only
static Vehicle CreateVehicle(CelestialSystem, VehicleTemplate, IParentBody, string id);
Vehicle? Split(Part.Connector, double impulse, out PoseChange, string? id = null);
void Teleport(Orbit, doubleQuat?, double3?);
```

### Viewports — an interface and a registry, not a list

**`KSA.Viewport` no longer exists.** As of 2026.9.4.5400 it is split three ways, and a mod binds to
the interfaces rather than to a class:

```csharp
interface IViewport      // Id, ShaderSlot, Type, State, Visible, Mode, Size, Position, GetCamera()
interface IGameViewport : IViewport   // BaseCamera, MapCamera, the five controllers,
                                      //   GetActiveController(), SetCameraMode(), NextCameraMode()
abstract class ViewportBase : IViewport
class GameViewport : ViewportBase, IGameViewport
class PartThumbnailViewport : ViewportBase          // not an IGameViewport
```

`Program.MainViewport` is an `IGameViewport`. What replaced the rest:

| Was | Now |
| --- | --- |
| `Program.Viewports` (a `List<Viewport>`) | `ViewportRegistry.Views` / `.GameViews`, both `ReadOnlySpan` |
| `Viewport.Index` | `IViewport.Id` (a `ViewportId`), and `ShaderSlot` for the render path |
| `Viewport.IsOffscreen` | gone — the thumbnail viewport is simply not an `IGameViewport` |
| `EViewportLightMode` | `ViewportLightMode` |
| `Viewport.FixedController` (public **field**) | `IGameViewport.FixedController`, **get-only** |

That last one is the one that bites: installing a custom `FixedController` was ordinary field
assignment and is now impossible through the public surface. `GameViewport.FixedController` is an
auto-property with a `protected` setter, so the backing field is the only way in, by reflection —
and a mod writing it should check the write took and fall back rather than assume it worked.

Secondary viewports are also **leased** now rather than simply existing:
`ViewportRegistry.TryOpenSecondaryViewport` / `TryClaimSecondaryViewport(IViewportOwner)` hand one
out, `ReleaseSecondaryViewport` gives it back, and `AvailableSecondaryCount` says how many are free.

### `KSA.Universe` — statics

```csharp
static CelestialSystem? CurrentSystem { get; private set; }
static void DestroyVehicle(Vehicle, CrewDisposition = EndMission);
static void DestroyVehicleFromEvent(Vehicle, VehicleDestructionEvent);   // how you kill something; KSA adds its own explosion
static UniverseTime GetElapsedTime();
```

`UniverseTime` is the engine's clock type — an `Int128` of **nanoseconds**, not a `double` of
seconds, so `Seconds()` is a conversion rather than a field read. It has no NaN and no infinity:
`new UniverseTime(double.NaN)` **throws**, and arithmetic saturates at `MinValue`/`MaxValue`
instead of overflowing. Anything carrying a "no time yet" sentinel needs its own flag.

`VehicleDestructionEvent { VehicleDestructionCause Cause; float PeakGLoad; float PeakDynamicPressure; }`
with `Cause ∈ { GroundImpact, OceanImpact, Collision, ExcessiveGForce, AerodynamicForces, HydrodynamicForces }`.

There is **no partial-damage API** — destruction is binary.

### Spawning a vehicle at runtime

`Vehicle.CreateVehicle(...)` alone is **not enough** — it constructs the object but does not put
it in the world. The vehicle registers into `CurrentSystem.All` (so it shows up in enumerations)
yet stays at the frame origin, never moves, and is invisible. Copy what `Vehicle.Split` does:

```csharp
Orbit orbit  = Orbit.CreateFromStateCci(parent, Universe.GetElapsedTime(), posCci, velCci, colour);
Vehicle v    = Vehicle.CreateVehicle(system, body2Cce, bodyRates, parent, id, rootPart, orbit);
parent.Children.Add(v);        // orbiter tree -- without this UpdatePerFrameData never runs
v.AddToBubble(platform.PhysicsBubble);   // physics bubble -- without this it is never simulated
v.UpdatePerFrameData();        // optional: populate the cache now instead of next frame
```

Why the first matters: `CelestialSystem.UpdatePerFrameData()` walks `_all.OfType<IParentBody>()`
and calls `UpdatePerFrameDataTree()` on each **non-orbiter**, i.e. it descends the parent→children
tree. A vehicle that is not in `parent.Children` is never visited, so `Vehicle.UpdatePerFrameData`
never runs, and `GetPositionEcl()` keeps returning its default `_positionEcl` of zero. The symptom
is a vehicle apparently sitting at the solar system barycentre.

`IParentBody.Mu` is a plain property — no need to hunt for the gravitational parameter.

**The world's speed goes through two public methods, and only two.** `Universe.SetSimulationSpeed(double, bool)`
and `Universe.SetSimulationSpeed(SimSpeed)` each assign the speed outright: the warp keys, auto-warp, the escape
menu, the settings and save windows, which pause the world every frame they are open, and the vehicle editor
all go through one or the other, and a reset on load writes the field itself. `Ksa/WarpHook.cs` prefixes both.
The universe time is `Universe.GetElapsedSeconds()`, and a save brings it back as it was. **A world runs
slower than its speed when the physics cannot keep up**: each frame's step is the frame, capped at
`1 / minTargetFrameRate`, times the speed times `_achievedSpeedFraction`, which `ApplyVehicleSolvers` drops below
1 whenever the vehicle solver took more than 0.9 of a frame; asking for more speed then gets nothing more. **KSA limits its frames
only with vsync off** (`display.fpslimit`); with it on, the limit is the monitor's refresh.

**A part's template by its Id is `ModLibrary.Get<PartTemplate>(id)`, never `TryGet`.** `TryGet<T>` has a
branch for most of what the library keeps and none for a part template, so it answers false for every
part there is. `Get` has the branch, and throws a `NullReferenceException` for an Id it has not loaded.

### Spawning a kitten on EVA, with a velocity of your choosing

A kitten outside a craft is a `KittenEva`, a `Vehicle` subclass, and the game flies it like any
other: gravity, drag, tumbling on landing and getting back up, all without the mod touching it
again. `EVADoor.CreateKittenEva` is private and spawns at the door with the craft's own velocity,
but everything it calls is public, so a mod can build one anywhere, moving any way:

```csharp
using ShapesUnlock shapes = ConstraintSim.UnlockShapesBlocking();   // see Ksa/CraftSpawner.cs
Orbit orbit = Orbit.CreateFromStateCci(parent, Universe.GetElapsedTime(), posCci, velCci, colour);
KittenEva eva = new(system, roster.Character, body2Cce, bodyRates, parent, roster.Name, backpack, orbit);
craft.RemoveCrew(seat.AssignedKittenHash);                 // after the constructor, so a throw
roster.TransferToVehicle(KittenRosterEntryData.EvaAssignmentId);   // leaves the kitten seated
parent.Children.Add(eva);
eva.UpdateAfterPartTreeModification();
eva.UpdatePerFrameData();
```

- **Pass the orbit to the constructor; do not `Teleport`.** `Vehicle.Teleport` recomputes the whole
  trajectory and, if that fails, logs an error and drops the new orbit without applying it — which a
  state already intersecting the ground can do.
- **The vehicle Id must be the roster name.** The game links a kitten on EVA to its roster entry
  only through that (`KittenRosterWindow`, `Vehicle.KillCrew`, `CrewPortraitPanel`, `Dispose`), and
  a second vehicle with the same Id is refused by `LookupCollection.Register` and left half-built.
- **The backpack** is the `KittenBackPackPart` template: `ModLibrary.Get<PartTemplate>` (the
  `AllParts` list `EVADoor` uses is internal), `new Part(id, template)`, `CreateOwnTree()`,
  `ReinitializeDerivedValues()`, then `ResourceGroupList.CalculateStages(reconfigureTankContents:
  true)` in place of the internal `RecreateResourceManagers`, then `RefillConsumables()`.
- **Nothing moves the camera or the controls.** `EVADoor.SpawnEva` does that itself afterwards
  (`camera.SetFollow`, `Program.ControlledVehicle = eva`). It also multiplies the kitten's orbit
  distance by the craft's radius over the kitten's, which from a large craft leaves the view
  kilometres off; keep the kitten's own `OrbitView.DistancePower` instead.
- **A kitten dies at 125 g**, filtered over `radius / 200` seconds: `EffectiveMaxGLoad` is 50 g for
  anything under 5 m, times 2.5 for a kitten (`PhysicsBubble.DetectStructuralFailure`). **And at
  20 m/s of fall stopped in one step**, since 2026.10.13.5602: on the ground or the sea,
  `DetectKittenImpact` compares its downward speed over the ground with the step before's. It is then
  marked KIA and kept on the roster's LOST tab. `PartFailure` ignores kittens entirely.

### Per-frame buffers are not readable from a StarMap hook

`Program.VehiclesInFrame` reads back **empty** from `[StarMapAfterOnFrame]`. It is a `FrameSpan`
refilled by `RefreshVehiclesInFrame()` at a point in the tick that does not line up with a Harmony
postfix on `OnFrame`. Enumerate `Universe.CurrentSystem.All` and filter to `Vehicle` instead —
that collection is authoritative and always valid.

Gizmo submission from the same hook does not work either. KSA's whole frame runs inside `OnFrame`:
`GizmosRenderer.ResetInstances()` near the top, then the UI, then the render. A postfix on
`OnFrame` therefore lands *after* the render, and what it submits is cleared by the next frame's
reset before it is ever drawn. `[StarMapAfterGui]` is a postfix on `OnDrawUiViewports`, which sits
between the reset and the render, and is the hook to submit from.

### Reference frames

Suffixes on positions and velocities mean the frame:

| Suffix | Meaning |
| --- | --- |
| `Ecl` | ecliptic, inertial, metres — the common frame, use this for cross-vehicle maths |
| `Cce` / `Cci` / `Ccf` | centred on the current celestial body (equatorial / inertial / fixed) |
| `Bub` / `Phys` | physics-bubble local, used by the Bepu step |
| `Asmb` / `Body` | vehicle assembly and body frames |
| `Ego` | **camera-relative render frame** |

**Near a body the physics is stepped in `Ccf`, with the turning frame's accelerations put in.** A bubble
within the body's physics radius is `BubbleFrame.Ccf`, and `PhysicsStates.ComputeDerivatives` adds
`-w x (w x r)` to every craft in it and `-2 w x v` to one with no contact; a craft with any contact has
the first turned along its own radius, so nothing standing on the ground slides. So a craft held up off
the ground and nothing else is thrown towards the equator, 1.7 cm/s2 at 45 degrees on Earth, which is
what `Hover.Hold` takes out.

`Ego` is a **pure translation** of `Ecl` — `Camera.EclToEgo(p)` is literally `p - camera.PositionEcl`,
with no rotation. That means you can do all your maths in `Ecl` and convert once at draw time.

Absolute `Ecl` coordinates run to ~1e11 m; `double` still resolves ~20 µm there, so differencing
two world positions is safe.

#### Ecl is absolute

Near Earth, ecliptic **position** sweeps past at ~29.8 km/s and ecliptic **velocity** is dominated
by that same solar orbit. Anything that treats an Ecl value as local is wrong, and the failures
look nothing alike:

| Mistake | What it looks like |
| --- | --- |
| `VelocityEcl` used as airspeed and as a heading | Drag sees Mach 87 and the seeker compares line-of-sight against Earth's orbital vector, so a missile flies 84 km in a straight line, drag-limited to ~1.1 km/s, with seeker lock broken instantly |
| Distance and speed measured against the absolute frame | Telemetry reads "flew 650 km, speed 29 km/s" |
| An Ecl position captured during the frame update differenced against one re-read at draw time | The two are one frame apart, and 29800/60 = 497 m, so the whole gizmo overlay draws ~500 m from the craft |

Rules that follow:

- **Relative quantities are safe.** `targetVel - missileVel` is frame-independent; use those freely.
- **Absolute velocity is never a heading or an airspeed.** Subtract a local frame velocity first —
  the platform's is the natural choice, since it carries the body's orbital *and* rotational motion.
- **Never difference Ecl positions captured at different instants.** Capture one reference at the
  same moment as everything else and difference against that.

#### Drawing gizmos on a craft

Use `camera.GetPositionEgo(vehicle)` as an anchor and add Ecl offsets to it. Do **not** use
`camera.EclToEgo(vehicle.GetPositionEcl())` as an anchor for geometry captured at another time.

Part-relative geometry goes through the part's own transform rather than being rebuilt from a
boresight and an arbitrary perpendicular — the latter gives a correctly-sized ring at a random
rotation:

```csharp
double4x4 asmb2Ego = platform.GetMatrixAsmb2Ego(anchorEgo);
double3 vehicleAsmb = part.PositionVehicleAsmbOffset(localOffset);
double3 ego         = vehicleAsmb.Transform(asmb2Ego);
```

Compiling against `Vehicle`'s transform/mass signatures needs a reference to `BepuUtilities.dll`
(for `Symmetric3x3`).

### Drawing — `KSA.GizmosRenderer`

```csharp
void DrawSphere(double3 positionEgo, float radiusMetres, float4 colour);
void DrawLine(double3 startEgo, double3 endEgo, float4 colour);
```

Reachable as `Program.GizmosRenderer`. This is the cheapest way to render anything custom —
no asset pipeline, no shaders.

### Particle effects — authored emitters, fired by Id

Emitters are **assets**, declared in XML exactly like meshes and materials, and Core's
`Content/Core/ParticleEmitterAssets.xml` is the only documentation the format has. Copy from it.
`<SpawnMode>Burst</SpawnMode>` is an explosion; `<ParticleEmitters>` nests, so one Id can fire
several emitters together.

```csharp
Program.Instance.ParticleSystem.GetAndInitializeEmitters(id, out var handles);   // ModLibrary.Get
foreach (var h in handles) { var e = h.TryGet(); ...; body.AddEmitter(h); }
```

`GetAndInitializeEmitters` resolves through `ModLibrary`, so **a mod's own emitter Id works as well
as Core's** — no editing Core, no borrowing its assets.

Worth knowing:

- **Host it on a `Celestial`, not on a vehicle,** for anything in mid-air. `Vehicle.AddEmitter` and
  `Celestial.AddEmitter` are both public, and the obvious host for a warhead — the target — is the
  thing about to be destroyed. `Celestial.TrySpawnGroundImpact` is the engine's own worked example
  of placing an emitter at a point with no vehicle.
- **With `BubbleFrame.Ccf` the position is `Origin.PositionBub` and `LocalOffset` is ignored** —
  the engine sets `GpuLocalOffset` to identity on that branch and builds the model matrix from the
  origin alone. Setting a transform there looks like it worked and does nothing. Convert Ecl to
  that frame with `(pointEcl - body.GetPositionEcl()).Transform(body.GetCce2Ccf())`.
- **Colour is HDR.** Core's `ThrusterSparks` runs at `(15, 11, 6)`. Values at or below 1 read as
  flat paint; the bloom is what makes a fireball look like one.
- **`Renderer` decides whether smoke reads as smoke.** `SimpleColor` draws each particle as a solid
  mesh, so a cloud of them is a heap of balls whatever the colour. `Volumetric` with a low
  `<Opacity>` (Core's own uses 0.05) accumulates instead — individual particles stop being visible
  and what is left is the density where they overlap.
- **Nest child emitters inline, not by Id.** Core's `Debug_SphericalBurst` composes with
  `<ParticleEmitters Id="Billboard"/>`, but that form from a mod throws *"Invalid renderer type"* —
  the hardcoded message `ParticleSystem` uses when an emitter in the tree has no renderer, i.e. the
  by-Id child does not resolve back to its definition. Inline `<ParticleEmitters>` blocks are the
  form every emitter Core uses in play, and they work.
- **Nothing gates a renderer but `GameSettings.Graphics.Particles`**, and that stops the whole
  system: an emitter resolves, acquires and registers and still draws nothing while it is off.
- **`Billboard` is the soft renderer for a sprite.** It is an alpha-blended camera-facing quad
  (`BillboardParticleFrag`, `BlendColorAlpha`, no cull) sampling a `<MaterialId>`. With a
  soft-edged sprite a cloud of them cannot read as a ball, however many overlap. Use
  `<Mesh Id="Plane"/>`, and `ParticleColor`'s W is its alpha.
- **`Density` is buoyancy, and a stage without one falls at full local gravity** — about 20 m in
  two seconds. It is an attribute on the `<ParticleEmitter>` or `<ParticleEmitters>` element, and
  `ParticleEmitter.ApplyAtmosphereResponse` scales gravity by `1 - airDensity / Density`, clamped
  to ±1: matching the air floats, lighter rises, and Core's metal debris says 7800. **Below 100 Pa
  it counts no air**, so in vacuum every stage falls at full gravity whatever it says. `Drag`
  beside it decays velocity as `exp(-Drag x dt)`, scaled by air density over 1.225
  (`SimpleMovement.comp`).
- **The pool is finite and shared.** `EmitterPool.Get` returns false when not enough emitters are
  free, so a salvo can starve it. Handle the false — an effect is decoration.

`SimpleColor` needs no `MaterialId`; `Pbr` does, and that would be a Core asset Id to keep in step.

### Placing a craft on the ground — `Vehicle.TeleportToLocation`

`TeleportToLocation(Celestial, latDeg, lonDeg)` is public and is how the game moves a vessel. It
builds the kinematic state from the craft's own bounding box and queues it through
`InputEvents.TeleportInputBuffer`, so the hull arrives upright and resting on the terrain. Writing
a position instead puts the craft's *origin* at the point and leaves the rest wherever that falls.

Because it is a buffered engine event that rebuilds the vehicle's orbit and velocity, it is a
once-per-action call. Do not drive it per frame to make a craft follow the cursor.

**Over the sea it sets the craft on the seabed**, not the surface: the terrain it rests the hull on
is the sea floor. A buoyant craft then rises through the water — a 134 m hull set down 4.3 km deep
climbed at 17.5 m/s for four minutes, which from above reads as a ship sinking. Where the sea is
shallow it stands on the bottom instead. **Survey before placing**: `Celestial.GetDirCcfFromLatLon`
plus `GetTerrainHeightFromDirCcf(dir, accurate: true)` against the ocean reference's `Level` gives
the depth anywhere without putting anything there, and the bridge's `ground` command is exactly
that. And **setting a grounded craft down again and again can destroy it**: four teleports of a
ship that had run aground, one after another along a coast, and it did not survive them.

**It silently stands the craft on a pad** — `GetInitialKinematicStateForLocation` calls a private
`GetLaunchPadHeightAtDirCcf`, which walks `Celestial.BodyTemplate.Locations` for a
`LandmarkReference { IsLaunchPad: true }` and adds that landmark's static object's
`GroundOffset + SurfaceHeight` within its `FootprintRadius`. The numbers are declared data rather
than constants — Core's `CoreLaunchPadA_Prefab_LaunchPadA` is 0.2 m + 1.5537 m over a 108.3 m
circle — and `LocationReference.GetStaticObject()` is public, so anything drawing a preview marker
can read the same figures instead of copying them.

**It faces the craft east.** `GetInitialKinematicStateForLocation` builds the attitude with
`ComputeBody2Cce(radial, south)`, which puts the part's +X straight up, +Y east and +Z north. So a
craft cannot be set down facing another way through this call; to aim a fixed launcher in a given
direction, choose *where* it stands instead.

**Very large craft stop being placeable.** Measured on Luna with one part scaled up, at the same
mass: a 383 km base is set down, stands and is drawn; at 1,160 km it is set down but the camera
never frames it; at 3,480 km it is left 1,723 km above the ground. Also measured: that 383 km part
went NaN at 10¹² kg ("unclassifiable orbital energy: NaN" every step) and was fine at 5×10⁷ kg; and
colliders spanning the whole of it held the world at 0.09x real time, where one small box under
its middle ran at full speed. See [How large a craft the engine will take](#how-large-a-craft-the-engine-will-take).

### Aiming the player's camera — `OrbitView`, not `OrbitController`

Writing `Camera.LocalRotation` does nothing lasting: every viewport runs a controller that rebuilds
its camera each frame. `IGameViewport.SetCameraMode(CameraMode.Fixed)` does hold, and is how a
*secondary* viewport is driven — but on the main one it takes the view off the player and hides the
interface, and `FixedController.OnFrame` divides by zero if the camera is following anything, so
`Unfollow(changeControl: false)` has to come first.

To turn the player's own view, move the orbit angles the controller is already reading. They exist
in two places and **only one is writable**:

| | |
| --- | --- |
| `Camera.Following.OrbitView.Azimuth` / `.Elevation` | the stored angles — **write these**; a mouse drag moves the same fields |
| `OrbitController.Azimuth` / `.Elevation` | an **output**, resprung towards the stored pair every frame (`SpringInterpDriven`, 0.12 s) |

Writing the controller's pair survives one frame and then fights the spring, which on screen is
jitter rather than motion. Read them, though: they are what built the camera basis this frame, so
they are the angles to solve against. Elevation is clamped to ±π/2 by the game and should be
clamped on write too.

The frame the angles are measured in is private (`GetFrame2Ecl`), but it need not be — the
controller builds the camera's basis out of it:

```csharp
horizontal = frameX rotated about frameZ by Azimuth;
right      = normalize(cross(horizontal, frameZ));   // == Camera.GetRightEcl()
forward    = horizontal rotated about right by Elevation;
```

so undoing the elevation about the camera's right recovers the horizontal, and `cross(right,
horizontal)` recovers the frame's vertical. That is everything aiming needs.

### ImGui — `Brutal.ImGuiApi.ImGui`

`ImString` has an implicit conversion from `string`, so plain literals work.

```csharp
bool Begin(ImString name, ref bool pOpen, ImGuiWindowFlags flags = None);
bool Begin(ImString name, ImGuiWindowFlags flags = None);
void Text(ImString);  void TextDisabled(ImString);  void TextColored(in float4 col, ImString);
bool Button(ImString label, in float2? size = null);
bool Checkbox(ImString label, ref bool v);
bool SliderFloat(ImString label, ref float v, float min, float max, ...);
bool SliderInt(ImString label, ref int v, int min, int max, ...);
bool TreeNode(ImString label);  void TreePop();
void ProgressBar(float fraction, in float2? size = null, ImString overlay = default);
void Separator();  void SameLine(float offsetFromStartX = 0, float spacing = -1);  void End();
```

### Your own UI: overlays, fonts, windows and the HUD

Read from the source of the Webcast Telemetry Overlay mod (`elevatorctln/KSA-Public-Telemetry`,
commit `fb4c595`) and checked against the decompiled `Program.cs`. **None of it is built here.**

**Something can still be drawn with the UI hidden.** `Program.OnFrame` runs `OnDrawUiFrame`,
`OnDrawUiViewports` and `OnDrawUiThreadSafe` inside `if (DrawUI)`, then calls `DrawFps()` outside
it, still inside the ImGui frame and before `ImGui.Render()` (Program.cs ~2255–2276). A Harmony
postfix on the private static `Program.DrawFps` therefore runs every frame with F2 on or off, and
can draw on the foreground list. That mod checks `Program.DrawUI` inside the postfix and draws
only when it is false, so nothing is drawn twice. Two catches: `ScreenshotCapture` clears
`DrawUI` too, so whatever is drawn there lands in screenshots; and the method is private, so there
is no signature to pin — if it moves, the patch fails to apply and the feature has to switch off
rather than break.

**Screen overlays** go on `ImGui.GetForegroundDrawList()`, laid out against
`ImGui.GetMainViewport().WorkPos/WorkSize`. To stay clear of KSA's menu bar, look the bar up with
`ImGui.Internal.FindWindowByName("Menu Bar"u8)` and read its `Pos`, `Size` and `WasActive`.

**Custom fonts load at runtime.** KSA's own fonts carry basic Latin only, but a mod can ship a
`.ttf` and add it: `ImGui.GetIO().Fonts.AddFontFromFileTTF(path, sizePixels, &config, default)`,
then `ImGui.PushFont(font, sizePixels)` / `PopFont()`. That mod loads its fonts lazily from its
first draw call, and falls back to the game font if loading fails. An icon font would replace
hand-drawn symbols.

**A window can be one of KSA's own.** Subclass `KSA.ImGuiWindow` and implement `IStaticWindow`.
The `ImGuiWindow` constructor adds any `IStaticWindow` to a static list, and KSA's
`ImGuiWindow.DrawAllStaticWindows` draws every shown one (`OnDrawUi`) with KSA's window chrome.
Override `DrawContent(IViewport)`, and use `SetShown` and `SetWindowTitle`.

**KSA's flight HUD can be hidden and put back.** Call `SetEnabled(false)` on each entry of
`GaugeCanvas.AllCanvases` that is `Enabled` and not `AlwaysEnabled`, keeping the list of what was
switched off so that exactly those can be restored. Re-scan when the count changes, because
canvases are created lazily.

**Vertex colours are editable after a primitive is added.** Record `drawList.VtxBuffer.Count`
before and after `AddConvexPolyFilled`, then rewrite `vertex.col` over that range in
`drawList.VtxBuffer.Span`. That is a gradient across any convex shape, which `AddRectFilledMultiColor`
only gives for rectangles.

## Parts and the module system

Parts are declared in XML under `<install>/Content/Core/*.xml`, paired as
`<Name>Assets.xml` (meshes, textures) and `<Name>GameData.xml` (simulation). Models are GLB;
textures are `.ktx2` (or `.png`, or `.dds`) with a packed **ORM** map — see below.

The simulation model is unusually physical — engines are real combustion chambers and De Laval
nozzles rather than thrust curves:

```xml
<Part Id="CorePropulsionA_Prefab_EngineA2" Modify="Patch" DisplayName="LR91 Sea">
  <EditorTags Modify="Extend"><EditorTag Ref="Engines" /></EditorTags>
  <Diameters Modify="Extend"><Diameter M="1"/></Diameters>
  <InertMasses Modify="Extend">
    <SolidSphereMass><Mass Kg="1500" /><Radius M="0.25" /></SolidSphereMass>
  </InertMasses>
  <Components Modify="Extend">
    <Collider Key="Collider1"><Colliders><Cylinder Key="..." .../></Colliders></Collider>
  </Components>
</Part>
```

**Since 2026.11.10.5801 the content XML is a schema of rows.** Only a direct child of `<Assets>` has
an `Id`; anything inside one names itself with `Key`, and a pointer to another asset is `Ref` (a
`DataReference<T>`, resolved after every mod has loaded and reported in KSA's log when it does not
resolve). Every list is wrapped: `<SubParts>`, `<Connectors>`, `<EditorTags>`, `<Diameters>`,
`<InertMasses>`, `<Components>`. `PartGameData` and `SubPartGameData` are gone: a GameData file
patches the part its Assets file declared, `<Part Id="X" Modify="Patch">` with each list
`Modify="Extend"`. A texture is a `<Texture Id Path Category>` row that a material's `<Diffuse Ref>`
names, a `<MeshAtlas>` needs an `Id`, and a sound's files are `<SoundFile Id Path>` rows it lists by
`Ref`, its channel a `<Channel Ref>`. An old-form element is an error in the log and the field left at
its default: the cars loaded with no subparts, textures or seats. Core's own XML is the reference,
and `tools/validate-parts.py` checks the mod's against it.

Each XML node maps to a C# pair:

- `FooReference : SerializedId, ILibraryData` — the deserialised template, fields typed as
  `RadianReference`, `BoolReference`, `TransformReference`, …
- `Foo : ModuleStateful<...>` — the runtime module, with
  `static void UpdateModules(ref ModuleUpdateContext)`,
  `static void CreateComponents(Part, PartTemplate, PartInstance)` and `CreateStates(...)`.

`KSA.Gimbal` / `KSA.GimbalReference` is the smallest complete example to copy.

**Registering a new module type with the engine's hot-path updater is not solved here.** The
registration lists are internal, so a genuinely new part module needs Harmony patching into
them. Simulating the behaviour from outside the module system avoids all of that, and is what this
repo does: the cars' forces are written from a `Vehicle.PrepareWorker` prefix, and their wheels are
posed from `[StarMapAfterGui]` rather than the frame hook, because a postfix on `OnFrame` lands
*after* the render it was meant to feed. See `docs/FRAMES-AND-EPOCHS.md`.

### A subpart is found at runtime by the Key its part gives it

`Part.SubParts[i].Id` is the `Key` on the `<SubPart>` *inside the `<Part>`'s `<SubParts>`*
(`KSACars_Buggy_WheelFL`), not the template it instances by `Ref` (`KSACars_BuggyWheelFront_SubPart`). A marker matched against the
template's spelling finds nothing, and a body that is never found is simply never moved — the part
loads and draws at its modelled pose, and no log says why.

### A crew seat on a mod's own part

- **An `<IVASeat Key="…">` can sit directly in a part's `<Components>`**, as Core's internal parts do
  (`CoreIVASpaceAGameData.xml`); `IVASeat.CreateComponents` runs for every part and subpart. A crew
  window, the launch menu and a save (`<IVASeatData AssignedKittenName="…" />`) all fill it.
- **Its `PositionAsmb`, `ForwardAxisAsmb` and `UpAxisAsmb` are public fields** in the owning part's
  frame, and the seated kitten is drawn from them every frame, so writing them moves the kitten.
  Up is the direction its head points, forward the way it faces.
- **Seated kittens are only drawn on `Program.ControlledVehicle`** (`Vehicle.UpdateSeatedCrewRenderData`).
- **The model is drawn 0.63 m under the seat point** (`KittenLocomotionTuning.SeatedOffset`), and the
  seated pose rests well above that: a seat point on the surface sinks the kitten to its neck, one
  0.48 m up leaves it hovering, and 0.12 m up looked seated from 50 m away, not checked closer.
- **Boarding needs an `<EVADoor SeatId="…" />`**, the seat's `Key`, in the `<Components>` of a
  `<SubPart Id="…" Modify="Patch">` of the same part. A kitten boards only from within 1 m of that subpart's origin (`KittenEva.CanBoardDoor`), so
  the door belongs on a subpart whose origin a kitten can actually walk up to.
- **Since 2026.10.25.5707 a seated kitten takes a radiation dose**, shielded by
  `RadiationShield.GetTransmission(seat.Parent)`, and can be retired, fall sick or die of it.
  `CrewAssignmentWindow.FillSeats` skips a retired or sick kitten and one past its lifetime dose,
  recruiting five more only when `KittenRoster.EnsureAvailableKitten` finds none free, which does not
  ask about the lifetime dose: a roster whose only free kittens are past it leaves the seat empty.
  A sick crew stops time warp and shortens the next physics step (`Universe.LimitNextStep`), and a
  death goes through `Universe.DestroyVehicle`, not `DestroyVehicleFromEvent`.

### A kitten walks only on static ground, so a craft is boarded by its grab rail

A kitten on EVA is a Bepu capsule (radius 0.35 m, `PartGameData.xml`'s kitten entry) that rests on
part colliders like anything else — but its walk mode needs a contact the engine calls ground, and
`ConstraintSim.IsGroundSurfaceFor` takes a `StaticHandle`: the terrain patch, terrain blocks,
clutter and launch-pad statics. A vehicle's colliders are dynamic, so on a deck a kitten stands, is
airborne as far as locomotion is concerned, cannot walk or jump, and does not ride along. There is
no "standing on a vehicle" frame.

**The supported way onto a craft is its `<Grab>` nodes**, which the capsule's spine already uses: a
part with any becomes one `GrabRail` of at most 64 nodes in declaration order (`KittenEva.cs`),
snapped to from within 1 m, climbed node to node at 1 m/s, held 0.5 m out along each node's
`<Normal>`, and handed off to another part's rail within 1 m at either end. Core's `LadderA` spaces
its nodes 0.25–0.4 m. A rail that ends within 1 m of an `EVADoor` subpart's origin is a full route
from the ground to a seat, and boarding puts the kitten straight into the seat: nothing has to be
walkable.

### Windows are `PartModelGlass`, and an `<Internal>` model is drawn only in IVA

A subpart declared with `<PartModelGlass>` in place of `<PartModel>` goes through
`MeshGlassIndirect.frag`: alpha-blended at a **fixed 0.75 opacity** rising with Fresnel, tinted by
the material's diffuse, **back faces culled**. So a pane is a single-sided quad facing out, seen
from outside and invisible from inside, and the same atlas and material can serve it.

`<Internal>true</Internal>` on a `PartModel` draws it only in the IVA camera (`PartModel.AddInstance`),
so an interior meant to be seen through a window from outside has to be an ordinary model.

### What lets a part start a craft, and what lets one be bolted to

Three separate gates in `VehicleEditor`, none of which fails loudly. A part that trips one is
simply greyed out or skipped, with nothing in any log.

**Starting a craft** — `IsAllowedAsRootPart`, reached from `editor.IsEmpty && !IsAllowedAsRootPart(part)`,
which is what greys a part out when the editor is empty:

```csharp
if (EditorTag.MatchAny(part.EditorTags, _rootPartWhitelist))
{
    if (part.Connectors.Count == 0) return false;
    foreach (var connector in part.Connectors)
        if (IsSet(connector.Flags, 4) || IsSet(connector.Flags, 2))   // FromSurface | ToSurface
            return false;
    return true;
}
return false;
```

So it needs a tag whose `EditorTagDef` carries `RootPartWhitelist` — `Capsules`, `Engines` and
`Interstage` are the built-ins, and a mod's own tag can set it — **and** at least one connector,
**and** not one single `ToSurface` or `FromSurface` connector among them. The last is absolute
and beats the tag: **a radially-attached part can never be a vehicle root.** Choose one.

**Being bolted to** — `HandleSnapping` skips any candidate where
`!faceSnapTargetWhitelist || faceSnapTargetBlacklist`. **The blacklist wins**, so Core's `Radial`
tag (`FaceSnapTargetBlacklist`) silently cancels a whitelisted tag on the same part and nothing
can be mounted on it.

**Two different routes onto a surface**, and the one taken changes the orientation:

| Route | Taken when | Aligns |
| --- | --- | --- |
| `ToSurface` connector | the part has one | the **connector's −X** to the surface normal |
| face snapping | it has none, and no `FaceSnapBlacklist` tag | the **part's −Z** (`alignDirectionPartAsmb ?? (0,0,-1)`) |

A `ToSurface` connector *suppresses* face snapping — `HandleConnectorConnections` runs first and
the loop after it returns early. So dropping the flag does not stop a part attaching, it switches
it to the other route and a different axis: for a hull modelled with +X up, that lays it on its
side. `NoFaceSnapping` (Core's tag, `FaceSnapBlacklist`) is what turns the second route off.

`Diameter` plus a `DiameterFilterlist` tag is what makes a part appear under a given stack size.

### Removing a subpart breaks every save holding that part

**A saved part is paired with its current definition by *position*, and the loop is bounded by
the save while it indexes the definition** — `KSA.PartTree.Deserialize`:

```csharp
for (int i = 0; i < nextNode2.SubPartInstances?.Count; i++)
{
    Part part2 = nextNode.SubParts[i];                     // the definition, as it is now
    PartInstance partInstance2 = nextNode2.SubPartInstances[i];   // the save
```

So the three edits are not symmetric:

| Edit | Result |
| --- | --- |
| **add** a subpart | fine — the loop stops at the save's shorter count, and the new one starts unconfigured |
| **rename** a subpart | fine — `InstanceOf` is written into the save and never read back |
| **remove** a subpart | `IndexOutOfRangeException` on load, **every time**, for every save holding it |

And it is not survivable. `UncompressedSave.Load` runs from `Popup.DrawAll` inside
`OnDrawUiFrame`, and nothing between there and `Program.Main` catches it, so the game does not
refuse the save — it terminates. There is no version field, no name match and no warning; the
same positional pairing means a **reorder** silently applies one subpart's saved state to
another.

**Since 2026.10.19.5638 the craft is skipped rather than the game closed**, by its reading: a
vehicle that throws while it is built is caught in `CelestialSystem.DeserializeSave`
(`CelestialSystem.cs:700-720`), left out of the world and named in a red alert, the save loading
without it. The loop in `PartTree.cs:340` is as it was, so the car is still lost from that save.
**Not seen in game.**

Craft files in the vehicle library are unaffected: they store no `<SubPartRef>` at all.

**So a shipped part's subpart list is append-only.** Before removing one, either accept that
existing saves die, or leave the `<SubPart>` declared as an inert stub to hold the count.
Dropping the surplus entries from saves written before a removal is the fix for a mod still in
development, and a repair that reads the current definitions out of the asset XML needs no record
of what changed.

### A mod's character ends up in nearly every save, and cannot be taken back out

A roster is dressed from every `<Character>` registered, a mod's included — `KittenRosterData`
draws from `ModLibrary.AllCharacters` — so about a quarter of the kittens in any save made while a
mod declaring one was installed wear it. The save records the Id on each `<Kitten>`, and on a
`<Vehicle>` for one out on EVA, and `KittenEva.CreateKittenFromSaveData` resolves it through
`ModLibrary.Get`, which throws on an Id nothing declares — inside the same uncaught load as above.
So removing a character terminates the game on nearly every save, not just ones holding a part.
The repair is to re-dress those kittens in Core's own characters.

### Mods load in manifest order, and Core leads only if the game wrote the manifest

`ModLibrary.LoadAll` loads each mod's asset XML in the order the local `manifest.toml` lists them,
and a `<Character>` resolves Core's `CharacterCore` **while its file loads**
(`CharacterReference.OnDataLoad`). `PrepareManifest` copies the game's `Content/manifest.toml`,
Core first, only when there is no local manifest at all; one that exists without Core gets it
**appended**. A manager that writes a fresh manifest listing only the mods it installed — Borea
0.1.0 does — therefore loads every mod before Core, and a mod declaring a character throws
`CharacterCoreReference is null for 'CharacterCore'` and takes the game down. `mod.toml` has no
dependency or ordering field, so a mod cannot ask to load after Core. A sound's channel and an
exhaust template are resolved later, once every mod has loaded, and survive the reorder.

## Authoring a part with no new art

**Asset Ids resolve in one global library across mods** (`SerializedId` / `ILibraryData`, with
an `_isReference` flag for entries that are pure references). Core loads before user mods, so a
mod's XML can instance Core's subparts and materials by `Ref` — **no mesh atlas, no textures, no
Blender**.

**Confirmed in-game.** A mod's `<SubPart InstanceOf="CoreStructuralA_Subpart_TubeA">` renders
with Core's material, shipping no art at all. That is the right answer for anything that can be
assembled out of Core's kit. `tools/validate-parts.py` checks every reference resolves.

## Shipping your own art

When the part cannot be assembled out of Core's kit, mirror Core's own file exactly:

```xml
<Assets>
  <MeshAtlas Id="MyMod_MeshAtlas" Path="Meshes/MyMod_MeshAtlas.glb" />

  <Texture Id="MyMod_Diffuse" Path="Textures/MyMod_Diffuse.png" Category="Vessel" />
  <Texture Id="MyMod_Normal"  Path="Textures/MyMod_Normal.png"  Category="Vessel" />
  <Texture Id="MyMod_PBR"     Path="Textures/MyMod_PBR.png"     Category="Vessel" />
  <PbrMaterial Id="MyMod_Material">
    <Diffuse Ref="MyMod_Diffuse" />
    <Normal Ref="MyMod_Normal" />
    <AoRoughMetal Ref="MyMod_PBR" />
  </PbrMaterial>

  <SubPart Id="MyMod_Subpart_Thing">
    <Components>
      <PartModel Key="MyMod_Subpart_Thing_Model">
        <Mesh Ref="MyMod_Subpart_Thing" />        <!-- a mesh name inside the atlas -->
        <Material Ref="MyMod_Material" />
      </PartModel>
      <MeshView><Mesh Ref="MyMod_Subpart_Thing_VM" /></MeshView>
    </Components>
  </SubPart>

  <Part Id="MyMod_Prefab_Thing">
    <SubParts>
      <SubPart Key="MyMod_Thing_1" Ref="MyMod_Subpart_Thing" />
    </SubParts>
  </Part>
</Assets>
```

- **`.png` works** for every material slot — no `.ktx2` encoder needed.
  `CharacterAssets.xml` mixes `.ktx2` and `.png` inside a single `<PbrMaterial>`.

### How the atlas loader reads a `.glb`

From `MeshAtlasFileReference.cs`. None of this is documented anywhere, and three of the four are
silent failures.

- **Mesh Ids are a single global namespace**, shared with Core and with every other loaded mod.
  On a collision the loader keeps whoever registered first and **yours simply never loads** — no
  error, no log line. Prefixing every mesh with the mod's own name is not tidiness, it is the
  only thing standing between your turret and someone else's.
- **The Id is the glTF *mesh* name, not the node name.** Renaming the object in Blender without
  renaming its mesh data changes nothing; renaming the mesh data breaks the XML.
- **The node graph is never walked.** The loader takes mesh data and ignores the scene hierarchy,
  so a parent transform, an armature or a nested empty contributes nothing. Geometry has to be
  *baked* into the mesh — that is a requirement, not a style preference.
- **Every mesh in the file is registered**, including helper geometry. The `_` prefix that skips a
  mesh belongs to `KSA.GlbImport`'s bundlers — the authoring tool that writes asset XML from a
  `.glb` — and `MeshAtlasFileReference` does not honour it, so a helper mesh in a shipped atlas
  takes a global Id like any other.

A consequence worth stating separately: because node transforms are not read, **an atlas is a
library of bodies in their own local frames**, and placement lives entirely in the part XML's
`<Transform><Position>`. That is what makes a pose reconstructible outside the game, from
the atlas and the XML alone.
- **`AoRoughMetal` is R=occlusion, G=roughness, B=metalness** (glTF ORM). Core's own
  `Textures/default_pbr.png` is `(255, 180, 0)` and `EmptyAoRoughMetallic.png` is
  `(255, 255, 0)`: unoccluded, rough, non-metal.
- A slot can name a `<Texture Id>` from `DefaultAssets.xml` as readily as one of the mod's own —
  `<Normal Ref="EmptyNormal"/>`.
- **Put the Assets XML at the mod root**, next to `Meshes/` and `Textures/`. Whether relative
  paths resolve against the mod root or the XML's directory is undocumented; at the root the
  two are the same and the question is moot.
- **Bake positions into the mesh** if the part is bespoke — apply transforms, export at
  identity, and place the subpart with no `<Transform>`. Core's meshes are origin-centred
  because they are reusable pieces, which is a different problem.
- **glTF file axes are the game's part axes.** Export with Blender's Y-up conversion *off*, or
  the model arrives with Y and Z swapped.

A mod is a folder with `mod.toml`. The same folder serves as both a content mod and a StarMap
code mod:

```toml
name = "FastAndPurrious"
assets = [ "MyModAssets.xml", "MyModGameData.xml" ]

[StarMap]
EntryAssembly = "KSACars"
```

**Assets XML** — appearance and layout. `<Part>` places `<SubPart>` instances:

```xml
<Part Id="MyMod_Prefab_Thing">
  <SubParts>
    <SubPart Key="MyMod_Base" Ref="CoreStructuralA_Subpart_MountingNodeHalfWA" />
    <SubPart Key="MyMod_Tube1" Ref="CoreStructuralA_Subpart_TubeA">
      <Transform>
        <Position X="0.522" Y="0.26" Z="0" />
        <Rotation Z="3.14159" />          <!-- RADIANS, not degrees -->
        <Scale X="0.5" Y="0.5" Z="0.5" />
      </Transform>
    </SubPart>
  </SubParts>
  <Connectors>
    <Connector Key="_myConnector">
      <Transform><Position X="-0.095" /><Rotation Z="3.14159" /></Transform>
    </Connector>
  </Connectors>
</Part>
```

**GameData XML** — simulation, as a patch of the part the Assets XML declared. Minimal is genuinely
minimal; `CoreStructuralA_Prefab_StrutA` is nothing but an editor tag. Mass and colliders are
optional and derived from geometry if absent.

```xml
<Part Id="MyMod_Prefab_Thing" Modify="Patch" DisplayName="Shown in the editor">
  <EditorTags Modify="Extend">
    <EditorTag Ref="Structural" />
    <EditorTag Ref="Radial" />        <!-- allows surface attachment -->
  </EditorTags>
  <Diameters Modify="Extend"><Diameter M="0.5" /></Diameters>   <!-- 0.5 / 1 / 2 / 3 / 4 -->
  <Connectors Modify="Extend">
    <Connector Key="_myConnector" Modify="Patch"><Flags>ToSurface</Flags></Connector>
  </Connectors>
  <InertMasses Modify="Extend">
    <SolidSphereMass><Mass Kg="185" /><Radius M="0.30" /></SolidSphereMass>
  </InertMasses>
  <Components Modify="Extend">
    <Collider Key="MyCollider">
      <Colliders>
        <Cylinder Key="C1">
          <LocationAsmb X="0.522" Y="0" Z="0" />
          <Collider2Asmb X="0" Y="0" Z="1.5708" />   <!-- cylinders are Y-axis; rotate onto X -->
          <LengthY M="0.854" /><Radius M="0.32" />
        </Cylinder>
      </Colliders>
    </Collider>
  </Components>
</Part>
```

Conventions worth knowing:

- **X is the part's forward axis.** Engine exhausts point down −X.
- **Rotations are radians.** `3.14159` = 180°, `1.5708` = 90°.
- **Colliders**: `Cylinder` is Y-aligned by default, `Collider2Asmb` rotates it. Also `Box`
  (`LengthX/Y/Z`) and `Sphere` (`Radius`).
- **Connector flags**: `ToSurface` / `FromSurface` for surface attachment, `Internal` to hide,
  `Capabilities` for `BulkFluid`, `DecouplerJoint`, etc.
- **EditorTag refs in use**: `Structural`, `Radial`, `Coupling`, `Engines`, `Fuel Tanks`,
  `Booster`, `Capsules`, `Cargo`, `Electrical`, `Interstage`, `Landing`, `Lights`, `Passage`,
  `RCS`, `Hidden`, `NoFaceSnapping`.
- Sub-meshes named `*_VM` are the editor preview ("mesh view") variants.

Measure atlas meshes before laying anything out — glTF stores per-accessor min/max, so bounds
come for free:

```bash
./tools/meshinfo.py "$KSA/Content/Core/Meshes/CoreStructuralA_MeshAtlas.glb" Tube
```

Handy Core subparts: `CoreStructuralA_Subpart_TubeA` (0.854 × 0.101 tube),
`..._MountingNodeHalfWA` / `_1WA` / `_2WA` (mounting discs), `..._Endcap*`, `..._TrussA`,
`CoreFairingA_Subpart_NoseconeBase{Half,1,2,3}MSkinA` (0.5 / 1 / 2 / 3 m nosecone bases, with
`Nosecone{Ballistic,Blunt}{1,2}MSkinA` for the cones themselves). Materials follow
`<Category>_Material`, e.g. `CoreStructuralA_Material`.

**Drawing a mesh at an arbitrary runtime position**: a `StaticMeshRenderable` built over a `<GltfFile>`
asset draws wherever its `Transform` says each time `Draw` is called, and one renderable can be drawn any
number of times a frame with a different transform each time. The transform's rows are the mesh's X, Y and
Z axes and then its origin, camera-relative, and the axes may be scaled each on its own.
The asset managers take a `Core.AssetName`, which is in `Planet.Core.dll`. The draw has to be made from a
postfix on `SuperMeshRenderSystem.ClearBuckets(IViewport)`: anything submitted earlier in the frame is
cleared by that call. The `.glb` needs a material slot, which a part's mesh does not have. Nothing in the
mod draws a `<GltfFile>`; `Ksa/RuntimeMesh.cs` builds the same renderable over a mesh of its own.

**Drawing a mesh made at runtime** (`Ksa/RuntimeMesh.cs`; **one patch seen in game**, lit, textured, smoothly
shaded and casting a shadow, and written over in place; a road's meshes not yet): every static mesh is a
stretch of three buffers owned by `SuperMeshRenderSystem.MeshIndirectSystem`: normals and UVs
(`InterleavedVertex`, 20 bytes) in 10 MB, positions (`float3`) in 5 MB, which is 436,000 vertices for the
whole game, and `int` indices in 10 MB. `AddMesh(AssetName, MeshAsset)` takes room from the end of each,
uploads, and files a `MeshIndirectRef` under the name; nothing ever gives room back, and a buffer that is
full throws from whatever was loading. It stores one `VertexOffset`, taken from the normals' buffer and
used for both, so the two must always have had the same number of vertices put in them. The offsets and
counts in `MeshIndirectRef.Data` are read anew each frame as the draw is written, so a slot reserved once
can be redrawn with fewer triangles by setting `Data.IndexCount`, and its bytes replaced with
`VkUtils.StageAndUploadToBuffer` into `VertexAttribBuffer`, `VertexPosBuffer` and `IndexBuffer` at the
offset times the stride, through a `StagingPool` from `DeviceCtx.CreateStagingPool()`, whose disposal
submits the copies and waits. A `GltfPbrAssetRef` built by hand over that `MeshIndirectRef` and a material,
and added to `GltfSystem` with `TryAdd`, is what a `StaticMeshRenderable` of that name then finds. The
pipelines cull back faces and take anticlockwise as the front, there are no tangents (the shader takes
them from the UVs' screen derivatives, so a triangle needs area in the texture), and the instance's axes
have to be right-handed or every face is turned away. `AssetManager.TryGet` removes what it is asked
for and returns null: use `IsLoaded` and `GetOrLoad`. The free room is `FreeSpace` on the private
`_vertexAllocator`, `_vertexPosAllocator` and `_indexAllocator`. `docs/KSA-API-SURFACE.md` does not record
the `Planet.*` assemblies or members of a generic type, which is most of what this binds to.

**One reserved stretch can hold many meshes, and one mesh many draws.** `MeshPassBucketSystem` files a
draw under the `IMeshDrawStorage` object a renderable was built over, not under a name or a handle, and
reads that object's `IndexCount`, `IndexOffset` and `VertexOffset` as it writes each frame's draw commands.
`MeshIndirectRef` has a public constructor, so one made by hand over any part of a stretch that was
reserved, with no source to free, is drawn as a loaded mesh is; two over the same vertices with different
runs of the indices are two draws of one mesh, each in the material of its own `GltfPbrAssetRef`.
`Ksa/RuntimeMesh.cs` reserves a block with one `AddMesh` and cuts it so. **Every such object that has an
instance in a view is one of that view's 256 draw commands a pass, and every `Draw` one of its 1024
instances**; KSA throws past either from inside its render, which closes the game. A renderable whose
mesh has `IndexCount` 0 still takes a draw command if it is drawn, so one with nothing to draw is not.
`StaticMeshRenderable.Draw` also files a shadow caster about the transform's translation, of the mesh's
`BoundingRadius` times the longest of the transform's axes. Any number of copies can go through one
`StagingPool` and one command buffer, which is one wait for the graphics card for all of them.

**A triangle whose corners all have one texture coordinate is drawn speckled with holes.** Seen in game on
2026.10.13.5602: a flat-coloured quad over a road, every corner at `(0.25, 0.5)`, had asphalt showing
through it a pixel here and there, more of them with distance, and the same half a metre over the road as
2 cm over it, so it is not the road it fights. With the corners spread over the picture the quad is solid.
Why is not read out of the shader; what is known is that every mesh the mod draws needs real coordinates.

`SplineRenderer.AddTube`, called from inside `Universe.UpdateRenderData`, sweeps a lit tube along
camera-relative samples, but its section is a regular polygon of one radius and its normals are radial, so
it cannot make anything flat and thin.

**A collider of a mod's own**: KSA's physics is BepuPhysics, one `Simulation` a physics bubble
(`PhysicsBubble.ConstraintSim.Simulation`), stepped on a worker. A static added to it collides with
nothing unless the narrow phase lets it (`NarrowPhaseCallbacks.AllowContactGeneration`): a vehicle's own
terrain patch and launch pad, terrain blocks, and ground clutter. So a static is added with
`Simulation.Statics.Add`, posed in the bubble's frame (its planet-fixed position less
`Origin.PositionBub`), and its handle written into the private `BubbleClutterStatics._statics` with
infinite mass, and again whenever a pass finds it gone, because clutter's own sync clears that dictionary. Shapes go in a registry all
simulations share, writable only between vehicle steps (`ConstraintSim.UnlockShapes`, from a prefix on
`Universe.ExecuteNextVehicleSolvers`); the statics are synced from prefixes on
`ConstraintSim.DetectCollisions` and `Simulate`, re-posed when the bubble's origin moves, and forgotten on
`TryResetForPool`, which clears them. `Ksa/RoadColliders.cs` is this. A contact with such a static counts
as terrain contact (`ConstraintSim.IsGroundSurfaceFor`), so a craft resting on one is landed, and is
reported to clutter as a hit, which infinite mass never lets displace or destroy it.
**Seen in game on 2026.10.10.5554**: a 12 m box put under a parked F2004 with its top half a metre up
lifted the car onto it by its hull, where it came to rest as landed, and taking the box away set the car
back on the ground; a box half a metre deep with the car inside it pushed the car down instead, the
shorter way out.

**A craft at speed over a triangle mesh is braked by triangles it is nowhere near.** KSA adds a vehicle's
body with `BodyDescription.CreateDynamic(pose, velocity, inertia, shape, activity)`, and a bare shape
converts to a `CollidableDescription` whose speculative margin has no upper bound, so the engine sets it
each step to how far the body moves in the step: 0.4 m at 25 m/s, 1.7 m at 100. Every triangle within
that of a hull's box gets a contact, and for one lying wholly ahead of the box's front face the axis of
least overlap is along the car, not up. Its constraint lets the box close on that triangle no faster than
the gap over the step, so a box 14 cm clear of the road has its speed cut to that in one step: 10 to 15 m/s
off 25, 44 off 60, with a pitch nose down because the push is at the road and under the centre of mass. A
contact that is real, the box resting on or in the mesh, is corrected by the engine's mesh reduction and
costs nothing but its friction. A static has no margin of its own (`StaticDescription` carries only a
shape, a pose and a continuity), so the cure is on the body: `Simulation.Bodies[handle].Collidable
.MaximumSpeculativeMargin`, which `BoundingBoxBatcher` clamps the step's margin to, written before
`Simulation.PredictBoundingBoxes`, which `ConstraintSim.DetectCollisions` calls first. `Ksa/RoadColliders.cs`
writes it from its prefix there for every car in `Buggies.HullMargins`: 5 cm and what the car closes on
the road with while a wheel is on a road, and the engine's own otherwise, because what stops a hull
falling fast through a one-sided triangle is that margin. `tools/bepurig` is this in the engine alone: a
box flown along a circuit's road, 33 such contacts in the 2 km of `Z Vertical` at 25 m/s and none with
the margin held. **Seen in game on 2026.10.10.5554**: the F2004 lost 10 m/s in a step two or three times
a lap of that circuit, each logged as the engine's change and not the drive's, and none with the margin
held, on it or on three other circuits it had been thrown on.

**A road's collider is a triangle mesh, not boxes**: KSA's simulations are made with BepuPhysics' default
collision tasks, which pair a `Mesh` with a vehicle's `Compound` or `BigCompound`, a kitten and displaced
clutter. A `Mesh` is built as KSA builds a parachute's terrain (`ChuteBepuClothState.BuildTerrainMesh`):
`BufferPool.Take<Triangle>` and `new Mesh(buffer, Vector3.One, pool)`, which builds its tree in that pool.
The pool is the mod's own, so the building is done when the road is laid and not in the unlock window, and
`Shapes.Add` there only copies the struct in. `Shapes.RemoveAndDispose(index, pool)` gives the slot back to
the registry and the triangles and tree to that pool; the slot is given out again by the next `Add`, so a
shape is only removed once no simulation has a static of it, which each simulation counts. `UnlockShapes`
succeeds only while no vehicle update is running, and the collision passes run only inside one, so in the
window that count is not moving.
**A triangle is solid from one side**, the side `(C - A) x (B - A)` points to: a box dropped on the other
side falls through. Inside one mesh Bepu smooths a contact at an edge two triangles share
(`MeshReduction`); between two meshes it does not, and a box sliding at 35 m/s off one closed deck onto
another that shares its end section stops dead there. So `Sim/RoadCollider.cs` makes one mesh of a whole
run of roads, of the triangles it is drawn with. A
mesh has no bounding radius to `ClutterEcotypePhysicalData.ComputeBoundingRadius`, so a parachute's cloth,
which gathers clutter by it, does not drape over a road. All of this was measured in BepuPhysics alone
with KSA's contact settings. **Not seen in game**: a laid road's meshes, a kitten on one, a craft driven
onto one, a craft railed on one, an origin shift, a save loaded, a road laid again.

**Switching ground clutter off under something**: grass, shrubs, trees and rocks are ecotypes of one
system. Each is laid on a grid over the six faces of a cube round the body (`CubeCellGrid.DirectionToQscUv`),
`ceil(quarter circumference / (16 x ObjectSeparation))` cells to a face, 16 by 16 slots to a cell and one
instance a slot. `Generate.comp` puts the instance at the slot's middle plus a hash of the cell and slot,
up to a slot either way, **with the slot's row running against the face's V**; `Sim/ClutterGrid.cs` is that
arithmetic. `GroundClutterPlacementData` keeps 256 bits a cell, a cleared bit being an instance neither
drawn nor collided with: write a cell's mask with `ExcludeCell` and call
`GroundClutterRenderer.QueueExclusionUpload`, and cells already generated change on the next frame. The
masks are written into the save (`ClutterEcotypeSaveData`). Seen in game on grass, shrubs and trees; a cell
over a cube face's edge is not handled.

## Character attachments

Nothing in this mod ships one. These are the engine's rules, and they cost an
afternoon each to find.

### A character attachment is authored in centimetres, a part in metres
 The kitten is drawn
through `CharacterAvatar.Core.Scale = 0.01`, and `GetBoneTransform` returns a bone matrix that
already carries it — so a mesh exported in metres arrives a hundred times too small. Core's own
attachments measure 80.6 glTF units (helmet) and 48.3 (MMU); a mesh at metre scale renders a
hundredth of that and is buried in the fur: it loads, registers, draws every frame, is
invisible, and puts nothing in any log.

**And the scale must be baked into the vertices.** `StaticMeshRenderable.Draw` writes one instance
transform per asset and never reads the glTF's node transforms — `GltfPbrAssetRef.SceneGraph` is
assigned and never read anywhere in the engine. A scale left on the Blender object is silently
discarded. A generator has to apply the scale to the object and then bake it into the
vertices.

**An attachment's axes are composed in a different order from the body's.** The body gets
`RotX(-90) * RotZ(-90)` applied *after* the scale (`KittenRenderable:106`); an attachment gets
`RotZ(-90) * RotX(-90)` applied *before* the bone matrix (`:354`). So a mesh that is the right
size can still arrive rotated, and the `<Rotation>` in the attachment XML is where that is
corrected.

**Keep an attachment to one mesh with one primitive.** `GltfPbrSystem` aliases the index buffer
across primitives and then disposes it (`:102` against `:112`), so the second primitive frees a
list the first still points at. One mesh is the only shape that is not walking on freed memory.

**Nothing else in that pipeline fails quietly.** A bad material Id, a missing bone, a null material
slot and a failed asset load all throw, and `AssetManager.GetOrLoad` rethrows rather than
swallowing. The only silent no-draws are `Visible == false` and a glTF with no mesh primitives. So
an attachment that is present but unseen is a *geometry* problem — wrong units, wrong winding, or
wrapped around the camera — not a materials or registration one.

## Sound: reachable, and shipped the same way art is

A mod can make a noise, on every axis that matters.

**The API is public and imperative.** `KSA.GameAudio` exposes `PlaySound(SoundEvent, SpatialAudio,
out IChannel?, IAudio? parent, float volume, bool startPaused)` as a static, plus `Register(IAudio)`
so a mod object can be driven by the engine's own `UpdateAudio` pass. `CreateFmodSound` takes a
`SoundFileReference` directly. Underneath is **FMOD**, via `Brutal.Fmod`.

**`SpatialAudio` is in Ego, and carries velocity and pressure.** Its constructor is
`(double3 posEgo, double3 velEgo, double atmosphericPressure)`. So it wants the same frame a mod
draws in, and *needs* the velocity, which makes
Doppler the engine's job rather than the mod's. Pressure is a parameter, so thinning air is
modelled.

**A mod can ship its own audio, by relative path, exactly like a mesh atlas.** `Core/Sounds.xml`
declares `<SoundFile Id="DefaultEngineSoundFile" Path="Sounds/EngineDefault.wav">` alongside `<SpatialSoundData>`,
`<SoundGroup>` and `<SoundBehavior>`, and the files are plain `.wav` and `.ogg` under
`Core/Sounds/`. That is the same shape as `<MeshAtlas Path="Meshes/…">`, which works from a user
mod — so the loader contract is known-good.

**The declarative route is for parts only.** Core hangs engine noise off
`<SoundEvent Ref="DefaultEngineSoundBehavior" Action="On" />` in a part's GameData, driven
by the part's engine module. Anything else — a mod-simulated object, or a car whose engine is the
mod's own — gets nothing from that path, and `GameAudio.PlaySound` is the one to use.

## Explosions — KSA's own, from a point with no vehicle

`ExplosionSystem.SpawnPreset(id, in ExplosionContext)` fires a declared `<Explosion>` with its
flash, sound, volumes and emitters. Core ships `PopSmallExplosion`, `MetalBurst`, `SmallFire` and
`Explosion_Conflagration` in `Content/Core/ExplosionAssets.xml`.

- **Leave `Vehicle` null and set `Anchor`**: a `BubbleOrigin` on a `Celestial`, `BubbleFrame.Ccf`,
  with the body-fixed point as `PositionBub`. With no vehicle the anchor is used as given, and a
  stage whose anchor's parent is not a `Celestial` is dropped.
- **Size is `IntensityJ / 5e10`, clamped to 0.05–100, as its cube root.** A 66 kg warhead is 0.0055
  and goes off at the floor like everything else conventional, so pick the preset for size.
- **`AmbientPressurePa` gates the stages.** Debris has air and vacuum variants split at 500 Pa, and
  `PopSmallExplosion`'s smoke needs 5 kPa. Zero is vacuum.
- **Main thread only**, or the request is dropped with a warning. Above 1200x warp the emitters and
  volumes are skipped, and the flash and the sound still play.
- **A volume needs an atmosphere, clouds and upscaling**, or its `FallbackEmitterId` fires instead.
  The flash takes one of eight point-light slots shared with the engine.
- **`DestroyVehicleFromEvent` and `PartFailureEvent.Apply` spawn their own**, routed by propellant
  mass, so a mod's kill gets an explosion whether or not it asks for one.
- **A missing Id warns in KSA's log, rate-limited, and nowhere else.** Ask
  `ModLibrary.TryGet<ExplosionReference>` at load.

## Particle emitters can follow something that moves

A one-shot emitter pinned to a body-fixed point is the simple case, but the emitter is not limited
to that. `emitter.Context` has `Astronomical`, `Vehicle` **and** `Part` fields, and
`emitter.Origin` is a `BubbleOrigin` carrying `BubFrame`, `PositionBub` **and `VelocityBub`** —
so a continuously-spawning emitter re-anchored each frame is expressible. `SpawnRate`,
`MaximumParticleCount` and `ParticleInfo.Lifespan` are all writable.

**The trap to expect is spacing, not attachment.** A round at 840 m/s covers 14 m per frame at
60 fps, so an emitter spawning once per frame at the round's current position draws a dotted line
of puffs rather than a plume.

`VelocityBub` does **not** smear the spawn and cannot be made to — see the last section of this
file for why. What works is moving the emitter itself: the particles are left behind at the
positions it occupied, and the frame's travel becomes the streak rather than a gap in one. That
costs one pooled emitter per moving thing, so anything numerous is better drawn some other way.

## Threading

`[StarMapAfterOnFrame]` runs on the main thread (Harmony postfix on `Program.OnFrame`), so
gizmo submission and `Universe.DestroyVehicleFromEvent` are safe from there. Vehicle physics
itself runs on worker threads via `VehicleUpdateTask`; do not mutate vehicle state from those.

Never destroy vehicles while iterating `Program.VehiclesInFrame` — copy to a list first.

## The engine destroys a craft in two ways, and one call covers only the first

A hard landing, the ground, the sea, a collision, too much g and too much dynamic pressure are all
raised by `PhysicsBubble.DetectStructuralFailure` as a `VehicleDestructionEvent` and applied by
`Universe.DestroyVehicleFromEvent` (public static), from `ApplyRenderEventsToVehicles` on the main
thread. That spawns the explosion, sheds debris and calls `DestroyVehicle(Kill)`. A Harmony prefix
there returning false is a per-vehicle veto on all of them at once; the event is raised again every
step the vehicle stays in trouble. **Part failure is separate and does not pass through it.** `PartFailure.Detect` compares the contact
pressure accumulated on each part with `Part.CrashTolerancePascals` and raises a `PartFailureEvent`,
whose `Apply` blows the part off; on a one-part craft that is the craft. The tolerance is the
`CrashTolerance` attribute on `<Part>`, in pascals, or derived from the part's mass and collider volume
when it is not given. An Eldorado clipping a rock with a wheel pad at 46 m/s was destroyed this way with
the veto above in place and nothing in either log.

`Ksa/CrashHook.cs` does this for the cars: an Eldorado dropped 180 m
at 50 m/s bounced and settled on its wheels, level and driveable.

## How large a craft the engine will take

One part scaled from 12 km to 3,480 km, set down on Luna with `TeleportToLocation`:

| Base length | Mass | Result |
| --- | --- | --- |
| 12–383 km | 5×10⁷ kg | set down, stands, drawn, no errors |
| 383 km | 10¹² kg | NaN from the first step, logged every frame |
| 1,160 km | 5×10⁷ kg | set down, but the camera never frames it |
| 3,480 km | 5×10⁷ kg | left 1,723 km above the ground |

Colliders cost with their size: two boxes spanning a 383 km part held the world at 0.09x real time
(the engine holding every frame, the mod's own work 0.2 ms of it); one 2 km box under its middle ran
at 1.00x. Past a few kilometres a flat base only touches a curved body in the middle anyway.

## A vehicle in the sea

Read off `PhysicsEnvironment`, `PhysicsStates` and `VehicleProperties`, and flown with a 134 m hull
in 2026.9.22.5482.

- **Buoyancy is a sphere, not a hull.** `RecomputeAerodynamicProperties` takes the bounding box —
  of the colliders where a part has any, else of the mesh — as an elliptic cylinder,
  `V = π/4 · Y · Z · X`; `RecomputeImmersion` immerses it linearly by how far the bottom of its
  bounding sphere (radius the half-diagonal) is under the sea, `V · clamp(depth / 2R, 0, 1)`. A part
  cannot declare a volume. For a long, low hull this floats nothing like a ship: at its real mass a
  frigate's box rides with the keel tens of metres above the water, so the only lever is the mass,
  chosen so the sphere puts the waterline where it belongs.
- **The sphere's centre is the position plus an unrotated offset.** It adds `MassToGeometryAsmb`, an
  assembly-frame vector, to a planet-frame position without turning it, so with the centre of mass
  anywhere but the box's centre the waterline moves with where the craft is and which way it
  points — flown, a 6.7 m offset rode the keel 2 m above the sea. Put the centre of mass at the box's
  centre and it cannot matter. `docs/BLOCKED-ON-KSA.md` has it.
- **The force acts at the centre of mass**, so there is no righting moment: a floating craft keeps
  whatever roll and pitch it has, and anything that should come upright has to be given a torque.
- **A craft in air is dragged by its colliders' box, on the ground or not.** `PhysicsStates.ComputeDerivatives`
  applies `(CdA + 0.1 × surface area) · ½ρv²` every step to anything in the physics bubble that is not
  railed. The box is the axis-aligned bounds of the whole collider compound (`Vehicle.UpdateCollisionGeometry`),
  the mesh's only where a craft has no colliders; `RecomputeAerodynamicProperties` makes the areas of it,
  with a Cd of 1.2 across and along. A part cannot declare a drag, and `<Diameter>` does not reach it.
- **That drag is off while `VehicleProperties.AerodynamicCdABody` is zero.** The air branch is gated on
  the CdA being above zero, skin term, skin torque and air buoyancy with it, and that field is read
  nowhere else in the game. It is public through `Vehicle.GetPhysicsStatesMutable().Props`, a ref onto
  the craft's own record, and a write from the `PrepareWorker` prefix is what the next worker integrates
  with. KSA rebuilds it only in `UpdateAfterPartTreeModification`: creation, load, split, merge, the
  editor, and a kitten boarding. `TotalSurfaceArea` and `TotalVolume` beside it are read by the sea and
  must be left alone. The water's branch takes the same CdA, so zeroed it leaves only the skin term there.
  If KSA drops the gate this compiles clean and the skin term comes back.
- **Water drag is the air's box drag with the ocean's density**, `(CdA + 0.1 × wetted area) · ½ρv²`
  at the centre of mass (`ComputeDrag`). The box's CdA is per axis, so sideways drag dwarfs drag
  along the long axis, and there is no lift. A slow floating craft goes on rails
  (`CanInstantlyFloatOnRails`, about 0.07 m/s over the surface) at the same sphere's flotation height,
  and is stopped relative to the surface as it goes (`StopRelativeToSurface`), as `TryToPutOnRails`
  stops a craft at rest anywhere: the ground's turning is left in its velocity, not zeroed out of it.
- **Nothing pushes in water but a rocket engine**, whose nozzle reads only atmospheric pressure and
  so thrusts underwater as at sea level. No propeller, electric drive or propellant-free engine
  exists; a mod pushes a craft through water by writing velocity.
- **The sea has waves, sampled at one point.** `OceanRadius` includes the wave height at the craft's
  position: ±3.5 m off Monterey, and a 134 m hull heaved about ±2.8 m following one point where a
  real one averages over its length.
- **A craft's position is its centre of mass.** With the offset above at zero, the buoyancy sphere's
  centre and `GetPositionEcl()` agreed to a centimetre, so a keel or any other point is measured down
  from there by `CenterOfMassAsmb`.
- **KSA's coastlines are not the real ones, and its shelves can be very shallow.** Its North Sea is
  4–8 m deep for 20 km off the Dutch coast, where the real coast is further east; Monterey Bay has
  24 m of water 2.7 km off the beach. Survey with the height field, never assume the atlas.

**Reading a player's helm off a vehicle** needs no patch: `Vehicle.GetManualThrottle()` is the 0–1
throttle the throttle keys ramp at 0.7/s, and `GetThrusterFlags()` carries `YawLeft`/`YawRight` (A/D),
`TranslateBackward` (N) and the rest while held. Neither needs an engine or a thruster aboard, and
a craft counts as controllable on `Parts.Controls.NumModules > 0`, so a `<Control />` is enough. The
throttle is saved with the craft (`<EngineThrottle>`), so a save made mid-flight starts at whatever
it was. And `Vehicle.PrepareWorker(SimStep)` hands a prefix the step the worker is about to
integrate as `simStep.DeltaTime`.

**Saving the game from a mod** is `GameSaves.MakeUncompressedSave(name)`, the console's `save` —
public, and the way to turn a scenario set up through the bridge into a save somebody can load.

**Loading a save may not happen in the call.** Since 2026.11.25.5949 `GameSaves.LoadSaveGame` goes
through `SaveSystemSwap.RequestLoad`: a save of the system that is running is applied there and then,
as before, but one of another system is queued, and the next frame's `SaveSystemSwap.OnFrame` destroys
every vehicle and physics bubble, builds the new `CelestialSystem` and its planet renderers, and only
then applies it (`Program.SwapSystem`); short of video memory KSA restarts into the save instead. The
bridge's `load` and a guest loading the host's world both wait for the world over later frames, so they
should survive it; anything kept per body or per bubble across it, the roads' among them, would not.
**A swap has not been tried**: a guest in SolLite joining a host in Sol is the case that would take it.

## An exhaust plume without an engine

Read from the decompiled source. The plume is built in `Buggies.Flames` and seen in game; the sound is
built in `Ksa/RocketSound.cs` and has not been listened to.

**A real engine cannot be kept for its flame alone.** A plume's size comes from the chamber and exit gas
conditions, which are the thrust: `RocketCore.UpdateState` zeroes the throttle when no propellant is
reachable, and a nozzle with any mass flow pushes the craft. A `<DeLavalNozzle>` that no `<Rocket>`
references is worse than useless: it still gets a plume instance, and
`Vehicle.AddVolumetricExhaustInstances` dereferences its missing rocket.

**The renderer takes a plume with no nozzle behind it.** `Program.VolumetricExhaustRenderer` has a
public `AddInstance(VolumetricExhaustInstance, in ExhaustBendTarget, in ExhaustAxialFade, in
ExhaustDiamondFade)`, and an instance is built from a template alone:
`new VolumetricExhaustInstance(template)`, the template found with
`ModLibrary.TryGet<VolumetricExhaustTemplate>("EngineAAuxiliary", ...)`. Each frame its `LastPlumeData` is set from the public static
`RocketNozzle.ComputePlumeData(...)` with gas numbers of the mod's choosing, `UpdateState(...)` runs
its start-up and shut-down transients, and it is submitted while `IsLive`. The engine's own
`VolumetricExhaustRenderer.UpdateTestInstances` does exactly this, with invented gas numbers.

**It has to be submitted inside `Program.OnPreRender`**, after `UpdateFrameData()` empties the list and
before the render: a postfix on the public `Vehicle.AddVolumetricExhaustInstances(Camera,
VolumetricExhaustRenderer, double)` sits there, once per vehicle in frame. Positions are camera-relative
`float3`; `Vehicle.cs` around that method has the maths. Plumes submitted this way do not merge with
each other, and `MaxVolumetricExhausts == 0` in the graphics settings switches every plume off.

**The engine's sound is reachable the same way**: `GameAudio.PlaySound(new SoundEvent { Ref =
"DefaultEngineSoundBehavior" }, ...)` returns a channel whose `Throttle`, `Distance`, `Pressure` and
`Iva` parameters `Vehicle.UpdateAudio` sets each frame. It plays nothing above 10x. A `SoundEvent` is a
`DataReference<SoundBehavior>`, which finds its sound by `Ref` when nothing resolved it at load.

**A craft with no engine may have its throttle pinned at 1.** `PartTree.RecomputeRocketControls` starts
the minimum throttle at 1 and lowers it per `EngineController`, and `PrepareWorker` clamps the manual
throttle to it, which contradicts the line under *A vehicle in the sea* that the throttle needs no
engine. A parked car reads 1.0, which both would give, so this mod does not rely on
`GetManualThrottle()`: it keeps its own throttle and moves it from the private `_engineFlags`, where
the held throttle keys are recorded whatever the craft carries.

## Ground clutter can be knocked loose and pushed, if a setting is on

Read from the decompiled source and Core's XML. Switching the setting on at runtime has been seen to
give rocks colliders, on Luna; a rock coming loose has not been seen.

**Clutter has no colliders unless `groundClutterCollisions` is on**, and it is off by default: the
setting KSA labels "[Experimental] Enable Collisions" (`GameSettings.GetGroundClutterCollisions()`).
With it on, rocks, trees and shrubs near a vehicle become Bepu statics (`BubbleClutterStatics.AddCell`);
grass never does.

**A static rock becomes a dynamic body when one hit carries enough energy.** `ConstraintSim` works out
`0.5 * vehicle mass * closing speed^2` along the contact normal and hands it to the public
`BubbleClutterStatics.ReportHit`; at `rock mass * DisplaceEnergyPerKg` (a public static, 75.5 J/kg) the
static is swapped for a dynamic body that takes its share of the momentum. Below that the rock is a
wall. That is a closing speed of `sqrt(151 * rock mass / vehicle mass)`: 12 m/s for a rock as heavy as
the car, 4 m/s for one a tenth of it. A prefix on `ReportHit` can scale the energy for one vehicle, but
it runs on Bepu's worker threads.

**A loose rock is an ordinary body**: it collides with vehicles, is drawn at its physics pose, sleeps
when it settles and is written to the save (`ClutterEcotypeSaveData`). KSA draws at most 2048 displaced
rocks per ecotype.

**Most rocks are far heavier than a car.** Mass is `MassKg * scale^3` from placeholder volumes of dense
rock: `SmallerRocks` run from tens of kilograms to a few tonnes, `Rocks` from half a tonne to hundreds
of tonnes, `LargerRocks` to thousands.

**A clutter static counts as terrain**, so hitting one too hard to move it is a ground impact.

**Since 2026.12.7.6067 a vehicle's clutter colliders are loaded along where it is going.**
`BubbleClutterStatics.Update` loads the cells its velocity sweeps in about a quarter of a second, and
none of an ecotype once the vehicle's surface speed passes `ClutterEcotypePhysicalData.MaxRelevantSpeed`,
240 m/s times the ecotype's largest object radius, or the sweep passes 8 cells. No car is that fast.

## Held controls are cleared on the controlled vehicle while the UI has the keyboard

`Vehicle.ProcessInput` sets bits — `EngineFlags.ThrottleUp`/`ThrottleDown`, `ThrusterCommandFlags` —
that persist until released, and `Vehicle.PrepareWorker` moves them into the vehicle's manual inputs.
Its first act is:

```csharp
if (Program.ControlledVehicle == this && (!Program.IsControlledVehicleActive
    || ImGui.GetIO().WantCaptureKeyboard || Universe.GetSimulationSpeed() > 30.0))
{
    ClearHeldPlayerInput();   // thruster flags, sprint, grab, engine flags
}
```

So anything written through the keyboard channel is discarded on the craft being flown whenever an
ImGui window has the keyboard, and every other vehicle keeps it. A Harmony prefix on `PrepareWorker`
does not escape it: the clear runs inside the body, after the prefix.

`VersionInfo.CheckOnLaunch` runs at every launch whatever `[system] checkForUpdates` says — that setting
only gates the menu's "Check for Update" — and a newer server version raises `UpdateAvailablePopup`, a
console modal that stays until a button is clicked. Popups sit on `Popup`'s private static `Popups`
list, `Popup.AnyOpen` is public, and setting a popup's public `Active` to false is how its own buttons
close it.

## Dents are the engine's, and a mod can make one

KSA deforms part meshes itself (`FxDeformation`, `KSA.Deformation.DentField`): up to ten dents a
part, set by the Impact Dent Quality graphics setting, merged when they land on one another, and
saved with the craft. Its collision code reports them through **`FxDeformation.ReportContact(part,
centreOfMassAsmb, pointBody, normalBody, impulsePerArea, area)`**, which is public and static:

- The point is `pointBody + centreOfMassAsmb`, so passing a zero centre of mass takes the point in
  the vehicle's assembly frame. The normal is the push, into the part, in that same frame.
- `impulsePerArea / 0.01` is the pressure (`PartStructuralLimits.AccumulatedPressure`), compared with
  the full part's `CrashTolerancePascals`: nothing under half of it, and a depth of 0.099 of the
  part's scale radius per unit of the ratio, capped at 0.15.
- The footprint's radius is `2.29 · sqrt(area / π)`, clamped to 0.314–0.709 of that scale radius.
- It returns silently if the Impact Dents setting or `FxDeformation.Shared.Enabled` is off. It
  enqueues under a lock and the vehicle's own module update drains the queue, so it can be called
  from a mod hook; `FxDeformation.Shared.TotalReported` counts what it accepted.

The mesh editor's **Add test dent** is the other way in, `FxDeformation.DebugImpact`, and places one at random.

## A compute pass can read KSA's weather shadows, but not through KSA's set

`Program.GetCloudShadowsRenderer().GetDescriptorSet(body)` is the set the terrain, the ocean and static
objects shade by the weather through (`Clouds/CloudShadows.glsl`), and binding it to a compute pass
compiles, validates nowhere visible and reads **garbage**: its three bindings are declared with
`StageFlags = FragmentBit` alone, so from a compute shader every float came back NaN and the layer
count as a random integer. A set cannot be bound to a pipeline whose layout differs from it in stage
flags, so there is no widening it from outside.

What works is taking its two buffers, not its set — `CloudShadowRenderData._staticShadowDataBuffer`
and `_dynamicShadowDataBuffer`, private, off the renderer's private `PlanetToCloudShadowData` keyed by
`Celestial.Hash`, or `_noShadowData` for a body with none — and handing them to
`ComputePipelineWrapper` as `uniformBuffers` and `uniformDynamicBuffers`, which it declares for
compute in its own set 1, after the images. The dynamic one takes
`ResourceFrameIndex * CloudShadowRenderData.DynamicUboStride`, passed as the first external dynamic
offset because offsets are consumed in set order. The coverage textures are in KSA's bindless set,
`Program.Instance.TextureSystem`, which **is** declared for compute and binds as an external set.
`CloudShadows.glsl` itself uses derivatives, so a compute pass has to rewrite the lookup at a fixed
mip.

## KSA's weather distance is one number for every layer, and the nearest of its neighbours

`CloudRenderer`'s distance image (`GetLowResolutionCloudDistanceTarget`, and the upscaled pair it is
accumulated into) holds **one** distance per pixel, in kilometres, for all the layers together:
`RaymarchCloud.comp` marches them front to back and blends each into the last with
`cloudDistance = mix(previous, current, currentOpacity / (previousOpacity + currentOpacity))`. The
colour's alpha is likewise the layers' transmittances multiplied. So over Earth, where cumulus from
2 km and cirrus from 11.0 to 12.2 km both lie along a downward ray, the distance lands **between**
them, by how opaque each is. Anything standing between the two layers cannot be placed against it:
treated as one sheet at that distance, something poking up through the cirrus reads as behind the
whole opaque deck wherever there is cirrus, and drops out in holes.

Then the upscaler (`Upscaling/UpscalingFunctions.glsl`) writes each full-resolution pixel the
**minimum** distance over the 3x3 low-resolution texels round it, and a texel is up to four pixels
(`SetUpscalingMultipliers`, 2x1 to 4x4). A wisp of the near layer therefore pulls a square round
itself forward, which draws as boxes.

What recovers it: the layers' own radii are in the weather-shadow buffers above (`bottomRadius`,
`middleRadius`, the top being symmetric), so each stretch of the ray **inside** a layer's slab can be
placed exactly -- between its bottom and top spheres, not at its middle's crossing, which a ray
skimming the top half never makes. The blended distance then says only how the opacity **divides**
between the two stretches it falls between, measured between their facing edges (a deck seen from
above averages at its tops). Read as the farthest within five pixels, it undoes the minimum.

**And a deck the eye is inside is thickest at the eye.** The stretch then starts at the camera and
near the horizon runs hundreds of kilometres, so its opacity spread evenly along it puts most of a fog
bank behind an object 95 km off, which then shows through fog that hides the ground. For fog thinning
exponentially the opacity-weighted mean distance is its scale, so that stretch builds up as
`exp(-t / averaged distance)` instead.

## What 2026.12.7.6067 changed under the cars

Read from the decompiled source; **none of it has been seen in game.**

**A reflection probe round the craft followed.** Six 128 px viewports of their own render a cubemap
round it, one face a frame, and KSA leaves that craft out of them (`VesselReflectionProbe.Excludes`).
Anything a mod draws per viewport runs for those faces too: `RoadDrawHook` draws the roads, the start and
the racing line into them, which is right, and `SeatedCrewHook` skips the car the faces are round, which
KSA's own `UpdateSeatedCrewRenderData` does through a private check. `IVASeat.UpdateSeatedRenderable`
takes whether the craft is lit by the probe, from `Program.ReceivesVesselReflectionProbe`.

**The main view draws opaque static meshes into a G-buffer and lights them after.**
`StaticMeshRenderable.Draw` submits only its prepass there, so the roads, the start and the racing line,
which `RuntimeMesh` makes with KSA's static PBR and prepass renderers, take the same path as KSA's own.

**A craft's control can depend on a signal.** `Universe.Rules.RequireSignal`, on by default, gives a
craft out of contact less than full authority (`Vehicle.ComputeAuthority`), and with an engine on and
no signal KSA queues `MainEngineShutdown` every frame. An able kitten in a command pod gives full
authority whatever the signal: each car's `<Control/>` is inside its `<Habitat>`, so a car with a
kitten at the wheel is untouched, and an empty one had no control before either.

**A cabin's food is sized by its storage volume and `MaxMeals`.** `Habitat.ComputeFullLoad` packs ten
times the meals it used to into a volume, and Core caps its pods with `MaxMeals`; the cars' cabins
are capped at what they held before.

**`Celestial`'s terrain is a `CelestialTerrain`**, `Celestial.Terrain`: `MaxTerrainHeightApprox`
moved there, and `docs/KSA-TERRAIN.md` has what it now is. `GetTerrainHeightFromDir*` stayed on
`Celestial` and answers as before.

## What 2026.12.16.6121 changed under the cars

Read from the decompiled source and from Core's own XML; **none of it has been seen in game.** Every
member the mod binds to kept its name, its signature and its meaning; the one thing that needed a fix was
in Core's content, where nothing compiles and nothing fails.

**A gauge canvas can match on any one of its contexts, and Core's engine panel now names two.**
`GaugeCanvas` gained `ContextMatch`, `All` or `Any`, and `IsContextVisible` reads
`IsVisibleIn(VisibleInContext, ContextMatch)` where it read `IsVisibleInAll(VisibleInContext)`. Core's
`EngineControl` canvas, the engine panel where a car's throttle is read, is now
`ContextMatch="Any"` over `Engines` and `Thrusters` where it named `Engines` alone. `Ksa/HudHook.cs`
matched a canvas whose context list was exactly `[Engines]`, so it stopped matching and a flying car
showed no throttle: it now takes any canvas that names engines where that is all it names or where any
one context is enough, and leaves an `All` canvas naming anything else to KSA. Nothing logged this, and
nothing failed to load -- the panel simply was not drawn.

**A command queued for a vehicle can now be held back or refused, by an ambient scope.**
`InputEvents.TypedBuffer<T>.Add` on a command buffer -- `VehicleInputBuffer`, `FlightComputerInputBuffer`,
`IActivateInputBuffer` and the rest built by `TypedBuffer<T>.ForCommands` -- reads the static
`CommandDelay.Sending`: with no signal it drops the command and alerts, and with a light-speed delay it
holds it until `CommandDelay.ArrivalTime` says it arrives. `Vehicle.OnKey` and `Part.OnDrawUi` run their
whole body inside `using (CommandDelay.From(this))`, which is what puts a vehicle in that scope. A Harmony
postfix runs after the scope is disposed, so the sprint key `Ksa/BoostHook.cs` queues from its `OnKey`
postfix is added immediately whatever the signal. That is also what a car wants: `CommandDelay.ReachOf`
answers `OnBoard` for any vehicle whose `AuthorityWithoutSignal` is `Full`, which a crewed car always is,
so no key a car is driven with is ever delayed or refused.

**`ControlAuthority` lost `AttitudeOnly` and `UploadedBurnsOnly` for one `NoSignal`**, and
`Vehicle.ComputeAuthority` lost its `SignalLossControl` argument. `Vehicle.AuthorityWithoutSignal` is new,
and is the authority the craft would have with the signal lost. The cars read neither.

**Ground clutter went from exactly five LODs to one to eight, with impostors.**
`GroundClutterRenderer.LOD_COUNT` is 8, `ClutterObjectTemplate` accepts 1 to 8 where it demanded 5, and
`ClutterObjectTemplate.NumLods` is gone. The 16 by 16 instances a cell and the per-instance exclusion mask
are untouched, so `Sim/ClutterGrid.cs` reckons the same positions and `Roads.ClearClutter` addresses the
same bits.

**The altitude density curve is clamped to its own spline's keys**, `GroundClutterPlacementData.AltitudeLutRange`,
where it spanned the body's whole approximate height range. That changes whether an instance is placed, not
which slot of which cell it stands in, so nothing the roads reckon moves.

**`ColliderTemplate.IsAeroShape` lets a collider be left out of the aero mesh.** Nothing overrides it yet,
and `PhysicsStates` still skips the air while a craft's `AerodynamicCdABody` is zero, so `Buggies.ShedGameDrag`
works as it did. The day a shape overrides it, a car's wheel boxes could be declared out of the drag box
instead.

**`ConstraintSim`'s shapes registry spins instead of throwing.** `StartVehicleUpdate` now spin-waits for a
mutation lock held by another thread, and throws only if the thread that holds it starts the update itself.
The mod's `using ShapesUnlock` blocks never span a frame, so neither path is reached.

**`PartTreeRenderData.WriteState` is unchanged**, which is what `Ksa/LensColourHook.cs` postfixes; only
`GetHighlightBits` gained a yellow tint for a highlighted sequence. `Program.PrepareFrame` gained a wait on
`JobSystems.CommsSolver` among its other worker waits, and `Program.OnFrame` and the private
`Program.DrawFps` are identical.

## Re-running the research

```bash
./tools/sync-import.sh                                   # refresh Import/ from the game
cd tools/apidump
dotnet run -- ../../Import types                         # every public type
dotnet run -- ../../Import grep Vehicle                  # find types by name
dotnet run -- ../../Import members KSA.Vehicle           # fields, properties, methods
```

For method bodies, `ilspycmd` works but needs a .NET 10 runtime and chokes on `--list-types`
for `KSA.dll`; use `-t <TypeName>` for a single type instead:

```bash
dotnet tool install --global ilspycmd
ilspycmd -t KSA.Camera Import/KSA.dll
```

## Sources

- StarMap loader — <https://github.com/StarMapLoader/StarMap>
- StarMap example mods — <https://github.com/StarMapLoader/StarMap-ExampleMods>
- Community modding wiki — <https://modding.kittenspaceagency.wiki/>
- Official wiki, part modding — <https://kittenspaceagency.wiki.gg/wiki/Help:Modding>
- SpaceDock (KSA mods) — <https://spacedock.info/ksa>
- Forums — <https://forums.ahwoo.com/>

## A body's primary is `IParentBody`, and testing for `Celestial` compiles and answers nothing

`Celestial.Parent` is declared as **`KSA.IParentBody`**, not as `Celestial`. So this:

```csharp
if (body.Parent is not Celestial primary) return Vec.Zero;   // wrong, and silent
```

compiles, reads like a null check, and returns zero for every body in the game. The interface is
where the useful members are anyway — `Mu`, `Mass`, `SphereOfInfluence`, `BodyTemplate`, and it
implements `IPosition`, so the position comes off it too:

```csharp
if (body.Parent is not { } primary) return Vec.Zero;         // IParentBody
double mu = primary.Mu;
double3 toPrimary = primary.GetPositionEcl() - body.GetPositionEcl();
```

**The failure mode is silence, and no gate in this repository can catch it.** The test project
references no KSA assembly by design, so nothing under `Ksa/` is reachable by a unit test; the build
is clean, `check-boundary.sh` is happy, and the API surface does not move because `Celestial` is
already bound. The only tell is a diagnostic log line that does not appear.

The general form is worth carrying: **a KSA property's declared type is usually the interface**, and
a pattern-match against the concrete class is a runtime `false` wearing a compile-time tick.

## A BCL property can be missing at runtime, and the assembly is not the reason

`HttpResponseMessage.StatusCode` throws `MissingMethodException` in game:

```
Method not found: 'System.Net.HttpStatusCode System.Net.Http.HttpResponseMessage.get_StatusCode()'
```

Everything about that is checkable, and all of it checks out. The runtime loads
`C:\Program Files\Kitten Space Agency\System.Net.Http.dll` (10.0.0.0), and
that file decompiles to `public HttpStatusCode StatusCode`, present and
untrimmed. No second copy is deployed beside the mod, and the game ships
`System.Net.Primitives.dll` too.

So the assembly is right and the member is there. What is left is **type identity**: the exception
names the full signature including its return type, which is what a mismatch on `HttpStatusCode`
between the compile-time reference and StarMap's load context would look like.

**Read it by reflection.** `type.GetProperty("StatusCode").GetValue(response)` asks the object what
it actually has, and works. Logging the assembly it found beside it says when a future build fixes
this.

The general shape: a BCL member whose **return type comes from a different BCL assembly** is the
one at risk. Nothing about the call site looks dangerous, it compiles against the reference
assemblies without complaint, and it fails only in game.

## Particles

### An endless emitter must be Kill()ed, not just removed from its parent

`Celestial.RemoveEmitter` removes the handle from that body's list and **nothing else**.
`ParticleSystem.UpdateEmitters` walks the whole pool, so a removed emitter is still updated, still
spawns, and still draws. An `Endless` emitter never completes its own simulation, so
`TryUnregisterEmitter` never fires and it is never returned to the pool: it emits for the rest of
the session from wherever its origin was left.

`ParticleEmitter.Kill()` is the stop. It forces spawning complete, after which the engine ages the
last particles out, unregisters and calls `ResetEmitter`, which is what makes the slot acquirable
again. So the release path is `Kill()` **then** `RemoveEmitter`, in that order.

Skipping the `Kill()` shows in game as particles frozen in mid-air along the path the emitter was
following, and as a small fire left burning where an effect was meant to stop. The
third consequence of the same fault is invisible until it is fatal: the pool bleeds one emitter
per effect, and eventually nothing in the world can spawn particles at all.

### An emitter cannot throw particles in a direction of your choosing

`ParticleEmitter.EmitterVelocity` is assigned **only** on the vehicle-parented path in
`ParticleEmitter.UpdateUniforms`, and only when `EmitterRelative` is set. A mod emitter parented to
a `Celestial` therefore has `EmitterVelocity == float3.Zero` forever: `InheritVelocity` has nothing
to inherit, and `BubbleOrigin.VelocityBub` never reaches spawning. Particles launched from such an
emitter stay where they were born.

Directional spawn logic is no substitute. The cone is built about a fixed axis of the emitter's
frame, and for a body-fixed bubble that axis is a compass bearing rather than anything that follows
a turret.

So an effect that has to *travel* is built by moving the emitter, one per moving thing, with the
origin rewritten each frame. The cost model follows from it: an emitter per object, out of a shared pool, so anything spawning tens
of objects a second has to cap how many are decorated.

