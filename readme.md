# Flutter Offline Transit Routing Engine

An offline-first multimodal transit and walking routing app built with Flutter, SQLite with an R*Tree spatial index, and background Dart isolates. Routing runs on the device against a bundled database. Map tiles still need an internet connection, and SQLCipher encryption is implemented but not switched on yet (see [Current status](#current-status)).

**Live preview:** [web-preview-rose.vercel.app](https://web-preview-rose.vercel.app) is a separate lightweight page (`web-preview/index.html`, Leaflet with plain A* over a small hard-coded station graph). It does not run the Flutter app, the Connection Scan Algorithm, or the signal delay model.

---

## Current status

What works, checked against the code:

- On-device routing with the Connection Scan Algorithm and time-dependent A* (`lib/local_engine/routing/`), the Webster signal delay model, the R*Tree spatial index and the isolate bridge (`Isolate.run`).
- A BLoC-driven UI with two map controllers: Google Maps and flutter_map (OpenStreetMap).
- Nine test files under `test/` (routing, spatial index, signal delay, integrity verifier, zeroizer, itinerary filter, bounds, UI golden and widget tests). Run them with `flutter test`.

What is written but not active yet:

- **Database encryption is off.** `lib/main.dart` creates the routing bridge with `isEncrypted: false`, `pubspec.yaml` uses plain `sqlite3_flutter_libs` (no SQLCipher library), and the bundled `assets/database/transit_offline.db` is an unencrypted SQLite file. The key handling, SQLCipher pragmas and PBKDF2 settings in `lib/security/secure_database_manager.dart` only take effect once a SQLCipher build is linked and the database asset is encrypted.
- **Asset integrity is not checked at startup.** `AssetIntegrityVerifier` is implemented, but `DatabaseDeployer.ensureDatabaseDeployed` only calls it when given an expected HMAC and key. `main.dart` passes neither, and `assets/database/manifest.json` still holds a placeholder HMAC.

Not offline: the Android manifest declares `INTERNET` and `ACCESS_NETWORK_STATE` (map tiles) as well as location permissions.

---

## Architecture Overview

```
+------------------------------------------------------------------------------------+
|                                FRONT-END SUBSYSTEM                                 |
|  +------------------------------+  +---------------------------------------------+ |
|  |  Interactive Map Controller  |  | Persistent Multi-Snap Bottom Sheet          | |
|  |  (Google Maps / flutter_map) |  | (Search, Filters, Itinerary Timeline)       | |
|  +--------------+---------------+  +----------------------+----------------------+ |
|                 |                                         |                        |
|                 +-------------------+---------------------+                        |
|                                     |                                              |
|                                     v                                              |
|                      +------------------------------+                              |
|                      |  Routing Orchestrator (BLoC) |                              |
|                      +--------------+---------------+                              |
+-------------------------------------|----------------------------------------------+
                                      | Isolate.run() / Worker Pool
+-------------------------------------v----------------------------------------------+
|                              BACK-END (LOCAL ENGINE)                               |
|  +-------------------------------------------------------------------------------+ |
|  | Background Worker Isolate                                                     | |
|  |  +-----------------------------------+  +----------------------------------+  | |
|  |  | Time-Dependent Routing Core       |  | Dynamic Signal Delay Engine      |  | |
|  |  | (CSA / Time-Dependent A*)         |  | (Webster Delay / Green Splittings)|  | |
|  |  +-----------------+-----------------+  +-----------------+----------------+  | |
|  |                    |                                      |                   | |
|  |                    +------------------+-------------------+                   | |
|  |                                       |                                       | |
|  |                                       v                                       | |
|  |                     +-----------------------------------+                     | |
|  |                     |  Local SQLite Database (bundled)  |                     | |
|  |                     |  (Pre-bundled Asset, unencrypted) |                     | |
|  |                     |  - GTFS Stops, Routes, Trips      |                     | |
|  |                     |  - R*Tree Spatial Indices         |                     | |
|  |                     |  - Signal Cycle & Timing Matrices |                     | |
|  |                     +-----------------------------------+                     | |
|  +-------------------------------------------------------------------------------+ |
+------------------------------------------------------------------------------------+
                                      ^
                                      | Guarded by
+-------------------------------------v----------------------------------------------+
|                                SECURITY SUBSYSTEM                                  |
|  - SQLCipher Database Encryption (off by default)                                  |
|  - Hardware Keystore / Keyring Key Management (flutter_secure_storage)             |
|  - Asset Integrity Validation (HMAC-SHA256, not yet wired in)                      |
|  - In-Memory Key Zeroization                                                       |
+------------------------------------------------------------------------------------+
```

---

## Key Components

### 1. Front-End Subsystem (`lib/presentation/`)
- **`ITransitMapController`**: Decoupled map abstraction with two implementations: Google Maps (`GoogleTransitMapController`) and flutter_map / OpenStreetMap (`OsmTransitMapController`).
- **Polyline Styling**: Dashed polylines (`PatternItem.dash(20)`, `PatternItem.gap(10)`) for walking legs and solid agency hex-branded vector lines for transit.
- **Dynamic Bounding Box**: `computeRouteBounds` smoothly centers and fits multi-leg itineraries.
- **`TransitPersistentBottomSheet`**: 3-state snapping (`0.22` peek, `0.50` mid, `0.95` full) resolving gesture conflicts against the interactive map canvas.

### 2. Local Engine Subsystem (`lib/local_engine/`)
- **Pre-bundled SQLite Schema**: Complete GTFS tables (`stops`, `routes`, `trips`, `stop_times`) with R*Tree spatial indexing (`stops_spatial_idx`).
- **Dynamic Signal Delay Engine (`WebsterDelayModel`)**:
  - Deterministic cycle phase alignment: $\tau(t) = (t - \text{phase\_offset}) \pmod C$.
  - Uniform wait time: $W_{\text{wait}}(t) = C - \tau(t)$ during red phase, $0$ during green.
  - Webster's modified delay formulation:
    $$d = \frac{C \left(1 - \frac{g}{C}\right)^2}{2\left[1 - \min(1, x)\cdot \frac{g}{C}\right]} + \frac{x^2}{2q(1 - x)}$$
- **Routing Algorithms**:
  - Connection Scan Algorithm (CSA) for ultra-fast timetable querying.
  - Time-Dependent A* on street edges with dynamic signal wait times.
  - Multimodal integration combining walking transfers and scheduled transit legs.

### 3. Security Subsystem (`lib/security/`)
- **SQLCipher Encryption (implemented, not enabled)**: AES-256-CBC with PBKDF2 (HMAC-SHA512, 256,000 iterations, 4096-byte page size). See [Current status](#current-status).
- **Key Storage**: Hardware-backed Keystore/Keychain via `FlutterSecureStorage`.
- **Memory Zeroization (`MemoryZeroizer`)**: Cryptographic zeroization of sensitive raw key buffers in memory post-initialization.
- **Asset Integrity (`AssetIntegrityVerifier`)**: HMAC-SHA256 and constant-time string verification before database unpacking. Not called at startup yet.
- **Storage Hardening**: `android:allowBackup="false"` and private app storage. The manifest does declare `INTERNET`, `ACCESS_NETWORK_STATE` and location permissions.

---

## Directory Structure

```
flutter_transit_app/
├── assets/
│   └── database/
│       ├── manifest.json
│       └── transit_offline.db
├── android/
│   └── app/src/main/AndroidManifest.xml
├── ios/
│   └── Runner/Info.plist
├── lib/
│   ├── main.dart
│   ├── core/
│   │   ├── constants/transit_constants.dart
│   │   ├── errors/security_exception.dart
│   │   ├── geometry/coordinate.dart
│   │   ├── geometry/haversine.dart
│   │   └── utils/hex_codec.dart
│   ├── security/
│   │   ├── memory_zeroizer.dart
│   │   ├── asset_integrity_verifier.dart
│   │   └── secure_database_manager.dart
│   ├── local_engine/
│   │   ├── database/
│   │   │   ├── database_deployer.dart
│   │   │   └── sqlite_schema.dart
│   │   ├── models/
│   │   │   ├── stop.dart
│   │   │   ├── route.dart
│   │   │   ├── trip.dart
│   │   │   ├── stop_time.dart
│   │   │   ├── traffic_signal.dart
│   │   │   ├── signal_timing_plan.dart
│   │   │   └── street_edge.dart
│   │   ├── spatial/
│   │   │   ├── quadtree.dart
│   │   │   └── rtree_spatial_index.dart
│   │   ├── signals/
│   │   │   ├── webster_delay_model.dart
│   │   │   └── signal_delay_calculator.dart
│   │   └── routing/
│   │       ├── graph_node.dart
│   │       ├── connection_scan_algorithm.dart
│   │       ├── time_dependent_astar.dart
│   │       └── local_transit_graph_engine.dart
│   ├── isolate_bridge/
│   │   ├── itinerary_dto.dart
│   │   ├── routing_isolate_param.dart
│   │   ├── routing_result_dto.dart
│   │   └── offline_routing_bridge.dart
│   └── presentation/
│       ├── bloc/
│       │   ├── itinerary_filter.dart
│       │   ├── routing_bloc.dart
│       │   ├── routing_event.dart
│       │   └── routing_state.dart
│       ├── controllers/
│       │   ├── i_transit_map_controller.dart
│       │   ├── google_transit_map_controller.dart
│       │   └── osm_transit_map_controller.dart
│       ├── widgets/
│       │   ├── persistent_bottom_sheet.dart
│       │   ├── route_planner_sheet.dart
│       │   ├── search_header_delegate.dart
│       │   ├── mode_filter_chips.dart
│       │   └── itinerary_timeline_view.dart
│       └── screens/
│           └── transit_home_screen.dart
├── test/
│   ├── local_engine/
│   │   ├── webster_delay_test.dart
│   │   ├── spatial_index_test.dart
│   │   └── csa_routing_test.dart
│   ├── security/
│   │   ├── integrity_verifier_test.dart
│   │   └── memory_zeroizer_test.dart
│   ├── presentation/
│   │   ├── bounds_computation_test.dart
│   │   ├── itinerary_filter_test.dart
│   │   └── ui_review_goldens_test.dart
│   └── widget_test.dart
├── tool/
│   └── seed_database.dart
├── web-preview/
│   └── index.html            # standalone Leaflet demo behind the live preview
├── legacy_cpp/               # earlier C++ prototype (GTFS parser, graph builder, engine)
├── docs/ui-review/           # UI review screenshots
├── web/ and windows/         # other Flutter platform folders
└── pubspec.yaml
```

---

## Running and Testing

### 0. Run the App
```bash
flutter pub get
flutter run
```

### 1. Run Tests
```bash
flutter test
```

### 2. Generate Seed Database
```bash
dart run tool/seed_database.dart
```

### 3. Build Production Release (with Obfuscation)
```bash
flutter build apk --release --obfuscate --split-debug-info=./debug_symbols
flutter build ipa --release --obfuscate --split-debug-info=./debug_symbols
```
