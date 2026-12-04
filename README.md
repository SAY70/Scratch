# Scratch

MATLAB scratch scripts.

`Rand_dist_cone.m`: In this code, we first define the radius and height of the inverted cone. Then we generate random points within the boundary of the inverted cone using a uniform distribution. Next, we invert the z coordinates by subtracting them from the height of the cone. Finally, we filter out the points that are outside the inverted cone by checking if the radial distance from the center of the base is less than or equal to the radius at that height. We then visualize the distribution of particles using a 3D scatter plot.

## Files

| File | What it does |
|------|--------------|
| `Rand_dist_cone.m` | Script described above: random particles inside an inverted cone, plus an alternative vector-angle test for whether points fall inside a cone. |
| `Simplest_In_veiw_cone.m` | Script: generates 100,000 random particles and plots those inside the 30° view cone of an upward-looking receiver at (0, 0, 100). |
| `find_particles_in_cone.m` | Function: returns the indices of particles inside a cone of given range and beamwidth. |
| `calculate_conical_view_angle.m` | Function: cone angle (degrees) from the antenna range, beamwidth and height relative to the receiver. |
| `calculate_conical_view_angle1.m` | Function: angle between a particle and the receiver's upward boresight; returns `Inf` if the particle is beyond the range, outside half the beamwidth, or above the given height. |
| `Test_calculate_conical.m` | Example call of `calculate_conical_view_angle` with sample range, beamwidth, height and receiver position. |
| `Test_to_find_particle.m` | Script: generates 1,000 random particles, computes each one's angle with `calculate_conical_view_angle1`, and plots those within 5°. |

These are scratch scripts. `Test_to_find_particle.m` calls `plot_conical_view`, which is not in this repository.
