# DIY Wheel Alignment – Portable

A portable, low-cost DIY tool for measuring car wheel alignment (**toe** and **camber**) at home.
Four 3D-printed heads clamp onto the wheels, measure angles optically with cameras and IR LEDs,
and send the results to your phone over Wi-Fi.

> **Status:** early concept / design phase. Nothing here is a finished, verified tool yet.
> Always have the final alignment checked by a professional workshop.

## Goals

- **Cheap** – a fraction of the price of a workshop alignment rig
- **Portable** – fits in a box, sets up on a driveway or garage floor
- **DIY-friendly** – mostly 3D-printed parts and common off-the-shelf electronics
- **Phone readout** – live values on a smartphone, no PC required

## Design decisions

| Topic | Decision |
|---|---|
| Measured values | Toe (per wheel and total) and camber |
| Measurement method | Camera + IR LED (optical, non-contact between heads) |
| Number of heads | 4 – one per wheel |
| Mechanical parts | Mostly 3D-printed wheel-mounted heads/clamps |
| Readout | Smartphone, over Wi-Fi |

## How it works (concept)

Each head carries a small camera and one or more IR LEDs. Heads on neighbouring wheels
look at each other's IR LEDs. When a wheel is turned in or out, the LED it is looking at
moves sideways in the camera image. The pixel offset is converted into an angle, which gives
the toe of that wheel. An accelerometer/inclinometer in each head measures camber
(the wheel's tilt from vertical).

See [docs/measurement-principle.md](docs/measurement-principle.md) for details.

## Repository layout

```
docs/       Concept, measurement principle, roadmap
hardware/   3D models (STL/STEP), wheel clamps, electronics, bill of materials
firmware/   Code running on the heads (camera, IR LEDs, Wi-Fi)
app/        Phone-side readout (web page or app)
```

## Roadmap

See [docs/roadmap.md](docs/roadmap.md).

## Safety

Wheel alignment affects how a car steers and brakes. This project is for learning and
for rough home checks. Verify results against a professional alignment before relying on them.
