# Fixed-wing UAV in aluminum sheet metal — 2.5 kg

![Assembled aircraft](media/01-assembled-aircraft.jpg)

A 2.5 kg fixed-wing UAV with an aluminum sheet-metal airframe, designed and built from scratch by a team of 9 students at Facultad Politécnica, Universidad Nacional de Asunción (Paraguay), 2026. I was the Team Manager: I defined the configuration and the structural envelope, and I led design and fabrication.

**Status:** aircraft built and covered; first flight pending.

## Configuration

| | |
|---|---|
| Takeoff mass | 2.5 kg |
| Layout | Pusher propeller, tail boom, H-tail, tricycle landing gear |
| Structural envelope | 25 m/s, 3.5–4.5 g |
| Thrust | capped at 600 g |
| Airframe | 5052 / 2024 aluminum sheet: spars, ribs, clips and frames joined with blind rivets |
| Assembly | removable wing and tail for transport |
| Avionics | Pixhawk flight controller, GPS, UBEC, FlySky FS-i6 RC, Mission Planner ground station |

![H-tail and pusher](media/02-h-tail-pusher.jpg)

## Design

- **Aerodynamics:** sizing and stability in XFLR5, backed by hand calculations.
- **Structure:** designed in Fusion 360 Sheet Metal, so every part unfolds into a flat pattern ready for laser cutting. Static-stress FEA of the wing (spars + ribs) in Fusion 360 Simulation, plus structural checks in SolidWorks.
- **Fuselage layout:** the frames, the wing box, the landing gear, the battery and the flight controller were placed in a scripted plan/profile layout, to check fit and center of gravity before cutting any metal.

| CAD — tail and boom | Wing FEA — displacement |
|---|---|
| ![CAD](media/03-cad-tail-and-boom.jpg) | ![FEA](media/04-wing-fea-displacement.jpg) |

| Fuselage — plan | Fuselage — profile |
|---|---|
| ![Plan](media/06-fuselage-plan.jpg) | ![Profile](media/07-fuselage-profile.jpg) |

## Fabrication

Every structural part was cut from flat sheet, bent and riveted by the team:

1. **Laser cutting** of ribs, clips, frames and brackets from the unfolded Fusion 360 patterns.
2. **Bending** on 3D-printed bending dies, so the flanges repeat consistently from part to part.
3. **Blind riveting** of ribs to spars through bent clips.
4. **Control surfaces** hinged on the rear spar, each driven by its own servo mounted between ribs.
5. **Covering** with film over the aluminum skeleton.

| Laser-cut parts | Rib on spar |
|---|---|
| ![Parts](media/11-laser-cut-parts.jpg) | ![Rib](media/12-rib-on-spar.jpg) |

| Bare airframe | Fuselage and avionics bay |
|---|---|
| ![Airframe](media/09-bare-airframe.jpg) | ![Fuselage](media/10-fuselage-avionics-bay.jpg) |

| Aileron hinge and servo | Aileron section |
|---|---|
| ![Hinge](media/15-aileron-hinge-servo.jpg) | ![Section](media/16-aileron-section.jpg) |

![Fuselage assembly](media/19-fuselage-assembly.jpg)

## Fabrication drawings

Every sheet-metal part was released as a shop drawing: flat pattern at scale, bend table (R = 1 × t, K = 0.40), hole table and formed-part views, with the nested DXF cut files generated from the same model.

![Wing-box rib CC-05, flat pattern and bend table](media/20-drawing-wing-box-rib.jpg)

- [Central wing box, 18 A3 sheets](drawings/central-wing-box-A3.pdf): assembly, 16 parts with flat patterns, bend and hole tables, and the 22-piece nesting layout.
- [Main spar box, A0](drawings/main-spar-box-A0.pdf)

More photos are in [`media/`](media/).

## Team

Designed and built by a team of 9 students at FP-UNA. Team Manager: Marcos González Alarcón.

## Contact

[LinkedIn](https://www.linkedin.com/in/marcosgonzalezalarcon) · macogonza24@gmail.com
