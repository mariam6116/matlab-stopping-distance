# Vehicle Stopping Distance Model (MATLAB)
Models total stopping distance vs. speed for dry, wet, snowy, and icy roads.

![Plot](stopping_distance_matlab.jpg)

## Method
Total stopping distance = reaction distance + braking distance.
- Reaction distance = v × t (t = 1.5 s)
- Braking distance = v² / (2μg), assuming constant deceleration (g = 9.81 m/s²)

Friction coefficients (μ): dry 0.8, wet 0.5, snow 0.3, ice 0.1.

Assumptions: flat road, constant friction, no brake fade, fixed reaction time.

## Result
At 100 km/h: dry 91 m, wet 120 m, snow 173 m, ice 435 m.

Ice needs about 4.8x the stopping distance of dry asphalt. Reaction time alone accounts for about 42 m, which is nearly half of the dry-road distance.

## Skills used
MATLAB, vectors, for loops, conditional logic, data visualization

## Run it
Open `brake_stopping_distance.m` in MATLAB and click Run.
A one-page write-up is in `Stopping Distance Model (MATLAB).pdf`.
