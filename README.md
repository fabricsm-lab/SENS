# SENS – Sensor Events for ServiceNow

> Status: concept. The design and the first stories are being prepared; nothing is built yet.

**SENS** is a ServiceNow application that brings the sensors of remote sites into service
management: telecom BSC / BTS sites, data centers, shops, factories, hospitals. Temperature,
humidity, air conditioning, power and UPS, generators and fuel, doors, smoke, water: an alarm
becomes the right incident or field service work order, with the site, its equipment and the
services at risk, before the failure becomes an outage.

## What we want to achieve

- **Act before the outage**: when the air conditioning of a site stops, know how long until
  the equipment overheats, and send a technician in time.
- **One alarm, one incident**: the alarms of a site are correlated into one root cause, not
  dozens of tickets.
- **Context from the first second**: every alarm carries its site, the equipment and the
  services and customers that depend on it.
- **Help the platform, do not replace it**: the monitoring tools raise the alarm; SENSE adds
  the business context and drives incidents, changes and field service.
- **Safe by design**: read-only by default; actions on a site only from an allowed list,
  approved when required, and audited.

## What it will offer

### Sites and sensors

- Sites, sensors, sensor types and thresholds, linked to the CMDB: the site as location,
  sensors and equipment as CIs, services and customers on the site.
- Sensor inventory synchronized from the gateways; silent sensors detected.

### Alarms and incidents

- Alarms with site, sensor, values and root cause.
- One incident per site and root cause, created or updated; priority from the time to impact
  and the services affected; resolved when the site is back to normal.
- Optionally, alarms sent as events to the Event Management of the platform.
- Sites in a planned change window: alarms held and attached to the change.

### Field service

- Work order from an alarm, with the site, the equipment and the skills needed, updated with
  the sensor values until the site is back to normal.
- Closure only when the sensors of the site are back to normal.
- Safe actions from an allowed list (backup cooling on, non-critical load off), executed and
  reported on the incident and the work order.

### Prevention and energy

- Predictive maintenance: runtime of compressors and generators, temperature drift, abnormal
  consumption → a maintenance work order before the failure.
- Energy consumption and cost per site, trends and reports for FinOps.

### Workspace

- Map and list of sites with their state (normal, warning, alarm, maintenance).
- Site page: sensors, last values, alarms, incidents, work orders, changes.
- Dashboards: alarms per site and type, time to restore, sites most at risk.

## How it works

```
 Sensors / gateways  →  Pontis (MQTT, SNMP; thresholds, time to impact, correlation)
                              │  events only, raw telemetry stays on the node
                              ▼
                        CIF profile  →  SENSE  →  incident, change, work order
```

- **[Pontis](https://github.com/fabricsm-lab/Pontis)** receives the sensor data near the
  sites (MQTT, SNMP), applies the rules on the node and sends only events.
- **[CIF4SNOW](https://github.com/fabricsm-lab/CIF4SNOW)** carries the events and the actions
  as integration profiles.
- **SENSE** holds the sites, the rules, the alarms and drives incidents, changes and Field
  Service Management.

A version for BMC Helix, on [CIF4HELIX](https://github.com/fabricsm-lab/CIF4HELIX), can
follow later.

## Contributing

Read the [common rules of FabricSM Lab](https://github.com/fabricsm-lab#contributing) first. The
`CONTRIBUTING.md` of this repository will follow when the development starts.
