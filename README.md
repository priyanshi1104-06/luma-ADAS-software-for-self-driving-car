# Luma: an autonomous driving stack

Self-driving software for **Luma**, a sedan-sized car with Ackermann steering, in **ROS 2 + Gazebo**.
Every core algorithm is written in Python and NumPy

*This repository shows what Luma does; the source code is private and available on request.*

![Luma's live view: giving way to an oncoming car at a blind bend, next to a broken-down car](docs/live_view.png)



## About Luma

 Luma is a self-driving car's software: everything between the sensors and the steering
wheel. It is a sedan-sized car (4.7 x 1.85 m, front-wheel steering like a normal car) with a 360-degree
lidar, wheel odometry and a front camera, developed in a ROS 2 + Gazebo simulation of a small town. The
goal is a real vehicle: the same code will run on a 1/10-scale RC car with a Jetson computer, with a first
live demo on a university campus.

**What it does.** Given a destination, it drives there by herself:
- works out where it is from lidar (no GPS), and can map an unknown area on its own first;
- plans a route through the road network and a drivable path, forwards or reversing;
- sees other road users with  lidar, tells cars, vans, buses, trucks, motorcycles, cyclists and
  pedestrians apart, and measures how fast each one moves;
- predicts where each of them will be in the next seconds, and plans around that: it follows the
  vehicle ahead, gives way, overtakes slow traffic and drives round parked obstacles, through the oncoming
  lane when it is clear;
- weighs how likely each of their possible moves is, keeps a map of where danger is likely in the next 3
  seconds, and checks every speed command against the time left before a possible collision;
- slows down and keeps extra room near pedestrians and cyclists, and brakes on its own in an emergency.

## What it does

| | |
|---|---|
| **Planning** | Hybrid A* with reversing (open areas); A* over a lane graph (roads); a Frenet-frame local planner that drives round obstacles, out into the oncoming lane when it's clear in time, and overtakes slow vehicles |
| **Control** | Pure Pursuit with cusps and reversing; a speed profile aware of the steering actuator's limits; automatic emergency braking on the swept braking arc |
| **Localization** | Particle filter on lidar + wheel odometry (~0.1 m mean error), with lost detection |
| **Mapping** | 2D lidar SLAM (coarse-to-fine scan matching, log-odds occupancy grid) and autonomous next-best-view exploration: she maps an unknown area by itself (< 0.1 m pose error) |
| **Perception** | Multi-object lidar tracking: clustering, point-to-surface ICP, manoeuvre-adaptive Kalman filter, occlusion reasoning; 7 international road-user classes (car, van, bus, truck, motorcycle, bicycle, pedestrian) from size, shape and speed: ~97% right class or class group, ~0.1 m/s speed error |
| **Prediction and behaviour** | Per-class multimodal prediction (along every lane branch, or a fan of directions for pedestrians), each future with a probability from the map and the motion seen; following (IDM), giving way in time, blind-bend rules; slower and more room near pedestrians and cyclists |
| **Risk and safety** | A space-time risk field (where road users are likely to be in the next 3 s) used as a planning cost and a speed limit; an independent time-to-collision safety governor on every speed command; emergency braking on raw lidar as the last layer; every contact in the tests classified (at fault / rear-ended / hit while standing) |
| **Visualisation** | A live dashboard (camera overlays, live map, risk field, HUD with time to collision) and RViz displays of the planned map, route, safe path, risk field and tracked objects |

## Gallery

![Luma at 14 km/h, the town's speed limit, heading into the crossroads past a waiting bus and a pedestrian](docs/chase_full_speed.png)
*Luma at full speed (14 km/h, the town's limit) heading into the crossroads; a bus and a pedestrian wait at the corner.*

![The same moment in her live view: GOING ROUND at 14.4 km/h, green safe path, the bus and the pedestrian tracked](docs/live_full_speed.png)
*The same moment as she sees it: 14.4 km/h, her green safe path, the bus and the pedestrian tracked, a motorcycle behind her.*

![From above: Luma passes a broken-down car through the oncoming lane at a blind bend while the red car waits](docs/drone_blind_bend.png)
*From above: at the blind bend she passes a broken-down car (orange) through the oncoming lane; the red car waits for her.*

![Straight down on the same moment](docs/top_blind_bend.png)
*Straight down on the same moment.*

![Luma edges past crates sticking into her lane while a bus passes the other way](docs/drone_crates.png)
*She edges past crates sticking into her lane while a bus passes the other way.*

*Pictures rendered from the closed-loop simulator: Luma's true position and the real traffic at that moment.*

## Results (closed-loop simulation)

- Road tour through all 5 junctions with 9 road users of every type: arrives on every seed tested, 0
  contacts, 0 emergency brakes, >= 0.87 m from moving vehicles and >= 1.3 m from pedestrians while moving.
- Stress test with 10 road users moving at random (random size, heading and speed, sudden turns and stops):
  **0 at-fault contacts** over 8 seeds.
- Predictions: once a vehicle starts turning, its likeliest predicted future is the one it follows in 82%
  of cases; the safety governor steps in 3-9 times per 5-minute tour, each a real close call.
- Every change is checked on several random seeds and against an exact regression of the open-lot tests.

![The road tour with traffic: driven path, planned routes, ways round obstacles, the other road users (purple); localization error, lane keeping and speed](docs/road_tour.png)

## The worlds

- **The lot** (60 x 40 m): walls and a box that is in no map; Luma finds it, brakes, re-plans round it,
  backs out if needed. Or she maps the whole lot herself first, then drives on her own map.
- **The roads** (100 x 80 m): a ring road with a crossroads, 5 junctions, two-lane roads, buildings,
  a broken-down car at a blind bend, crates sticking into a lane, and traffic: a car, a van, a bus, a
  truck, a motorcycle, a cyclist and pedestrians who cross at random.

## Project status

**Done (all tested in closed-loop simulation):**
- **Open area:** path planning with reversing, path following, lidar localization, emergency braking,
  goals set by clicking on the map.
- **Mapping:** it builds the map of an unknown area itself (SLAM + autonomous exploration), then drives
  on it.
- **Roads:** lane map and route planning, driving round obstacles in the lane, other traffic with tracking
  and prediction, following, giving way, overtaking, a blind-bend rule.
- **Live view:** a dashboard with a camera, the map it builds,  route and safe path, and every
  tracked road user.
- **Every kind of road user:** 7 international classes recognised by lidar, speeds measured to ~0.1 m/s,
  per-class prediction, extra care for pedestrians and cyclists, a stress test with randomly moving road
  users (0 at-fault contacts).
- **Risk and safety:** several possible futures per road user, each with a probability; a space-time risk
  map used in planning; a time-to-collision safety governor; every contact classified by who caused it.

**Next:**
- Driving on the left or the right as a setting, and right-of-way rules at junctions.
- Camera perception with a trained detector (YOLO).
- The RC car with a Jetson, and the live campus demo; later a highway pilot (60-100 km/h).
