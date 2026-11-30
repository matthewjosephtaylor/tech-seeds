# Reference build contract

Build the smallest complete aquarium that meets the experience below. The numbers are launch defaults, not biological measurements. Keep geometry, simulation and view state separable so a wide view or a renderer change cannot move a docking site.

## 1. Shape and startup

- One static app. Strict TypeScript, Vite and Canvas 2D are sufficient: the reference projects 3D geometry onto Canvas 2D and also has an illustrated flat view. A different renderer is fine if it preserves the look, contacts and responsiveness. No server, network assets, analytics, account, model endpoint or secret is needed at runtime.
- Ship an ordinary static entry page, with relative asset URLs that work under an arbitrary site subdirectory. Use a pinned dependency lockfile. Provide local `dev`, strict `check`, `test`, and `build` commands (equivalent names accepted). Verify by serving the built files, not only with the development server.
- Open directly into an animated dark tank: Cytosol, seed `CY-21`, 3D, Scale around 75%, muted. Respect reduced-motion by starting paused, with an explicit Resume. Keep Pause, 2D/3D, Scale, Atmosphere and Glass view easy to reach. Escape exits Glass view. Preserve DPR-aware rendering and pointer mapping when the canvas is resized.

Suggested ownership: `model/` for simulation and seed contracts; `anatomy/` for interchangeable parts and contact geometry; `view/` for renderers, camera, and cues; `ui/` for controls and browser-local preferences. Exact paths aren't a contract.

## 2. Seed, clock, water

| Contract | Reference behavior |
| --- | --- |
| `TankSeed = { habitat, number }` | Habitats `cytosol`, `cell-edge`, `mitochondrion`, `drift`. Number is an exact unsigned 32-bit integer. Codes `CY-21`, `CE-21`, `MT-21`, `DR-21`; an unprefixed integer uses the current habitat. Reject signed, fractional, overflow and nonnumber input visibly. |
| Seed shelf | Show current code, Load, Shuffle, Pin/Unpin, recall and removal. Pin identity includes the habitat. Browser-local, up to 64 unique pins. Restore selection on return unless a valid `?seed=CODE` explicitly selects a different one. A copied link contains only the tank code, never the whole shelf. |
| Simulation clock | Use a fixed `1/30 s` step, independent of camera and render refresh. Interpolate positions and phases from previous/current simulation state. Clamp long frame gaps (for example to `0.1 s`); no catch-up storm after tab sleep. Pause stops simulation, not controls. |
| Reproduction | Seed your generator and split identities for inhabitants, terrain, and habitat order; never use frame-dependent `Math.random()` for simulation decisions. Same seed, simulation time and input sequence reproduce the same state in the same build. A code is not a saved mid-run snapshot. Do not promise bitwise identity across reimplementations or browser renderers. |
| Flow and density | Use a slow smooth water field plus damped velocity and locality-limited impulses. Drag follows the glass and only nudges nearby species. The reference adds one outer water population per tank, even in Drift: roughly six settled objects in a quiet period, up to 22 during a surge. Distribute them across near, middle, and far water. Give each a bounded lifetime and send them in/out beyond the view. Ramp births in seeded waves spaced roughly a minute apart; don't synchronize every event. |

Keep preferences (palette, soundscape, volume and view scale) separate from the tank code. No hidden sync or network storage. If local storage is unavailable or a save fails, leave the current tank playable and report that it wasn't saved. Don't erase unreadable stored state silently.

## 3. Habitats and actors

| Surface | What should happen in the tank |
| --- | --- |
| **Cytosol** | Free coils/strands, vesicles and small substrates. A compatible substrate approaches the enzyme's cleft, docks, then two products leave from the seat. A loose chain enters a chaperonin mouth, folds under its cap, and leaves more compact. A naturally arriving vesicle seats at a membrane port, opens a visible pore, and delivers cargo once. Two extended filaments at different heights/depths carry traffic. Start with one walker on each; allow up to five during surges. |
| **Cell edge** | Curved bilayer with ligand-gated channels and coated pits. A compatible ligand sits in the actual socket, ions cross an open channel, and a coated pit forms and releases a budding vesicle. Ions approaching a closed channel don't traverse it. |
| **Mitochondrion** | Connected folds, pumps, proton movement, and ATP synthase rotors. Passing protons turn a seated rotor; the three-bead ATP motif leaves the head rather than appearing in open water. |
| **Drift** | Seeded route through the three habitats, with a slow camera translation and depth separation. Overlap neighbors softly instead of cutting between cards. All habitat clocks advance even while out of shot; returning doesn't reset the scene. One outer water column surrounds the whole route. |

