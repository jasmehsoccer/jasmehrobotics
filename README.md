# Jasmeh Robotics Portfolio

I design and build robotics hardware and experiment with sensing and controls. [View the live portfolio](https://jasmehrobotics.vercel.app/).

## Selected work

- [Adaptive lower-limb exoskeleton](https://jasmehrobotics.vercel.app/projects/adaptive-lower-limb-exoskeleton.html): wearable robotics design and system architecture. The page describes the design, not validated hardware or human-subject results.
- [Reinforcement learning for wearable robotics](https://jasmehrobotics.vercel.app/research/rl-wearable-robotics.html): simulation research on adapting exoskeleton assistance to a user's gait. The site provides a project overview; it does not host the manuscript or study data.
- [Quadruped tactile sensing](https://jasmehrobotics.vercel.app/research/quadruped-tactile-sensing.html): research with Professor Cao at Case Western Reserve University. My [implementation of simulated foot-contact sensing and terrain-adaptive gait control](https://github.com/jasmehsoccer/isaac-wild-go-trial-/commit/5ab5bfda40f2bbea85ea992e4c136f6cdeae4788) builds on the [upstream Isaac-Wild-Go2 framework](https://github.com/Charlescai123/isaac-wild-go2). See the [implementation notes](https://github.com/jasmehsoccer/isaac-wild-go-trial-/blob/main/docs/tactile_sensing_system.md).

## Preview locally

From the repository root, run `python -m http.server 4180 --bind 127.0.0.1` and open <http://127.0.0.1:4180/>. No build step is needed. See [DEPLOYMENT.md](DEPLOYMENT.md) for Vercel settings.

