# Automatic Size-Sorting Cell: Vision-Guided Robot Arm + Conveyor + Siemens PLC + Node-RED

An automation cell that **detects a block with a camera, moves it onto a conveyor with a robot arm, and sorts it by size using pneumatic pushers**, all controlled by a Siemens PLC. The robot arm can also be started and stopped remotely from Node-RED over MQTT.

## Demo
**[`media/full_demo_reel.mp4`](media/full_demo_reel.mp4)** shows the three parts in one video:
1. The robot arm picking a block and placing it on the conveyor
2. The conveyor with pneumatic pushers sorting blocks
3. Node-RED sending ON/OFF commands over MQTT, with the HMI reacting

## How it works
```mermaid
flowchart TD
    A["Camera checks the table"] -->|"block found"| B["Robot arm picks the block"]
    B --> C["Arm places the block on the conveyor"]
    C --> D["Conveyor starts moving"]
    D --> E{"Block size"}
    E -->|"Large"| F["Pusher 1 sensor detects it: Pusher 1 pushes it off"]
    E -->|"Medium"| G["Pusher 2 sensor detects it: Pusher 2 pushes it off"]
    E -->|"Smallest"| H["No pusher: block reaches the end of the belt"]
    N["Node-RED: ON / OFF via MQTT"] -.->|"start / stop"| B
```

### Sorting logic
| Block size | What happens |
|---|---|
| Large | Detected by the sensor of the **first pusher**, which pushes it off the belt |
| Medium | Detected by the sensor of the **second pusher**, which pushes it off the belt |
| Smallest | Not detected by any pusher sensor, so it continues to the end of the belt |

## System overview
| Part | Technology |
|---|---|
| Controller | Siemens PLC, programmed in **TIA Portal V18** |
| Operator panel | Siemens HMI |
| Vision | Camera that checks whether a block is present |
| Handling | Robot arm that picks the block and places it on the conveyor |
| Sorting | Conveyor belt, 2 sensors, 2 pneumatic pushers |
| Remote control | Node-RED to MQTT broker |

## Node-RED remote control
The flow in [`node-red/flows.json`](node-red/flows.json) has two buttons, **LIGA** (ON) and **DESLIGA** (OFF). They publish to the MQTT topic `leitura/motor8` on the broker `broker.emqx.io` (port 1883). This is used to start and stop the robot arm.

**How to import:** open Node-RED, then Menu, Import, paste the content of `flows.json`.

> ⚠️ `broker.emqx.io` is a public test broker, so anyone can read or publish to this topic. For real use I would run a private broker with TLS and a username/password.

## Files
```
tia-portal/Project2.ap18   TIA Portal V18 project file
node-red/flows.json        Node-RED flow (MQTT publisher)
media/full_demo_reel.mp4   Demo video
```

## My contribution
I developed the **TIA Portal V18 programs** for:
- the **robot arm** control,
- the **two pneumatic pushers** (size sorting),
- the **conveyor belt**.

## Tools
Siemens TIA Portal V18 · Node-RED · MQTT · Pneumatics · Industrial sensors · Robot arm with camera
