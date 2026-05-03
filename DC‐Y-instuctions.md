# DC-Y build and flight instructions
## Build
- Choose between the avionics bay or crew bay
- Take note that DCY has a split flap on the earth-facing side of the vehicle to allow for roll control during reentry
- There are two engine layouts to chose from, either a single aerospike, or 8 conventional engines, 4 of which are sea-level variants, with the rest being bimodal variants.
- You might have to increase `Mass-Strength Multipler %` to 2 if your are using FAR with RSS
<img src="https://i.imgur.com/N7ykrCd.jpeg" width="700" >
<img src="https://i.imgur.com/FtZ6M8Q.jpeg" width="700" >

> Aerospike engine
<img src="https://i.imgur.com/7H9FV25.jpeg" width="700" >

> Conventional engine layout

## Flight
**I will only be talking about how to fly it with Realism Overhaul, Real Solar System and Ferram Aerospace Research.**

*Highly recommended to use MechJeb and Atmosphere Autopilot*
1. Prepare your flaps. Check the image below to see the recommended values. Please note that the split flap requires `BrakeRudder %` to be about 50 or above to allow for proper yaw control. Once done, deploy your flaps. *Also for some reason FAR likes to make the flap deployment inverted. If that happens to you in flight, click the flap and go to Flp/Splr and invert the value*
<img src="https://i.imgur.com/9XMw8m2.jpeg" width="700" >

> Large flap settings
<img src="https://i.imgur.com/kuQyucJ.jpeg" width="700" >

> Split flap settings

2. If using MechJeb, use Smart A.S.S and set SVEL+ with a pitch of 5°. Let MechJeb hold this attitude until about 70km. *You might want to transfer all the fuel to the main tank assuming you are almost empty.*
3. Once below 70km, switch to Atmosphere Autopilot and disable MechJeb Smart A.S.S. Open the Atmosphere Autopilot module manager and switch to AoA-hold controller. Set AoA to 5° and not more.
4. When below 60km, disable RCS. Hopefully you are stable.
<img src="https://i.imgur.com/VU6HHmw.jpeg" width="700" >

> DCY in stable descent
5. Keep this setting until you are approaching Mach 1. Once below Mach 1 disable Atmosphere Autopilot and enable MechJeb and set it to SVEL- (or UP). Retract the flaps. **This maneuver will not be elegant in the slightest**
6. If you are having trouble flipping, enable RCS and move all the fuel to the main tank.
7. Land in one piece
<img src="https://i.imgur.com/PPwPJFz.jpeg" width="700" >