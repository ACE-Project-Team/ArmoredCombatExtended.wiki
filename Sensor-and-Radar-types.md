## Radars

- **Anti-missile:** special ent meant on find all flying missiles on specific area, according if radar is directional or spherical. Data is given as array, giving positions, entities and velocities.

     **ACE** has 3 different sizes, Small **200** m, Medium **400** m, Large **800** m

- **Tracking radar:** This device will scan for vehicles in front of itself and will provide the data as array, giving positions, entities and velocities. Inaccuracy. Search Cone can be redacted to increase accuracy.

## Sensors

- **IRST:** This ent will search hot targets in front of itself. Data is gives as array, giving Angle about IRST, Heat of targets, ID of closest to beam. Search Cone can be redacted from 90 to 1, cant see too close targets. Max range 600m

- **RWR sensors:** these sensors will detect if some tracking system is tracking you with Tracking radar. Useful for locking warning systems

Diretion RWR detects and output the RadarID and angle, Spherical RWR detect only radar activity