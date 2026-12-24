<p>
  <a href="#how-a-ride-works">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="images/readme/cover-still.webp">
      <img src="images/readme/cover.webp" width="100%" alt="VR City Driving, a city drive that you feel in your back and your seat. Unity 6, PC VR. See the ride">
    </picture>
  </a>
</p>

<img src="images/readme/facts.webp" width="100%" alt="7 events in the vest, 50 signals a second, 2 axes of the seat, 5 gears and a clutch">

**A VR city driving simulator where you feel the car with your body: a bHaptics haptic vest and a 2DOF motion platform.**
You get behind the wheel in a headset, start the engine, press the clutch and learn to pull away. Then comes a route of delivery orders: every city resident is waiting for you at their own point. Acceleration and braking tilt the seat, turns make it roll, and a hit to the bumper reaches your back and chest through the vest. The picture in the headset is only half of the simulator; the other half works with hardware.

<a href="images/cockpit.jpg"><img src="images/readme/cockpit.webp" width="100%" alt="Cockpit view of a city street. The current gear number is shown on the dashboard right in front of your eyes"></a>

<a href="images/order.jpg"><img src="images/readme/order.webp" width="100%" alt="The current order point is visible from afar: a pillar of light with a marker above it, turned toward the driver"></a>

## My part

A solo project. I made:

- car physics with a manual gearbox and a clutch;
- telemetry for the motion platform, 50 times a second;
- the haptic vest, where the side of a hit comes from the contact point;
- support for the Logitech G29 wheel, pedals and shifter;
- the tutorial, delivery orders and engine sound.

## What the player feels

| Haptic vest | Motion platform |
|---|---|
| The vest plays hits, completed orders, new messages and menu presses. The hit side is calculated from the contact point, so a head-on hit and a hit from behind feel different. | The seat follows the car: acceleration pushes it back, braking forward, a turn makes it roll. A collision adds a separate jolt that fades out by itself. |
| In-game events: **7** | Telemetry rate: **50 Hz** |

Both are connected to live physics: the car's body and its collisions are the only data source for the vest and the platform.

## Haptic vest

The vest is part of the game logic, not a separate layer on top of it. It answers to:

- a hit to the front of the car;
- a hit to the rear;
- a completed order;
- a message from a new customer;
- touching the tutorial panels.

The side of a hit is found by converting the contact point into the car's local coordinates. So the vest hits exactly where the impact happened instead of playing one generic pattern for any touch.

## Motion platform

The platform gets telemetry directly from the car physics, without an intermediate game layer.

- **Pitch** comes from longitudinal acceleration: accelerating tilts the seat back, braking tilts it forward.
- **Roll** comes from lateral acceleration, i.e. the real side G-force in a turn.
- **Impact** adds a separate pitch impulse and a random roll based on the collision force, then smoothly fades out by itself.
- **Limits** keep both angles within 10° and smooth them so the seat does not jerk on small bumps.

The data goes to the platform app through shared memory every 20 milliseconds, i.e. 50 times per second. Sending runs in a separate thread and does not affect frame rate, and the game needs no drivers and no network.

## Customers

<a href="images/customer-1.jpg"><img src="images/readme/customer-1.webp" width="25%" alt="Order 1"></a><a href="images/customer-2.jpg"><img src="images/readme/customer-2.webp" width="25%" alt="Order 2"></a><a href="images/customer-3.jpg"><img src="images/readme/customer-3.webp" width="25%" alt="Order 3"></a><a href="images/customer-4.jpg"><img src="images/readme/customer-4.webp" width="25%" alt="Order 4"></a>

Each customer appears on the cockpit panel together with their marker on the city map. Once the order is done, the portrait, the marker and the route target all change.

## How a ride works

**Tutorial.** The player goes through a chain of panels, and each one waits for the actual action rather than a "next" button: press the clutch and shift into first gear, press the gas, press the brake. Until the action is done, the next panel does not appear, so you cannot start driving without figuring out the gearbox.

**Orders.** There are four delivery points, and only one is active at a time. As soon as the car gets there, the vest plays the order-completed feedback, and the next portrait and marker turn on. After the fourth point, the final text appears on screen.

**Markers.** The pointers above the city always face the camera and grow with distance so that a far target stays readable from the cockpit.

## Gearbox

The car will not drive "by itself": movement fully depends on the clutch and the gear.

- Gears shift only with the clutch pressed, between neutral, reverse and five forward gears.
- Engine RPM is calculated from the rear wheel RPM through the gear ratio and the final drive. In neutral and with the clutch pressed, it drops to idle.
- Each gear has its own speed cap. Shift down at too high a speed and forced braking kicks in, with the gas disabled for that time.
- Traction depends on RPM: below 1500 and above 5500 the torque is cut, the optimal range is 1500 to 4500.
- You cannot pull away in fourth: in a high gear at low speed, power drops to 10–30%.
- Steering is sharper the slower the car goes.

| Gear | R | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Speed cap, km/h | 8 | 10 | 20 | 30 | 40 | 50 |

## Controls

| Keyboard | Action |
|---|---|
| `W` / `S` | gas and brake |
| `A` / `D` | steering |
| `Space` | handbrake |
| `Left Shift` | clutch |
| `E` / `Q` | gear up and down |

There is also a version for the **Logitech G29**: the wheel, three pedals and the seven-position shifter. The gear is engaged with the physical lever, and releasing the lever returns to neutral. This version has six gears with a speed cap of up to 180 km/h.

## Sound

The engine sound is built from three layers: start, idle and acceleration. The layers crossfade based on RPM, speed and throttle position, and the acceleration pitch follows the RPM.

## Tech

Unity 6 (URP), C#, OpenXR, XR Interaction Toolkit, bHaptics SDK2, 2DOF motion platform, Logitech G29 SDK, Input System. PC VR, Windows.

## Source code

The source code and project files are not public. This repository is a showcase of the game and my part in it.

<a href="https://github.com/DaniilBaranov-UNVS"><img src="images/readme/author.webp" width="100%" alt="Daniil Baranov, developer: code, plugins, tools. More projects"></a>

© D.Baranov Universe
