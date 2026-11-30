# Drone Control Center

I use QGroundControl as the starting point for the control station for my aerial and underwater robotics project. It already has a flight map, vehicle telemetry, and mission planning. I wanted to keep the map open while checking what the camera had seen, so I added an observation panel to the flight view.

## Observation panel

The panel receives detections from my [Python vision service](https://github.com/yousifhack/drone-ai) over a WebSocket. I can select an object to see its details, switch to the history to find an earlier sighting, or ask about it in the chat beside the list.

The connection can stay open even when camera updates stop. To avoid showing an old sighting as current, the panel checks the time of the last update. After three seconds without a fresh update, the live list clears. Earlier sightings are still available in the history.

## Changes in this fork

- [Added the panel and connected it to the Python service](https://github.com/yousifhack/drone-control-center/commit/9fc496044c96757b54c3eab9aac63690ebfe8695)
- [Added live observations, object history, and a detail view](https://github.com/yousifhack/drone-control-center/commit/2b3daafb5ddcb1869ecc3f16ea46e2d44c689cb4)
- [Added a settings dialog that remembers display preferences](https://github.com/yousifhack/drone-control-center/commit/f8da21601761ac6b1c552b6b8f14fac68a7151cd)

<img width="2504" height="1468" alt="image" src="https://github.com/user-attachments/assets/52bd2c6f-08e2-4691-ac70-cafe4281c400" />


## Upstream QGroundControl

The flight controls, map, telemetry, and mission planner come from [QGroundControl](https://github.com/mavlink/qgroundcontrol).

- [QGroundControl user guide](https://docs.qgroundcontrol.com/en/)
- [Build instructions](https://dev.qgroundcontrol.com/en/getting_started/)
- [Official QGroundControl releases](https://github.com/mavlink/qgroundcontrol/releases)
- [License](.github/COPYING.md)