Use explicit encounter states and contact frames rather than visually independent animations. Example: `free → approaching → seated → opening → delivered → departing`. Bound bodies follow their anchors; departure begins at that same last seat. A presentation overshoot may bend the silhouette, but cannot duplicate a product or release payload twice. Keep populations and lifetimes bounded across long runs. Don't fabricate interaction events for UI or sound.

Provide eight close-ups from the field guide: protein folding, enzyme, vesicle fusion, motor protein, chaperonin, ion channel, coated pit, ATP synthase. Three substantially different builds per type, plus a small parts editor and visible tempo control. Choose semantic part sets, such as `feet × chassis × cargo` or `housing × latch × filter`. Use the same body/contact builder in the live tank and close-up. An optional critter tour switches exhibits visibly and doesn't reset the tank underneath.

## 4. Camera, contact, and illustration

- The camera owns zoom and orbit; the habitat owns position. Provide roughly 60–145% Scale and a genuinely wider view at the low end. Extend sheets and rails beyond the center with sparser detail, and place additional free objects at actual varied depth. In 3D, drag a close-up to orbit and Shift-drag the live tank; normal left drag in the tank stirs. Use a slow seeded camera course that sometimes rests or reverses, not a constant spin. Keep pointer hit testing consistent with the rendered camera.
- Build one curved 3D track with a tangent, up and across at each walker coordinate. Define each foot's support on this geometry, including local rail width and thickness. During stance subtract the walker body's advance from the foot target so that it stays on its rail coordinate; use a smooth swing and lift before the next stance. Draw the same rail under the foot. Test both directions and a bent track. Express legs as soft curved hoses, not disconnected rigid limbs.
- Keep membrane inlet and docking axes, rim geometry and cutout in the same material frame. Teeth/arms don't bury the socket. Vary film width, upper/lower leaflet thickness, pigment patches and fittings at seed time. Keep membrane detail darker and quieter right around a fitted channel or rotor. Use a separate quieter backdrop and stronger silhouettes and highlights on the critters, rather than flat labels to distinguish them.
- Default art direction: near-black indigo water, quiet petrol/violet/slate sheets, mineral rails, coral/amber enzymes and pearl-blue translucent sacs with warm payloads. Vary color by material and habitat, not only a global filter; alternate palettes are welcome but needn't multiply scope. Beads can include matte clay, wax, fiber and translucent gel; don't draw visible polygon/wire meshes on solid spheres. Ribbons should distinguish narrow strands, coils, broader folds and branches by silhouette as well as color.
- Keep fine glints around key local actions and soft moving light in the water. Suggested Canvas approach: a small reusable buffer for broad light, selected small glints at glass resolution, a bounded active-palette bead brush cache, and less geometry for distant ribbons/tracks. Cull before assembling detail and profile a busy overlap. Report measured browser/viewport and whether numbers are CPU draw time or visible frame intervals. A rewrite is not a substitute for measurement.

Visual references (inspiration, not assets): David Goodsell's [ATP synthase](https://pdb101.rcsb.org/motm/72) for distinguishing fittings from membrane; Nikon Small World's [octopus eggs](https://www.nikonsmallworld.com/galleries/2024-photomicrography-competition/cluster-of-octopus-eggs) and [water fleas](https://www.nikonsmallworld.com/galleries/2024-photomicrography-competition/two-water-fleas-with-embryos-and-eggs) for cool skins and warm interiors. Create your own procedural artwork.

## 5. Sound and acceptance

Offer quiet synthesized soundscapes: soft current/bubbles, sparse glass chimes, low hydrophone-like pulses. They are imagined, not recordings of molecular events. Create/resume audio only after a user gesture. Volume and mute always work; tie accents to a few genuine events, with a cooldown and no burst on resume or reseed. No audio is required for any interaction.

Before calling it done, exercise the built app over HTTP under a subdirectory:

1. On a fresh browser, open `?seed=CY-21`. Switch to about 65%, watch long enough for a quiet period and a surge, then stir, orbit, enter/exit Glass view and resize. Confirm the field fills without hard rectangle seams. Test the illustrated view too.
2. Open a second seed and compare builds. Pin `CE-21` and `MT-21` independently, reload, unpin, and open a different linked seed without losing the pins. Check that no request for a seed backend, media endpoint, or network account is needed.
3. Watch a walker plant both feet in sequence on curved rail and a vesicle dock and release once; follow ions through a gate and a product from the rotor. Check contacts from a second angle. Verify that Drift revisits a still-running habitat.
4. Verify pause/resume, muted first launch, audio opt-in, narrow viewport and strict checks. Record the differences you actually see, any remaining frame spikes, and limits of the biological analogy. A playable reference is useful evidence, but doesn't prove a fresh seed reconstruction.
