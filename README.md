# Equine Health AI

**Custom model · Custom architecture · Golden Dragon AI Studio**

Developed by **Svetlana Rumyantseva**, Data Scientist / AI Systems Architect.

Equine Health AI is an experimental multimodal AI system for equine health research. It combines a custom horse-shaped anatomical hierarchy, a mesh of sensor relationships, and a virtual nervous system to investigate how multisensor evidence can support regional anomaly localization and recognition of normal states. The model uses a head-rooted custom neural tree, comparing classical and hybrid quantum-simulated feature fusion.

[Project and live demo](https://www.goldendragonai.com/solutions/animal-health) · [Research results](results/benchmark.md) · [Equine knowledge base](knowledge/README.md)

## Research architecture

- Custom anatomical tree (51 computational nodes) and interconnected regional graph, covering head and neck, trunk, and four limbs.
- Computer vision for posture, movement and asymmetry; LWIR surface thermal imaging; four NIR bands; fNIRS HbO / HbR; optional EEG; motion and distance context.
- Virtual nervous-system channels, individual healthy reference, multisensor agreement and calibrated anomaly recognition.
- Matched classical and hybrid quantum-simulator evaluation on synthetic scenarios.

## Current results

Independent simulation evaluation: 1,200 new synthetic scenarios (120 simulated horses, 10 visits each).

| Metric | Classical | Hybrid quantum simulator |
|---|---:|---:|
| Correct region or normal state | 90.92% | 91.58% |
| Correct recognition of normal state | 92.48% | 94.47% |
| Correct anomaly region | 89.97% | 89.84% |

The hybrid improved normal recognition and overall accuracy on this independent synthetic set, while localization was slightly lower. The original held-out set is also reported in the research results. No clinical validity or quantum hardware advantage is established.

## Scope and status

This public repository is the project documentation and knowledge-base hub. The final trained model weights and proprietary implementation are retained privately. Actual horse video supports the concept demo and tracking research; the physiological streams, nerve signals and anomaly labels used in the benchmark are simulated. The system is not a diagnostic or treatment device. Real sensor acquisition, veterinary calibration, clinical validation and full hardware evaluation remain future work.

## Intellectual property

Copyright © 2026 Svetlana Rumyantseva / Golden Dragon AI Studio. **All rights reserved.** The custom architecture, custom model, original research and project materials are proprietary. Public visibility does not grant an open-source license or permission to reuse, reproduce, redistribute or commercialize the proprietary materials beyond applicable law and platform terms. Third-party materials retain their respective rights.

[Golden Dragon AI Studio](https://www.goldendragonai.com/) · [LinkedIn](https://www.linkedin.com/in/svetlana-rumyantseva-ai/)
