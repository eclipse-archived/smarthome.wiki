This page serves as a place to gather and define a suitable tag library for Eclipse SmartHome (see https://github.com/eclipse/smarthome/issues/1093).

There are 4 kinds of information, which are used as prefixes for the tags: object, place, property, purpose

# Objects

- Thing
  - BuildingObject
    - Door
    - Window
    - Outlet
    - Bed
    - Table
  - Device
    - Sensor  
    - Actuator
      - LightBulb
   ...

# Places

- Home
- Room
  - Cellar
  - LivingRoom
  - Kitchen
  - Bedroom
  - Bath
  - Office
- Floor
  - GroundFloor
  - FirstFloor
  - Attic
- Corridor
- Garage
- Garden
- Terrace

# Properties

I cannot really think of any required hierarchy here - would the [flat list of categories](https://www.eclipse.org/smarthome/documentation/concepts/categories.html#channel-categories) do here?

# Purposes

- Alarm
  - Fire
  - Leakage
  - Intrusion
- Lighting
  - Illumination
  - Ambience
- Heating
- Presence
  - Vacation
