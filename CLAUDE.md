# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

OT_RANGE_V2 is a deployable OT/ICS cybersecurity simulation range running entirely in Docker. It models a three-tier industrial network (L1 field devices, L2 field stations, L3 control center) with full traffic mirroring, IDS, and red-team tooling.

## Build & Run

```bash
# Start everything (builds images first)
docker compose up -d --build

# Rebuild a single service
docker compose build <service>
docker compose up -d --no-deps <service>

# Tear down
docker compose down
```

## Service Map

| Service | Zone | IP | Host Port(s) | Purpose |
|---|---|---|---|---|
| `plc_station_a` | L1 | 192.168.10.10 | 8080 | OpenPLC (Modbus :502) |
| `scada_station_a` | L1 | 192.168.10.20 | 1881 | FUXA SCADA for L1 |
| `plc_station_b` | L2 | 192.168.20.10 | 8081 | OpenPLC (Modbus :502) |
| `scada_station_b` | L2 | 192.168.20.20 | 1882 | FUXA SCADA for L2 |
| `viewer3d_station_b` | L2 | 192.168.20.90 | 8090 | Flask + 3D substation viz |
| `scada_central` | L3 | 192.168.30.10 | 1884 | FUXA master control |
| `ews` | L3 | 192.168.30.20 | 6080, 2222 | Engineering workstation (VNC/SSH) |
| `kali_attacker` | L3 | 192.168.30.30 | 6081, 2221, 5000 | Red team workstation (VNC/SSH/Flask) |
| `portal` | L3 | 192.168.30.60 | 3000 | Node.js auth portal |
| `ot_sensor` | L3 | 192.168.30.50 | — | Traffic mirror aggregator |
| `router_r1_r3` | L1+L3 | 10.254 / 30.254 | 1444 | L1↔L3 gateway + IDS |
| `router_r2_r3` | L2+L3 | 20.254 / 30.253 | 1443 | L2↔L3 gateway + IDS |

## Network Architecture

Three isolated bridge networks with explicit routing through gateways:

```
L1 (192.168.10.0/24) ──R1──┐
                             ├── L3 (192.168.30.0/24)
L2 (192.168.20.0/24) ──R2──┘
```

Traffic mirroring flow: R1/R2 use `tc filter` to copy L1/L2 traffic into gretap tunnels (keys 101, 102) → `ot_sensor` receives as `mirror_l1` / `mirror_l2` → merged into `br-mirror` bridge for capture.

## Key Verification Commands

```bash
# Validate port mirroring is active
docker compose exec router_r1_r3 tc filter show dev eth0 ingress

# Capture Modbus traffic on aggregated mirror
docker compose exec ot_sensor tcpdump -ni br-mirror tcp port 502

# Check sensor bridge interfaces
docker compose exec ot_sensor ip link show br-mirror

# 3D viewer health check
docker compose exec viewer3d_station_b \
  python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:8090/api/status').read().decode())"
```

## Critical Design Details

**PLC Auto-Start:** Both PLCs require `Start_run_mode=true` in their SQLite DB. The entrypoints force this via a Python snippet — if a PLC container restarts and Modbus isn't responding, check that the runtime started.

**FUXA Persistence:** FUXA configuration (devices, tags, Node-RED flows) lives in `appdata/` dirs volume-mounted into each SCADA container. Editing FUXA via the web UI writes to these files. `scada_central/appdata/project.fuxap.db` is ~815 MB and tracked in Git LFS.

**SCADA Central Routes:** `scada_central/entrypoint.sh` adds explicit routes to L1 and L2 subnets via the respective routers. If SCADA Central can't reach PLCs, check those routes first.

**Router IDS:** Each router runs Suricata with a Flask-based firewall UI accessible on ports 1443/1444. Rules are ICS-aware.

**Wazuh Agent (EWS):** Pre-registered client keys are embedded in the EWS image to avoid "Duplicate agent" errors on restart. If connecting to a new Wazuh manager, the keys must be regenerated.

## Future Integration Points

- **Hedgehog/Malcolm:** gretap tunnels with keys 101/102 are pre-configured. `br-mirror` is ready for a Hedgehog listener. See `HEDGEHOG_COUPLING_AND_WAZUH.md`.
- **Wazuh Log Paths:** Sensor has bind mounts prepared at `/sensor-logs/suricata`, `/sensor-logs/zeek`, `/sensor-pcap` for Wazuh agent pickup.

## File Locations Worth Knowing

- Portal user store: `portal/data/users.json`
- 3D viewer Modbus mapping: `viewer3d-station-b/backend/modbus_mapping.py`
- Router tc mirror setup: `router1/entrypoint.sh`, `router2/entrypoint.sh`
- Sensor bridge setup: `sensor_l3/entrypoint.sh`
- Kali tooling: `kali-attacker/` (netcarto.py, gen_report.py)
