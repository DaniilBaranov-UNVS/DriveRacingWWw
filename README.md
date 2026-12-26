<p>
  <a href="#the-garage"><img src="images/readme/cover.svg" width="100%" alt="Sunset Shift, a courier game about a small seaside town. Twelve cars, PC and VR. Unity 6. Open the garage"></a>
</p>

<img src="images/readme/facts.svg" width="100%" alt="12 cars, all different. 10 kinds of jobs. 2 seasons, one button. 3.2 km round the bay">

**You are a courier in Amber Bay, a small town by the sea.** Take a job on the phone, drive there, get paid and buy a better car. When the town feels too small, leave it for the highway around the bay. One button turns the warm evening into winter. Another one opens the wings.

Play it on a monitor with a keyboard, a gamepad or a wheel. Or put on a headset and feel every corner with a haptic vest and a motion platform.

## The garage

<a href="images/garage.jpg"><img src="images/readme/garage.svg" width="100%" alt="The garage: a red Comet under the neon sign, its speed, grip and cargo, and all twelve cars in a row below"></a>

All twelve cars are made for this game. Each one has its own cabin, weight, engine sound and temper: Pip leans in the corners, Brute steps out on the throttle, Fjord R pulls itself through the bend.

<img src="images/readme/cars.svg" width="100%" alt="All twelve cars: Pip, Bun, Hopper, Maple, Dusty, Breeze, Pebble, Brute, Monarch, Comet, Vesper S, Fjord R">

<details>
<summary><b>What the garage says about them</b></summary>
<br>

| Car | |
|---|---|
| **Pip** | Small, slow and impossible to dislike. Fits through any gap in town and forgives every mistake. |
| **Bun** | Shelves from floor to ceiling. Takes half the street's post in one run, leans in every corner. |
| **Hopper** | Light nose, short gears and red stitching. Pulls itself out of corners and begs for one more order. |
| **Maple** | Real ash on the doors and a sofa for a seat. Eggs arrive as eggs. |
| **Dusty** | An open bed and torque from idle. Snow, sand and bad roads are all the same to it. |
| **Breeze** | No roof, wire wheels, a wooden rim in your hands. Best at sunset along the quay. |
| **Pebble** | All the pull at once and not a sound. Batteries in the floor keep it glued to the road. |
| **Brute** | A big engine, a long bonnet and very little patience. The back axle has its own opinions. |
| **Monarch** | Two metres of bonnet and a clock you can hear. Passengers fall asleep and tip for it. |
| **Comet** | Built like a doorstop, flies like one thrown by an angry giant. Parcels must be small and brave. |
| **Vesper S** | Six cylinders behind the back seat and a tail with opinions. Treat it well and no corner is too tight. |
| **Fjord R** | Six hundred horses, four driven wheels and room for the dog. Tows a boat without noticing it. |

</details>

## On the road

<a href="images/drift.jpg"><img src="images/readme/drift.svg" width="50%" alt="Vesper S slides into a street of the old town at sunset"></a><a href="images/winter.jpg"><img src="images/readme/winter.svg" width="50%" alt="The same town under snow in the evening, a pickup full of parcels turns at a crossing"></a>

A slide starts only when you pull the handbrake. Hold the angle, and the multiplier climbs up to x10. Hit something, and all the points burn.

<a href="images/highway.jpg"><img src="images/readme/highway.svg" width="100%" alt="Comet passes a taxi and a petrol station on the highway by the sea at 197 km/h"></a>

The Bay Highway runs along the coast, over a causeway with an 800 m straight, round Gull Point and back across the bridge. Most cars take its bends at 150 to 200 km/h.

## Every car can fly

Press the wings button. The sills open, the wings and the tail slide out, two turbines light up. Give full gas and pull up. With the afterburner a short street is enough. Press the button again, and the car finds the highway and lands by itself, with a parachute behind it.

## The job

<a href="images/boat.jpg"><img src="images/readme/boat.svg" width="50%" alt="Fjord R tows a wooden boat past the lighthouse, a bridge and a Ferris wheel are behind"></a><a href="images/cabin.jpg"><img src="images/readme/cabin.svg" width="50%" alt="The view from the seat of Comet: hands on the wheel, green dials, 158 km/h"></a>

| Job | What you do |
|---|---|
| **Parcel Run** | bring boxes to several doors before the time is up |
| **Hot Food** | be there before it gets cold |
| **Paper Round** | throw newspapers to the doors while you drive |
| **Handle With Care** | a cake or an old clock, and no sharp braking |
| **Taxi Ride** | the passenger wants a drift, a nice view or just some peace |
| **Boat Haul** | the boat swings in every turn, so brake early |
| **Snow Rescue** | bring hot tea to people stuck in the snow, winter only |
| **Stunt Double** | drive through the marks for a film scene |
| **Dream Car** | bring an expensive car to its owner without a scratch |
| **Parcel Thief** | stay close to the car that took your parcel |

<img src="images/readme/people.svg" width="100%" alt="Fourteen people of Amber Bay: a chef, a fisherman, grandparents, a thief in a mask and the courier">

These people live in Amber Bay. Most of them wait for a parcel, and one of them has just taken yours.

<img src="images/readme/gadgets.svg" width="100%" alt="Eleven gadgets: a hot box, road arrows, a soft nest, a lucky bobble, a dash cam, winter tyres, a smart watch, an amber radar, a roof box, underglow and a big turbo">

Spend some of the money in the gadget shop: a box that keeps food hot, arrows right on the road, winter tyres, a radar for hidden amber, a bigger turbo.

## Feel it in VR

- **Hands.** The driver repeats your real hands. Hold your wheel, and the game finds it and puts the wheel of the car in the same place.
- **Wheel.** Logitech G29 and MOZA with force feedback, pedals, a shifter, a USB handbrake and even a flight stick for the wings.
- **Seat.** A 2DOF or 4DOF motion platform gets fresh numbers 200 times a second. It leans back when you accelerate and kicks when you land.
- **Vest and gloves.** With bHaptics you feel a crash from the front or from the back, and a new message in your hand.

## My part

A solo project. I wrote:

- the car physics: four sprung wheels, tyres with their own grip curve, engine, clutch and gears, help in a drift;
- the flight model and the autopilot that lands the car by itself;
- ten kinds of jobs, the phone, the map, the shops and the save;
- traffic that gives way and people who jump aside;
- the VR mode: hands, force feedback, the vest and the motion platform.

The cars and the town are made for this game too. The town is built from one set of modules, and one shader puts snow on everything that looks up.

## Tech

Unity 6 (URP), C#, OpenXR, XR Hands, XR Interaction Toolkit, Input System, bHaptics SDK2, Logitech G29 SDK, DirectInput. Windows, PC and PC VR.

**Status:** in development. Hand tracking, MOZA wheels, the flight stick and the new platform modes were tested only with emulated devices so far.

## Source code

The source code and project files are not public. This repository is a showcase of the game and my part in it.

<a href="https://github.com/DaniilBaranov-UNVS"><img src="images/readme/author.webp" width="100%" alt="Daniil Baranov, developer: code, plugins, tools. More projects"></a>

© D.Baranov Universe
