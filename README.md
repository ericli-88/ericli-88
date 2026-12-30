# Mingen Li

**M.S. in Computer Science at UCLA** · B.A. in Data Science from UC Berkeley

I build and evaluate AI systems for video understanding, robot navigation, and clinical data review. At UCLA, I’m studying how to generate synthetic data that preserves causal relationships.

[Portfolio](https://ericli-88.github.io/) · [LinkedIn](https://www.linkedin.com/in/mingen-li/)

## Machine learning & robotics

**[Video anomaly detection](https://github.com/ericli-88/MLLM-VAD) · NSF REU at UCF**

I built a memory of normal activity for each video so a multimodal model could compare new observations with earlier scenes. The training-free pipeline achieved **81.13% frame-level ROC-AUC** on UCF-Crime, up from 78.32% for LAVAD under the same evaluation protocol.

**[Sidewalk robot navigation](https://github.com/ericli-88/vision-based-autonomous-robot-navigation) · UCLA**

Lower waypoint error didn’t consistently translate into better steering. I fine-tuned ViNT to emphasize lateral error and heading at the final waypoint. On 53 simulated development routes, **completions rose from 5 to 11** and collisions fell from 22 to 13.

[Training code](https://github.com/ericli-88/vision-based-autonomous-robot-navigation/blob/main/train.py) · [Experiment results](https://github.com/ericli-88/vision-based-autonomous-robot-navigation#results) · [Failure analysis](https://github.com/ericli-88/vision-based-autonomous-robot-navigation#failure-analysis)

## AI applications

| Project | What I built |
| :--- | :--- |
| **[Clinical Trial Risk Agent](https://github.com/ericli-88/Clinical-Trial-Risk-Agent)** | A React and Node.js assistant that turns questions into validated, read-only queries. Coordinators can trace findings to source records in a [synthetic demo](https://github.com/ericli-88/Clinical-Trial-Risk-Agent#see-it-work). |
| **[Contract Copilot](https://github.com/ericli-88/Cross-Functional-Contract-Copilot)** | An event-driven TypeScript service that routes contract feedback to four teams, tracks revisions, and skips duplicate reviews when the document is unchanged. |
