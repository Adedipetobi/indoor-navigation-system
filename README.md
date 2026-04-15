# Indoor Navigation System (Unity + Esp32(BLE) )

## Overview
This project is a real-time indoor navigation system built in Unity that tracks a user's location using Esp32(BLE) and maps it into a 3D environment.

The goal is to simulate a GPS-like experience indoors, where a user can see their position and navigate through a building using pathfinding and real-time updates.

---

## Development & Testing Phase
DEMO VIDEO

https://github.com/user-attachments/assets/23c7be46-0f08-4d3b-8a53-0739d2e43fbc

This image shows a test version of my indoor navigation system.

At this stage, I am focused on building and testing the core system before creating a full real-world indoor map. The system includes a simple building layout with multiple rooms and a staircase.

A player object represents the real-world user inside the environment. The system uses waypoints and zones to simulate indoor positioning.

Key things being tested:
- NavMesh pathfinding system
- Waypoint connections between rooms
- Zone-based floor detection
- Player positioning logic

---

## System Architecture

### Unity (Frontend)
- 3D indoor map
- Player/avatar representation
- NavMesh pathfinding
- Search system for room navigation

### BLE System
- iPhone broadcasts BLE signal
- ESP32 scans BLE signal
- RSSI used to estimate location

### Backend (Flask Server)
- Receives BLE data from ESP32
- Determines user location (room or position)
- Sends location data to Unity

---

## Features

- Real-time indoor positioning (BLE)
- NavMesh-based pathfinding
- Room search with suggestions
- Animated path (dot system)
- Multi-room building layout
- Staircase navigation between floors
- Floor auto-switching system

---

## More Screenshots

### Building Layout



https://github.com/user-attachments/assets/1bc33148-0901-4648-9bf3-7e04254bbaf5



### Pathfinding System



https://github.com/user-attachments/assets/4a975cf0-b7ee-4628-9638-cf289503cbd4



## ESP32

![arduino-nano-esp32-with-headers-arduino-abx00083-40681010954435_grande jpg](https://github.com/user-attachments/assets/6fbb211c-ce10-423f-a9cd-89e0e3500010)

---

## What I Learned

- Spatial mapping and coordinate systems
- Real-time data handling
- BLE signal processing (RSSI)
- Hardware + software integration (ESP32 + Unity)
- Debugging real-world positioning systems

---

## Future Improvements

- Trilateration for precise (X, Y) positioning
- Signal filtering for better accuracy
- Multi-user tracking system
- Full real-world building mapping
- Mobile UI improvements
- Upgrading to raders/DL‑TDoA Fixed UWB

---

## Author

**Oluwatobi Adedipe**
