# Reinforcement-Learning-Based Stair Climbing on Unitree G1

## Overview

I trained and evaluated a blind, proprioception-only PPO locomotion policy for forward stair ascent on a waist-locked Unitree G1 humanoid in Isaac Lab, using Unitree's RL framework and RSL-RL. The work progressed from simulation training and MuJoCo evaluation to a supervised physical demonstration.

On 19 November 2026, the robot climbed five or six steps of a concrete staircase in each of three or four attempts. All reported attempts completed the ascent, with spotters nearby. The robot drifted to the right on every attempt. These are demonstration results, not a statistically meaningful hardware success rate.

## Objective and observation choice

The objective was to develop a locomotion policy for forward stair ascent on the Unitree G1. The project used proprioceptive observations rather than visual stair perception. This was a practical choice for the project: the G1's LiDAR was mounted high and could not see the ground immediately in front of its feet, and the team needed results quickly. It was not a claim that visual perception is unnecessary for general stair navigation.

## My contributions

Within a collaborative research effort and with mentor guidance, I:

- Worked with the existing pyramid-stairs training environment and the waist-locked G1 configuration.
- Trained and evaluated PPO policies using the RSL-RL implementation.
- Discarded earlier candidate policies that showed unstable posture, insufficient leg lift, or short strides.
- Extended the training setup across stair heights of 8–20 cm and two tread depths, 28 and 34 cm.
- Added a foot-clearance target and a penalty on foot impact force.
- Ran training and evaluated candidate checkpoints at each tested height; an intermediate checkpoint failed at 18 and 20 cm, so I selected the later checkpoint based on the height-by-height tests.
- Evaluated the policy in MuJoCo and ran the physical robot tests.
- Observed and documented the policy's limitations and failure modes.

Much of the stair-project code was developed with AI coding assistance. I set the goals, ran the robot tests, evaluated the results, and decided what to retain. This description distinguishes my work from the underlying frameworks and collaborative project.

## Training and evaluation setup

The final policy was trained in the existing pyramid-stairs environment. The training setup included:

- Stair heights from 8 to 20 cm.
- Tread depths of 28 cm and 34 cm.
- Randomised action latency from 0 to 40 ms.
- Randomisation of hand mass, motor gains, torso centre of mass, and friction.
- The Inspire RH56DFTP hands' added mass, which mattered to the robot's dynamics.

The policy was blind in the sense that it used proprioceptive observations rather than visual stair perception.

## Simulation results

### Baseline MuJoCo tests

On a wide platform with solid risers—the conditions represented in the training setup—the policy reached the top in 10/10 trials at each of five tested heights: 10, 13, 15, 18, and 20 cm. This means ten trials per height, not ten trials total.

### Harsher MuJoCo tests

The harsher test combined:

- 40 ms action delay.
- Leg gains scaled to 85%.
- 2 kg added to the torso.

Under this combined setting, the policy reached the top in:

| Stair height | Successful trials |
|---|---:|
| 13 cm | 10/10 |
| 15 cm | 7/10 |
| 18 cm | 6/10 |

These results describe the specified simulation tests only; they are not hardware success rates.

### Reconstructed lab staircase

The lab's metal staircase had open risers and treads approximately 26–27 cm deep, shorter than the 28–34 cm tread depths used for training. When I reconstructed that staircase in simulation, the recorded results were substantially lower than on the wide, solid-riser platform (including runs recorded as 1–7 successes in 20 trials and 4/10). These were separate tests, not a combined success rate. A version was retrained for the reconstructed staircase, but it has not been tested on the physical staircase.

The difference illustrates a limitation of the original training distribution. It does not establish performance on the lab staircase in hardware.

## Physical demonstration

| Attribute | Observation |
|---|---|
| Robot | Unitree G1, waist-locked |
| Attached hardware | Inspire RH56DFTP hands |
| Test date | 19 November 2026 |
| Stair surface | Concrete |
| Riser height | Approximately 15–16 cm |
| Width | Approximately 80–100 cm |
| Steps climbed | Five or six |
| Attempts | Three or four; all reported attempts completed the ascent |
| Safety | Spotters nearby |

The policy drifted to the right on every hardware attempt. The drift first appeared in simulation, not during training, and its cause has not been isolated. The robot also walked heavily on flat ground. A later fine-tune made the gait noticeably softer on the robot, judged from the sound and impact of the steps.

## Observed limitations

- **Training-distribution gap:** the policy's 10/10 baseline results were obtained on a wide platform with solid risers, not on every staircase geometry.
- **Shorter treads and open risers:** the reconstructed lab staircase was outside the tread-depth range used in training; the retrained version has not been tested on hardware.
- **Directional drift:** rightward drift appeared in simulation and occurred on every reported hardware attempt. Its cause remains open.
- **Flat-ground gait:** the stair gait was heavy on flat ground, although a later fine-tune softened it.
- **Policy transitions:** the robot cannot hand control from a custom policy to its built-in controller without entering damping mode, which causes it to fall. I have been testing transitions between two custom policies; several hardware tests completed without entering damping mode, but a robust transition has not been established.
- **Limited hardware evidence:** three or four supervised attempts demonstrate that the approach can work, not that it is reliable across staircases.

## Research directions

The failures suggest several questions for further study:

1. How can learned locomotion generalise across staircase geometry, especially tread depth and open risers?
2. What additional information could exteroceptive perception provide when a proprioception-only policy encounters unfamiliar stairs?
3. How can a robot safely switch between learned locomotion behaviours for stair ascent and general navigation without falling?
4. How can directional drift and heavy flat-ground gait be measured and reduced through controlled experiments?

These are future research questions, not completed results.

## Scope and disclosure

This case study is a high-level description of work performed in a collaborative research setting. It excludes source code, model weights, internal deployment details, and non-public research artefacts. It should be shared publicly only to the extent permitted by the relevant institution and project supervisors.

The results are specific to the described training and evaluation conditions. No claim is made that the policy solves general stair navigation or is ready for unsupervised deployment.
