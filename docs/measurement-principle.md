# Measurement principle

## Terms

- **Toe** – the angle of a wheel, seen from above, relative to the car's centreline.
  *Toe-in*: the front of the wheels points inwards. *Toe-out*: outwards.
- **Total toe** – the sum of left and right toe on one axle.
- **Camber** – the tilt of a wheel from vertical, seen from the front.
  *Negative camber*: the top of the wheel leans inwards.

## Setup

- One head on each of the four wheels, mounted on a 3D-printed clamp so the head
  is parallel to the wheel plane.
- Heads face each other along the sides of the car (front ↔ rear) and across the
  axles (left ↔ right), so every head can see at least one IR LED of another head.

## Toe – camera + IR LED

1. Each head has a camera (ideally with an IR-pass filter) and one or more IR LEDs.
2. The camera finds the bright IR spot of the opposite head in its image.
3. When the wheel rotates by an angle θ, the spot moves sideways by Δx pixels.
4. With a calibrated lens (focal length *f* in pixels):

   ```
   θ = atan(Δx / f)
   ```

5. Combining the readings from the heads gives toe for each wheel and total toe per axle.

Using IR plus a filter makes the spot easy to find even in daylight and keeps the image
processing simple (find the brightest blob, compute its centre).

## Camber – inclination sensor

An accelerometer / inclinometer in each head measures the head's tilt relative to gravity.
Because the head is parallel to the wheel plane, this is the camber angle.
The car should stand on a level surface (or the floor slope should be measured and subtracted).

## Calibration

- **Lens calibration** – determine *f* (and correct distortion) for each camera.
- **Zero offset** – mount heads on a straight reference bar or flip each head 180°
  to cancel mounting errors.
- **Runout compensation** – rotate the wheel through several positions to cancel
  rim/clamp wobble.

## Readout

The heads send their measurements over Wi-Fi. The phone shows toe and camber per wheel,
live, so adjustments can be watched while turning the tie rods.
