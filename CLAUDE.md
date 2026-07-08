We are building a dashboard card for Home Assistant to show the power flow of a Balkonkraftwerk + Battery.

The card is intended to show an animated display that has entities representing
 - Individual solar panel power
 - Total battery input power
 - Battery charge level
 - Individual battery output power
 - Individual inverter input power
 - inverter output power
 - Battery mode (charge first or charge/discharge)
 - House power
 - Grid consumption (or feed in if negative)

We can use the following open source projects as inspiration:
https://github.com/flixlix/power-flow-card-plus
https://github.com/JuWorkshop/power-flow-card

The first one in particular is excellent but lacks the individual channels for PV1 and PV2.

All entities must be configurable in the card confi using existing home assistant entities.

The integration will be added to home assistant via HACS, using a custom repository link (as per power-flow-card)
