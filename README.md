# Smart Warehouse Safety System

A forklift warning only helps if the person in its path receives it and knows how to respond. In this team case study for CBU4406 (Job Safety and Worker's Health II), we evaluated a proposed camera-based system that warns warehouse workers about forklift–pedestrian near misses through sound, a red visual signal, and a Turkish message on a smartphone.

## What the test data showed

We compared three measures across six conditions: hazards detected, alerts noticed and correctly understood, and false alerts. The first two rates use all 20 hazardous events per condition as their denominator. The false-alert rate uses the 80 non-hazardous events per condition.

| Test condition | Hazards detected | Alerts noticed and understood | False alerts |
| --- | ---: | ---: | ---: |
| All alert channels available | 90% | 85% | 5% |
| Audio alert could not be heard | 90% | 45% | 5% |
| Red and green were hard to distinguish | 90% | 60% | 5% |
| Turkish message was not understood | 90% | 55% | 5% |
| No compatible phone | 90% | 0% | 5% |
| Protective clothing underrepresented in the training data | 60% | 55% | 15% |

The system still detected 18 of 20 hazards when a compatible phone was unavailable, yet none of those hazards led to a warning the worker could understand. Protective clothing exposed a different problem: the system itself missed 8 of 20 hazards and generated three times as many false alerts as in the baseline condition.

## What we recommended

We recommended improving and retesting the system before a wider rollout. Our priorities were to provide company-issued receivers and local warnings, improve detection across protective clothing types, and make warnings easier to understand through vibration, high-contrast symbols, and messages in the worker's chosen language.

We also recommended keeping alert counts out of individual bonus decisions. False alerts, shift conditions, and differences in who can receive or understand a warning make those counts an unreliable measure of individual performance. The report proposes a review and appeal process so workers can challenge incorrect records.

## Project status

The current work is a written evaluation and a management decision memo based on a fictional scenario and course-provided test data. With 20 hazardous events per condition, a single event changes either hazard-based rate by five percentage points. The proposed changes still need to be tested, and their effect on real-world collisions remains unknown.

[Read the team report (PDF)](docs/smart-warehouse-safety-system-report.pdf)
