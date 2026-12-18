# Aparajith Bhaskar

I'm a chemical engineer in Manchester, UK. I've spent 10 years in pharmaceutical development and manufacturing: two years
of pilot-plant research at Rutgers University, then eight in industry at Perceptive Engineering and Modersys (formerly
SmartFactory Rx, Applied Materials).

My work is where models meet the process. I build mechanistic, data-driven and hybrid models, soft sensors and model
predictive control (MPC). I connect them to real equipment and to process analytical technology (PAT), the in-line
instruments that measure a process as it runs, and I prove them on lab rigs and pilot plants. I've been the technical
lead on more than 10 customer projects, across small molecules, biologics and cell therapy.

## Selected work

All of it is public:

- **Continuous Grignard synthesis (Takeda).** I developed the MPC, which ran closed loop for about 48 hours at up to
  1.5 kg a day, to mimic a manufacturing run. Takeda presented it at the American Institute of Chemical Engineers (AIChE)
  [2024 meeting](https://studio.m-anage.com/aiche/2024/meetingapp.cgi/Paper/692761), with my contribution acknowledged.
- **Multistep API synthesis in flow (Takeda).** I built a soft sensor that fused offline HPLC results with a
  data-driven model and drove an MPC. Acting on a process change went from hours to seconds. Here, API means active
  pharmaceutical ingredient and HPLC means high-performance liquid chromatography.
  ([AIChE 2023](https://proceedings.aiche.org/conferences/aiche-annual-meeting/2023/proceeding/paper/649c-sensor-fusion-and-advanced-process-control-strategies-multistep-synthesis-flow))
- **Hydrogenation process development with the Massachusetts Institute of Technology (MIT) and Takeda.** I designed and built the MPC.
  ([Org. Process Res. Dev., 2026](https://doi.org/10.1021/acs.oprd.6c00149))
- **Fluidized bed drying.** This was a global pharmaceutical company's first advanced process control (APC)
  implementation. An extended Kalman filter estimated moisture in real time, and the standard deviation of the
  particle size span fell by 75%.
  (American Association of Pharmaceutical Scientists (AAPS) [PharmSci360 2025](https://science360.aaps.org/science360/2025/pharmsci360/4184175/claudia.corredor.enabling.advanced.manufacturing.technologies.and.quality.by.html))
- **AZD0837 crystallisation at CMAC.** I developed the MPC in the quality-by-digital-design workflow of CMAC, the UK research centre for continuous manufacturing and advanced crystallisation.
  ([Int. J. Pharm., 2025](https://doi.org/10.1016/j.ijpharm.2025.126343), acknowledged)
- **Continuous tablet press, Rutgers.** I built a 2×2 MPC that outperformed proportional–integral–derivative (PID)
  control on the pilot plant. ([Int. J. Pharm., 2017](https://doi.org/10.1016/j.ijpharm.2017.10.003), lead author)

## What's here

These are projects I work on in my own time, to try out control ideas in the open:

- [**DigitalTwinExperiments**](https://github.com/abhaskar94/DigitalTwinExperiments): plant simulations built from
  published models. Each one has operator screens and an Open Platform Communications Unified Architecture (OPC UA)
  server, so any controller can connect to it the way it would connect to a real plant.
- [**AdvancedProcessControl**](https://github.com/abhaskar94/AdvancedProcessControl): a Python workbench for system
  identification, offline MPC testing and live closed-loop control over OPC UA. It's built against the twins above.
- [**rl-control**](https://github.com/abhaskar94/rl-control): PID and reinforcement learning on an inverted pendulum,
  written from scratch in NumPy. This one is a work in progress.

I use Python, MATLAB and Simulink, the DeltaV and SIMATIC PCS7 control systems, and OPC UA. I finished the
Reinforcement Learning Specialization (University of Alberta) in 2026.

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/aparajithbhaskar/) ·
[Google Scholar](https://scholar.google.com/citations?user=xO7Z7N0AAAAJ)

