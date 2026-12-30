# Keira — shared handoff

## 30 December 2026 — field capture and accuracy

**Decision:** the campus world is the foundation. Walking and geographic fidelity precede skating and other optional experiences. Keep the architecture and coordinate contract in [README.md](README.md).

The first Antigravity Duck Pond Lawn preview was reported to be recognisable but materially inaccurate. Its source data and actual build have not yet been reviewed together. Before the next revision, request the exact data sources, coordinate transform, assumptions and screenshots from the existing build. Do not assume that a plausible-looking image is a measured model.

### Capture a small calibration sample first

P8 (UniCentre Car Park) beside University Hall (Building 11) is a useful public reference location, also identified by UOW's [EV parking information](https://www.uow.edu.au/about/locations/wollongong/getting-to-campus/parking/where-to-park/electric-vehicle-parking/) and [campus map](https://www.uow.edu.au/about/locations/campus-map/). Confirm the exact scan position with a map pin.

1. On Android, use Polycam **Object Mode / photogrammetry** for one stationary outdoor object such as a bench or signpost. [Official device guidance](https://learn.poly.cam/hc/en-us/articles/34419168797972-Which-Devices-Are-Supported-by-Polycam). A photo reconstruction is not a LiDAR survey.
2. From a safe pedestrian position, collect overlapping photographs around the object, at two heights where practical; keep the same lens and avoid motion blur. A standard A4 sheet (210 × 297 mm) or a measured feature provides a scale reference. Do not rely on an unknown key or guessed dimensions.
3. Record the scan name, approximate map pin (latitude and longitude), timestamp, orientation if known, and at least one measured dimension with units and method. Phone GPS is a location hint, not survey-grade control; use identifiable features and independently checked distances to register the model.
4. Export a usable mesh and keep the source photos. Compare at least one measured distance not used to set scale. If the reconstruction drifts, use it as an appearance reference instead of geometry.
5. Only after calibration, collect a sequence of named capture stations along Library–Duck Pond–UniBar. Use overlapping outward views, details of façades, paths, grades, stairs, pond edges, greenery and landmarks. A few strategic measurements are preferable to surveying everything. Keep moving cars, identifiable people, numberplates and private areas out of the shared assets.

### Shared evidence contract

- GitHub stores approved decisions, licensed world data, geometry/asset manifests, coordinate conventions and handoffs. Each entry identifies the source, result, uncertainties and next task.
- Private Drive or other authorized storage holds original photos and large scans. Only publish cleared, appropriately licensed derivatives. Do not commit raw personal captures or share private access links publicly.
- **Antigravity:** implementation: audit existing preview, map/elevation sources, then build the accurate walking layer.
- **Claude/Duet:** architecture and critical review of the evidence, scale and interfaces.
- **ChatGPT/Dot:** coordinate the work, research map sources, review visual evidence, create original art and validate gameplay.
- **Grok (optional):** source-backed campus history, landmarks and educational ideas, not geometry guesses.
- All collaborators read README and this handoff before starting. Append dated decisions and precise artifact references after work; distinguish proposal, measured result and verified game build. Review other work before editing its files. Keep the existing Field Notes prototype unchanged.

### Next decision

Test one scan and its independent scale measurements. Then compare the actual Antigravity preview against the verified source geometry and field evidence before expanding the captured area. No new map code, game modes or release is authorized by this note alone.
