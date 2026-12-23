---
title: "Double U Joint Steering for FSAE Car"
date: 2026-12-21
draft: false
---
This article outlines the development of double U joint steering for my school's FSAE car. If you don't know what FSAE is please read my FSAE 101 articleADD A LINK

# The problem
Straight shaft steering was chosen for being the most rigid and simple to implement, however it constrained the steering wheel angle relative to horizontal to be nearly 45 degrees. This is ergonomically terrible from a driver's point of view so we resolved to switch to double U joint steering to allow for a better angled steering wheel.
# Research
Before locking in double U joint steering, several alternatives were also looked into, such as a bevel gear box and single U joint steering. Ultimately the bevel gear box was out of our budget and was quickly thrown out. The single U joint setup was appealing, however due to the fact that single U joints inherently have an uneven output, the variance was considered too much for our drivers. Thus a double U joint was chosen. A double U joint was cheaper than a bevel gear box and if the input and output angles were matched, the steering variance cancels out.
# Part Selection
The actual double U joint and steering shafts are off the shelf and we selected based on weight, size, and compatibility with components we already had like the steering rack. Any U joint we bought had to support a 3/4in 36 spline steering shaft because thats what our steering rack takes. We also wanted our steering wheel end to be 36 spline to reduce compliance in the system to meet requirements set by the vehicle dynamics team. In the end we went with the Borgenson FIND NAME U joint because it was the smallest and lightest U joint we could find that fit our requirements. We also considered using the aluminum version, but after contacting the company they told us both versions weighed the same so we went with steel to ensure the spline connections didn't wear out prematurely.
# CAD concepts
Because welding the car requires bringing it into the shop and we had very limited shop time, we wanted to minimize the amount of welding on the chassis so initially we tried to avoid running a new support beam from the suspension tube. However after looking at the CAD we concluded that it was far too bulky and heavy to consider any furthur and the idea was scrapped in favor of welding a new support. 