# ElectroMate — HVAC Duct Cleaning Robot

A robot that climbs vertically through HVAC ductwork — adapting to pipe diameters from 10cm to 30cm, crossing elbow/reducer transitions, and vacuuming dust buildup — built for the **World Robot Olympiad (WRO) 2022, Future Innovators Junior category**, theme "My Robot My Friend."

🥇 **WRO India National Championship 2022** — Gold, Noida
🥈 **WRO International Final, Dortmund, Germany 2022** — Silver (participation), placed **7th of 8** in Future Innovators Junior

## Where this started

This wasn't a competition brief first — it was a conversation. Our school janitor was frustrated about residual debris clogging the ducts he couldn't reach, and that conversation is what we actually built toward. The WRO theme ("My Robot My Friend") gave the project a stage; the janitor gave it a reason.

That mattered more than it sounds, because WRO judges don't just score whether the thing drives — they probe *why it should exist*. We'd gone and interviewed sanitation workers in Mumbai about what duct access actually cost them in time and health risk, and that research is what we leaned on when judges pushed on socio-economic impact, not just engineering specs.

The best version of that feedback loop came after the competition, not during it. Teaching robotics basics at a municipal school in Mumbai, a group of students — including one, Malti, whose parents work in sanitation — heard how the HVAC bot worked and immediately asked whether it could be adapted to clean the underground sewers their parents dealt with by hand. That request reframed what the project was for: not a scored robot, but a template for "whatever dirty, hard-to-reach access problem is in front of you." It's the reason the design docs below spend as much time on *why this geometry* as on *how it climbs*.

## The problem

The average home HVAC duct collects ~20kg of dust a year, raising the risk of airborne disease and a measurable drop in air quality — yet duct cleaning is manual, labour-intensive, and requires shutting a facility down (a full day for an average hospital). ElectroMate is a labour-free robot that navigates the duct network itself, including the hardest-to-reach transition sections, and reports back over a live wireless camera feed.

## How it works

- **W-shaped, 4-module design** with individually driven joints, so the robot keeps wheel contact with the pipe wall at any height, flat (10cm) or fully compressed (30cm) — a transition fit across the whole size range.
- **Bipolar stepper motors** for precise, repeatable 90° turns through elbow joints (replacing an earlier DC-motor prototype that lacked the torque and precision).
- **Toggle-jack height adjustment**: a motor-driven threaded screw with universal joints on each end expands/contracts the modules to grip different pipe diameters.
- **Arduino Pro Mini** as the main controller (13 digital pins — enough for 3 ultrasonic sensors + 3 dual-channel motor drivers), with a second Arduino Nano in master/slave over I2C to get enough GPIO for the full motor count plus the HC-05 Bluetooth module.
- **Bluetooth remote control**: a Logitech wireless camera gives the operator a live feed; a custom HC-05 terminal app (built in MIT App Inventor) sends directional commands.
- **3D-printed diffuser/vacuum attachment** with a coreless high-RPM drone motor and a two-stage filter (large debris, then fine dust).

Full technical write-up, prior-prototype comparisons (EV3, Spike Prime, open-source/sunboard), and the business model are in [`docs/ElectroMate-Final-Report.pdf`](./docs/ElectroMate-Final-Report.pdf).

## Team ElectroMate (Team #1135)

- **Ansh Singh** — Arduino firmware (both boards), written report, script
- **Shubhan Anchan** — diffuser design, chassis, CAD model, presentation
- **Myra Goenka** — presentation, research

## About this repo

This is a documentation repo, not a code repo: the Arduino firmware was Ansh's part of the project and isn't available to publish here. It may be added later if the original source is recovered.

## Contents

- [`docs/ElectroMate-Final-Report.pdf`](./docs/ElectroMate-Final-Report.pdf) — full engineering report (problem research, prototyping history, construction, coding approach, business model)
- [`docs/ElectroMate-Banner.pdf`](./docs/ElectroMate-Banner.pdf) — competition poster/banner
- [`docs/certificates/`](./docs/certificates) — WRO 2021 Participation, WRO 2022 India Gold, WRO 2022 Germany Silver
- [`media/`](./media) — photos from Nationals (New Delhi) and the International Final (Dortmund)
