# Farm Navigator

An Unreal Engine C++ sketch of an educational farming game: crops, soil health, water use, sustainability scores,
drought and flood events, and player skills.

**Status: unfinished source; not expected to compile as it stands.** It has not been built during this review.

- There is no `Content/` directory, so there are no maps, meshes or UI assets.
- Several files are empty (`FarmingCharacter.*`, `PlantableCrop.*`, `CropData.cpp`, `RealCropData.h`), although
  `FarmingPlayerController.cpp` includes `FarmingCharacter.h`.
- `FarmingSim.cpp` calls `AddXP`, which `UFarmingSim` does not declare.
- `Source/FarmingSim/FarmingSim.cs` is a leftover module rules file from the template; the one in use is `FarmingSim.Build.cs`.

## Opening it

`FarmingSim.uproject` targets Unreal Engine 5.3. Generate project files from it, then build.

## Layout

| Path | Contents |
|---|---|
| `Source/FarmingSim/Farming/` | Crop data and crop plots |
| `Source/FarmingSim/Education/` | Soil, water, sustainability and learning objectives |
| `Source/FarmingSim/Disasters/` | Drought and flood |
| `Source/FarmingSim/Player/`, `RPG/` | Player controller, state and skills |
| `Source/FarmingSim/UI/` | HUD and widget classes |
| `Config/` | Engine and input settings |
