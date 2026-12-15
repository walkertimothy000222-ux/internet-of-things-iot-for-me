# Internet of Things (IOT) For Me

A curious, personal reference sheet for connected things—still a work in progress, and very much allowed to have rough edges. Start with a good mood; this is my experimental vault, not a tool manual.

[🎯 The fun to-do sheet](FUN-TO-DO.md)

![A playful field-notes-style map of IoT topics branching from a central connected device](assets/iot-field-map.svg)

## The landscape, at a glance

| | | |
| --- | --- | --- |
| **Things** | Sensors notice; actuators do. | **Connectivity** | Range, power, speed, and compatibility all matter. |
| **Edge** | Local logic can keep useful things working offline. | **Cloud** | Devices and services exchange, store, and present information. |
| **Data** | Telemetry reports; commands request; events call attention. | **Safety & privacy** | Identity, access, updates, and data minimization belong in the design. |
| **Lifecycle** | Power, deployment, upkeep, and end of life count too. | **Open questions** | The map is a starting point, not the territory. |

<details>
<summary>Open the rough-draft map (Mermaid)</summary>

This text sketch is scaffolding only. The finished map may look completely different.

```mermaid
mindmap
  root((IoT))
    Things
      Sensors
      Actuators
      Microcontrollers
    Connectivity
      Wi-Fi
      Bluetooth LE
      Zigbee
      Thread
      LoRaWAN
      Cellular
    Edge and gateways
      Local processing
      Protocol bridging
      Offline behavior
    Cloud and integration
      Ingestion
      Storage
      APIs
      Dashboards
    Data and applications
      Telemetry
      Commands
      Events and alerts
    Security and privacy
      Device identity
      Access control
      Updates
      Data minimization
    Lifecycle
      Power
      Deployment
      Monitoring
      Maintenance
```

</details>

## A note for later

☕ Coffee should be a dollar. I don't know Stripe's terms and conditions by heart, so this is just an idea—not a payment setup.

---

*Personal notes, evolving as I learn. Expect gaps, edits, and the occasional issue.*
