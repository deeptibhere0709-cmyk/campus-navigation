# 🏛️ Smart Campus Navigation System (Java + Web PWA)

A minimal, elegant, and offline-capable indoor campus navigation website and Java backend designed from architectural blueprints for:
1. **Ground Floor (Institute Level)**
2. **1st Floor (Computer Science & AIML Department)**

---

## 🌟 Key Features

- **Java-Powered Backend & Graph Routing Engine**:
  - Pure Java SE standard library architecture (`com.sun.net.httpserver.HttpServer`).
  - Zero heavy external dependencies (Spring/Tomcat-free, ultra-fast boot in < 50ms).
  - Multi-threaded execution pool (`ExecutorService` with 16 threads) for concurrent REST queries.
  - Implements both **A\*** (heuristic-guided) and **Dijkstra** shortest path algorithms over an indoor corridor graph.
- **Architectural Vector Maps**:
  - Scaled SVG floor plans matching CAD blueprints.
  - Smooth pan, zoom (mouse wheel / touch pinch), and floor switching (`Ground Floor` ↔ `1st Floor CSE (AIML)`).
  - Interactive room selection cards displaying room code, department, blueprint dimensions (e.g. `6.0m x 4.0m`), and description.
- **Multi-Floor & Accessible Navigation**:
  - Automatically routes visitors between floors via **Stairs** (North, SW, SE, NE) or the **Central Lift**.
  - **Wheelchair Accessibility Toggle (`♿`)**: strictly avoids stairs and routes via the elevator.
  - Animated glowing route overlay with turn-by-turn walking directions, total distance ($m$), and estimated walking time ($min$).
- **100% Offline Capability**:
  - Progressive Web App (PWA) with Service Worker (`sw.js`) and Web App Manifest (`manifest.json`).
  - Client-side fallback A* pathfinding engine (`pathfinding.js`) in JavaScript.
  - If network or server goes down, navigation, search, and maps continue working offline without interruption!
- **Viva Voce & Technical Defense PDF**:
  - Comprehensive 20+ page academic guide (`Smart_Campus_Navigation_Viva_Guide.pdf`) covering Graph Theory, Admissibility, Heuristics, Complexity, OOP Design, Service Workers, and 25+ anticipated examiner questions & answers!

---

## 🏗️ Architectural Blueprints Breakdown

### 🏢 1. Ground Floor (Institute Floor Plan)
- **Central Quadrangle**: Large open common area, Campus Tuck Shop, ETC Facility.
- **North Wing**: Chemistry Lab, Physics Lab, BEE Lab, Language Lab, Mechanics Lab, HOD Cabin, Central Store, Classroom A, Boys Washroom, Main Entrance Gate.
- **West Wing**: Admin Office, Principal Cabin, Security/Bouncer Post, Assembly Hall, West Stairs.
- **South Wing**: Common Room, SW Stairs, Classrooms C1 & C2, Core Engineering Labs (1, 2, 3), AR/VR Lab.
- **East Wing**: Diploma Classrooms (B, C, D, P1, D2), Drone Research Lab, Dark Lab, SE Stairs.

### 🏢 2. 1st Floor CSE (AIML) Department
- **Inner Courtyard**: Central LIFT (connecting Ground and 1st floors), Electrical Lab UG4, IT Lab.
- **North Wing**: Computer Lab (Computer Dept), Exam Section, North Stairs, Placement & Training Cell, UG 19 Classroom, Ladies Washroom, NE Stairs.
- **West Wing**: CC1 (Computer Center 1), MMS Hall, T 2nd, IT 3rd, Boys Washroom.
- **South Wing**: UG 14 (TE) AIML Classroom, UG 15 (SE) AIML Classroom, CE SE & TE Classrooms, UG 08 & 09 Labs, Drawing Hall, SW Stairs (upwards/downwards).
- **East Wing**: UG 18 Lab, UG 16 Labs (x2), UG 15 Lab, Seminar Room C11, SE Stairs.

---

## 🚀 Quick Start Guide

### Option 1: Double-Click Scripts (Windows)
1. **Compile**: Double-click `build.bat` to compile the Java backend.
2. **Run**: Double-click `run.bat` to launch the server.
3. Open your browser at: **`http://localhost:8080`**

### Option 2: Command Line (PowerShell / CMD)
```powershell
# 1. Compile Java source files
javac -d backend/bin (Get-ChildItem -Recurse -Filter *.java backend/src | ForEach-Object { $_.FullName })

# 2. Run Java server on port 8080
java -cp backend/bin com.campus.Main 8080
```

### Option 3: Run Algorithm Tests in Terminal
```powershell
java -cp backend/bin com.campus.Main --test-only
```

---

## 📡 REST API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/floors` | Lists all campus floors and dimensions |
| `GET` | `/api/rooms` | Returns all rooms/POIs (supports `?floor=floor-0` or `?q=search`) |
| `GET` | `/api/database` | Exports full relational database snapshot for offline caching |
| `GET` | `/api/route` | Computes path (`?from={id}&to={id}&accessible={bool}&algo={astar\|dijkstra}`) |
| `GET` | `/api/health` | Server heartbeat & status |

