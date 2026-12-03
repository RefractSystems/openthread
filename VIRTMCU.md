# VirtMCU OpenThread Showcase & Integration

This repository demonstrates the integration of [VirtMCU](https://virtmcu.com) with OpenThread, running real, unmodified target firmware (`ot-cli-ftd` on Nordic nRF52840) inside continuous integration.

Latest workflow run: [VirtMCU Workflow](https://github.com/RefractSystems/openthread/actions/workflows/virtmcu.yml)

## What VirtMCU Adds Over OpenThread Simulation

Standard OpenThread simulation platforms (like POSIX simulation) execute Thread protocols against synthetic host sockets and OS timing abstractions. While useful for high-level logic, they bypass the silicon hardware drivers and physical bus timings.

VirtMCU provides:
1. **Real Hardware Peripheral Modeling**: Unmodified Nordic SDK and OpenThread firmware execute on virtual ARM Cortex-M4 silicon interacting with cycle-accurate models of the `nrf_802154` radio, TIMER, RTC, CLOCK, and Event Fabric (PPI).
2. **True IEEE 802.15.4 Hardware MAC ACK Timing**: The simulation coordinates radio state machines, IFS, and ACK turnaround timings directly from the nRF radio events and PPI channels, exactly as physical silicon behaves.
3. **Global Simulation Determinism (x2 Bit-Identical)**: Two consecutive runs with the same world USDA topology, guest firmware ELFs, and global seed generate byte-for-byte identical network packets (`sim.pcap`) and UART logs (`console.jsonl`).

## Artifact Guide

Every VirtMCU simulation run produces downloadable, reproducible diagnostic artifacts:
- **`sim.pcap`**: Complete over-the-air IEEE 802.15.4 capture of all transmitted and received RF frames across all nodes.
- **`ieee802154_keys.uat`**: A Wireshark User Adaptation Table (UAT) key file pre-populated with active network keys, enabling Wireshark or `tshark` to decrypt MAC payloads and MLE messages out of the box without manual decryption setup.
- **`console.jsonl`**: Time-synchronized, per-node virtual-time logs capturing all UART inputs and prompt outputs.
- **Session Replay Link**: Interactive visual debugging sessions accessible via `https://virtmcu.com/replay/<token>` (RFC-0028 / T-10026), providing packet inspection, node state timelines, and console playback directly in the browser.

## Declared Scenarios

### ## openthread_nrf52840_attach
Two nRF52840 nodes boot unmodified `ot-cli-ftd`. Node 0 initializes the network and forms a partition as Leader. Node 1 scans, sends an MLE Parent Request, attaches as a Child, and successfully exchanges ICMPv6 echo packets with the Leader.

### ## openthread_commissioning
On-mesh commissioning using DTLS over IEEE 802.15.4. A Commissioner node and a candidate Joiner authenticate using a pre-shared commissioning credential (PSKd), establish network credentials securely over the air, and attach the Joiner to the mesh.

### ## openthread_key_rotation
A 3-node Thread network (Leader, Router, Child) executes an automated network key rotation. The Leader initiates a Pending Dataset containing the new Network Key and a delay timer. When the timer expires across all nodes, the mesh transitions cleanly to the rotated key, confirmed by frame decryption and continued ICMPv6 ping connectivity.

### ## openthread_sed
Sleepy End Device (SED) behavior validation. A child node configures its receiver-off-when-idle operational mode (`mode -`) and sets its poll period. The capture verifies that data request polls occur strictly at the declared virtual-time period while maintaining full connectivity.

## How to Add a Scenario

To add a new scenario:
1. Define a `virtmcu-scenario.usda` OpenUSD manifest with:
   - `def Scope "scenario"`: World topology (`world`), virtual time limit (`timeout_vtime_ms`), and optional `pass_regex`, `fail_regex`, `quantum_ns`, and `grant_policy`.
   - `def Scope "steps"`: Child prims with `node`, `target`, `delivery_vtime_ms`, and `line` or `data` CLI commands delivered at exact virtual times.
2. Run the scenario in CI via `actions/virtmcu-ci`:
   ```yaml
   - name: Run Scenario
     uses: RefractSystems/virtmcu-ci@v1
     with:
       api: ${{ vars.VIRTMCU_API }}
       access-token: ${{ steps.virtmcu.outputs.access-token }}
       scenario: virtmcu-scenario.usda
       firmware: |
         0: ot-nrf528xx/build/bin/ot-cli-ftd
         1: ot-nrf528xx/build/bin/ot-cli-ftd
   ```
