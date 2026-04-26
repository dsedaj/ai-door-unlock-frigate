# AI Door Unlock with Frigate + Home Assistant + Dahua Doorbell

## What it does

Automatically unlocks a door using a Dahua doorbell when a known face is detected near the entrance.

False triggers from street movement are filtered using Frigate object `area` as a distance proxy.

Optional: announce the unlock on Google Nest Mini during daytime.

---

## Devices & Stack

- Dahua IP Villa Outdoor Station DHI-VTO3211D-P4-S2
- Electric lock YS-134ELK
- Ubuntu + Docker
- Home Assistant
- Frigate 0.17
- MQTT / Mosquitto
- Google Nest Mini (optional)

---

## Important first step

Before configuring Frigate or Home Assistant, test that the Dahua door unlock URL works.

Open this in a browser:

```
http://USERNAME:PASSWORD@DOORBELL-IP-ADDRESS/cgi-bin/accessControl.cgi?action=openDoor&channel=1
```

If this does not unlock the door, nothing else will work.

---

## Frigate setup

Enable face recognition:

1. Open Frigate
2. Go to **Settings → Enrichments**
3. Enable **Face Recognition**
4. Upload face images
5. Assign names to the faces

These names are later used by Home Assistant through the Frigate sensor, for example:

```
sensor.doorbell_last_recognized_face
```

---

## How to find the correct min_area

1. Open Frigate UI
2. Enable debug view or bounding boxes
3. Observe the `area` value when:
   - a person is far away (street)
   - a person is near the door

### Example observations

- Far away: `10000 – 25000`
- Near door: `40000 – 80000`

Set `min_area` slightly below the closest valid value.

### Example

```yaml
min_area: 38000
```

---

## Lessons learned

- Zones alone were not enough
- Motion masks can interfere with detection behaviour
- `min_area` was the most important filter
- Object area can be used as a practical distance proxy
- Home Assistant automations should include a cooldown to prevent repeated door unlocking
- Test the Dahua unlock URL before building the automation

---

## Safety note

Use carefully and consider additional safeguards:

- Limit known faces
- Add cooldown
- Use time restrictions
- Monitor logs
- Keep manual unlock options available
