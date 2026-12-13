# Payload Adaptation on a Low-Cost Robotic Arm

**Yaohao Guo · Independent project · September 2026**

## Research question

Can a fixed pick-and-place motion recover after a payload increase by adjusting only gripper closure and execution timing? I explored this question on a Hiwonder SO-ARM101 with a fixed start and target. The box-and-payload mass increased from approximately 50 g to 400 g.

## Method

1. **Establish a reference motion.** Select a single representative trajectory from 12 accepted teleoperation demonstrations and replay its path.
2. **Adapt two execution parameters.** Use Gaussian-process upper confidence bound (GP-UCB) to propose changes to gripper closure and replay timing while keeping the path geometry fixed.
3. **Evaluate the final setting.** Freeze both parameters before the last two trials. Record when automatic measurements are invalid and use recorded frames to verify placement in those trials.

## Observations

| Stage | Observed outcome |
|---|---|
| Three 400 g baseline trials, with the original setting | 0 of 3 met the automatic success criterion |
| Final adaptation trial | Placement was confirmed from recorded frames. The robot disconnected during retreat |
| Two subsequent trials, with the final setting frozen | Placement was visually confirmed in both trials and the robot completed the return motion. Automatic evaluation measurements were invalid in both trials |

The experiment logs contain 22 attempts and 10 observations used by the optimizer, including three baseline observations. Eight observations used the original automatic measurement and two used amended endpoints.

## What the result supports

This was a small feasibility study on one task and setup. The final setting completed the heavier pick-and-place task in two frozen trials. The operator handled demonstrations, resets and supervision. Changes in measurement, the lack of a randomized comparator and the small evaluation set limit conclusions about reliability and about whether GP-UCB outperforms simpler tuning.

## Related reading

[Beyond initial training: experience-driven continual adaptation in robotic manipulation](https://aei.ewapub.com/article/view/38186) is a separate literature review about how robots learn from experience after deployment.
