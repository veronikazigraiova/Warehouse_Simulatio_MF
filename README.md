# Mixed Fleet Warehouse Simulation

In this Unity simulation, the player drives a reach truck through a warehouse shared with automated guided vehicles (AGVs). The simulation was developed at Tampere University’s Robostudio for the Mixed Fleet (MF) project. Project members can use these files to run the scenarios or adapt them for their own work.

## Warehouse scenarios

- **Intersection** — The reach truck and an AGV approach a crossing. The driver decides whether to proceed or yield.
- **Narrow aisle** — The driver encounters an AGV in a confined space and decides where to wait or whether there is room to pass.
- **Blocked route** — An AGV obstructs the intended path. The driver can wait for it to clear or look for another route.

The research team used these encounters to study how drivers interpreted AGV behaviour, what they did when the robot’s next move was unclear, and how their trust changed after driving alongside it.

## Open the project in Unity

1. Clone this repository or download and extract the ZIP from GitHub.
2. Locate the Unity project folder. It contains `Assets`, `Packages` and `ProjectSettings`.
3. Open `ProjectSettings/ProjectVersion.txt` in a text editor. The `m_EditorVersion` entry gives the Unity Editor version to install through Unity Hub.
4. In Unity Hub, add the project folder from disk and open it with the matching Editor version. Allow time for Unity to import the assets on the first launch.
5. In Unity’s Project window, search for `t:Scene` to list the available scenes. Double-click the warehouse scene you want to explore, then press **Play** in the toolbar.
