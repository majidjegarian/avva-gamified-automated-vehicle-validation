# AVVA: Gamified Validation of Automated Vehicles

[![demo video](https://img.shields.io/badge/demo-video-red?logo=youtube&logoColor=white)](https://drive.google.com/file/d/18HfFng4xKuSdPBbFHd4FZR8LD1e7wW7-/view?usp=sharing)
[![paper: IAVVC 2024](https://img.shields.io/badge/paper-IAVVC%202024-b31b1b)](https://doi.org/10.1109/IAVVC63304.2024.10786398)
[![role: co-lead AVVA](https://img.shields.io/badge/role-co--lead%20AVVA%2C%202023%E2%80%932024-0a7d5a)](#my-role)
[![role: lead ValKIT](https://img.shields.io/badge/role-lead%20ValKIT%2C%202024-0a7d5a)](#valkit-conflict-detection-on-a-shared-validation-platform)

[![project management](https://img.shields.io/badge/project%20management-requirements%20%7C%20roadmap%20%7C%20sprint%20planning-6f42c1)](#my-role)
[![team](https://img.shields.io/badge/team-6%20developers-1f6feb)](#team)
[![partners](https://img.shields.io/badge/partners-KIT%20IPEK%20%7C%20KIT%20KASTEL%20%7C%20SRH%20Heidelberg-555)](#team)
[![Unreal Engine 5](https://img.shields.io/badge/Unreal%20Engine%205-multiplayer-0E1128?logo=unrealengine&logoColor=white)](#game-design)
[![ASAM OSI](https://img.shields.io/badge/ASAM-OSI%20export-555)](#critical-scenario-detection-and-export)
[![gamification](https://img.shields.io/badge/gamification-crowdsourced%20scenarios-F5A623)](#the-idea)

A video game that looks and plays like an open-world driving game, but whose missions are designed to provoke rare and critical traffic situations. A backend detects these situations during play and records them as scenarios for the validation of automated vehicles.

**[Watch the demo video](https://drive.google.com/file/d/18HfFng4xKuSdPBbFHd4FZR8LD1e7wW7-/view?usp=sharing)** (4 min): the city, the mini-games, multiplayer, weather and time of day, a detected and recorded scenario, and its export to a simulation tool.

![Ambulance mini-game](docs/images/ambulance_minigame.jpg)

## Highlights

- **Project leadership.** Co-led AVVA from June 2023 to December 2024 at the Institute of Product Engineering (IPEK), Karlsruhe Institute of Technology (KIT). Together with the second project lead, I shaped the concept, requirements, roadmap and sprint planning, and supervised the developers. [My role](#my-role)
- **Product concept.** Turned a validation problem (critical scenarios are rare on real roads) into a game: players are entertained, and the gameplay produces the data. [The idea](#the-idea)
- **Team building.** The development team grew out of bachelor theses we defined and supervised; the strongest students were then hired as student research assistants and stayed on the project for two years. [Team](#team)
- **Follow-up project.** Led ValKIT (2024), a KIT-funded project of IPEK and KASTEL (Institute of Information Security and Dependability) that used AVVA as the shared environment for conflict detection. [ValKIT](#valkit-conflict-detection-on-a-shared-validation-platform)
- **Research.** Published at the IEEE International Automated Vehicle Validation Conference (IAVVC 2024). [Publication](#publication)

## My role

| Period | Project | Role |
| --- | --- | --- |
| 06/2023 – 12/2024 | AVVA | Co-lead |
| 01/2024 – 12/2024 | ValKIT | Project lead |

I did not write the game code. AVVA had two project leads, and we did this work together: deciding what AVVA should be, why, and in which order it gets built.

- **Requirements and game concept.** Which situations the game must provoke, which roles and missions do that while staying fun, and which data the backend must record.
- **Roadmap and milestones.** From a single-player prototype on a proving-ground map to a multiplayer city with mini-games, critical-scenario detection and export.
- **Sprint and task planning.** Breaking the roadmap into tasks for the developers and reviewing the results.
- **Supervision.** Defining and supervising the bachelor theses the team started with, then guiding the same developers as student research assistants.
- **Coordination.** Working with SRH University Heidelberg (School of Information, Media and Design) on the development side, and with KASTEL in ValKIT.

## The idea

Automated vehicles have to be validated on critical and rare situations: an emergency vehicle forcing a decision, a pedestrian stepping out, a driver breaking a rule to avoid a worse outcome. These situations are rare on real roads, and writing them by hand for a simulator is slow and limited by the imagination of the test engineer.

AVVA (Automated Vehicle Validation) gets them from people instead. To the player, AVVA looks like a popular open-world driving game. Its missions, however, are designed so that critical situations arise naturally, for example when one player rushes an ambulance through the city while others are busy with their own tasks. Players interact with each other, not only with scripted traffic, so the resulting behavior is closer to real driving than pre-planned scenarios.

![AVVA concept](docs/images/avva_concept.png)

## Game design

AVVA is built with Unreal Engine 5.

- **Environment.** The map started from the ZalaZONE automotive proving ground. Because a proving ground alone is not engaging, it was extended with city blocks, residential areas, buildings, street furniture and modified road layouts.

  ![ZalaZONE original and modified](docs/images/zalazone_original_vs_modified.jpg)

- **Dynamic conditions.** Weather (including wet and snowy roads that change vehicle handling), time of day, roadworks and detours.

  ![Weather and lighting](docs/images/weather_and_lighting.jpg)

- **Game modes.** *Freeroam*, with no objective, for spontaneous interaction, and three mini-games with specific missions. In the ambulance mini-game, one player must reach a patient under time pressure while another player collects diamonds and has to clear the road for the ambulance.
- **Multiplayer and roles.** Several players share the same world and mini-games, as ordinary drivers, emergency responders or pedestrians.

  ![Multiplayer overview](docs/images/multiplayer_overview.jpg)
  ![Player views](docs/images/multiplayer_player_views.jpg)

- **Motivation.** Rewards such as vehicle tuning, paint and avatar customization keep players coming back.
- **Reusable core.** Scenario recording and UI elements are shared by all mini-games, so new mini-games can be prototyped quickly.

## Critical-scenario detection and export

While the game runs, a backend watches for critical situations. When one occurs, the scenario is detected and recorded ("Scenario detected … Recorded!"), so the dataset grows while people play. Recorded scenarios are exported as an Open Simulation Interface (OSI) stream and can be re-simulated in other tools, such as VIRES Virtual Test Drive.

![A detected and recorded scenario](docs/images/scenario_detected.jpg)
![Export from Unreal Engine to VIRES Virtual Test Drive](docs/images/export_unreal_to_vtd.jpg)

The resulting scenarios can be used to validate ADAS and automated driving functions, to generate sensor data, and as input for scenario generation.

## ValKIT: conflict detection on a shared validation platform

*Collaborative virtual validation platform for ADAS/AD at KIT*, January to December 2024. A KIT-funded project of IPEK and KASTEL, which I led.

As vehicles become more automated, they act as part of a system of systems, and validating their interactions with other road users and infrastructure becomes the hard part. Integrating all the components of a virtual validation platform is more than one researcher can do. ValKIT therefore set out to build a common, open and modular virtual validation platform at KIT, with swarm testing (many participants in the same virtual environment) as a core feature.

Objectives:

- A versatile virtual platform for the development and validation of mobility systems such as automated vehicles, and for creating load spectra and user scenarios.
- Swarm tests and collaborative work in the shared virtual environment.
- Two use cases that show the potential of the platform:
  - **Collecting and analyzing conflict scenarios.** A conflict is a state in which an agent, human or automated, cannot choose any action (turning, accelerating, braking …) without violating a rule.
  - **Creating critical conflict scenarios through gamification** in the shared environment, followed by automated resolution or teleoperation in AR/VR/MR.

AVVA was the environment for these use cases. The approach published at IAVVC 2024 translates game scenes into an abstract traffic model, in which conflicts can be reasoned about formally:

1. **Conflict identification.** If many players break a safety or traffic rule in the same situation (for example, driving onto the sidewalk to let an ambulance pass), that situation is a candidate conflict.
2. **Conflict resolution.** In the abstract model, the conflict is modeled as a game between traffic agents, and resolution strategies are winning strategies that are always safe and eventually reach their goal.
3. **Evaluation.** Several safe strategies can be compared by other criteria, such as time or cost. Playing them in AVVA next to human players shows whether they are realistic, and also exposes structure the abstract model is missing.

## Status

AVVA is a proof of concept, and the demo video shows the state at the end of 2024. Development continues at IPEK; my involvement ended in December 2024.

## Team

AVVA was developed by six developers from SRH University Heidelberg, School of Information, Media and Design. The work started as bachelor theses that we defined and supervised at IPEK; several of the students were then hired as student research assistants and continued on the project for two years. ValKIT was carried out with colleagues from KASTEL, KIT.

## Related work

AVVA collects critical scenarios from human play. My PhD thesis takes the complementary route and generates scenarios with large language models, from a natural-language request to executable ASAM OpenSCENARIO files:

- [scenario-designer-llm-based-scenario-generation](https://github.com/majidjegarian/scenario-designer-llm-based-scenario-generation): chatbot and abstract scenarios
- [rag-pipeline-llm-based-scenario-generation](https://github.com/majidjegarian/rag-pipeline-llm-based-scenario-generation): retrieval over the ASAM OpenSCENARIO standard
- [rag-evaluation-pipeline-llm-based-scenario-generation](https://github.com/majidjegarian/rag-evaluation-pipeline-llm-based-scenario-generation): benchmark of the retrieval pipeline
- [scenario-compiler-llm-based-scenario-generation](https://github.com/majidjegarian/scenario-compiler-llm-based-scenario-generation): concrete scenarios to OpenSCENARIO files

## Publication

M. Jegarian et al., "Conflict Detection in Automated Vehicle Testing Through Gamification," *2024 IEEE International Automated Vehicle Validation Conference (IAVVC)*, 2024. [doi:10.1109/IAVVC63304.2024.10786398](https://doi.org/10.1109/IAVVC63304.2024.10786398)

```bibtex
@inproceedings{jegarian2024avva,
  author    = {Jegarian, Majid and others},
  title     = {Conflict Detection in Automated Vehicle Testing Through Gamification},
  booktitle = {2024 IEEE International Automated Vehicle Validation Conference (IAVVC)},
  year      = {2024},
  doi       = {10.1109/IAVVC63304.2024.10786398}
}
```

## Acknowledgments

I thank my supervisor Univ.-Prof. Dr.-Ing. Tobias Düser (IPEK, KIT), the development team at SRH University Heidelberg, and our colleagues at IPEK and KASTEL.

## Rights

This repository documents a project; it contains no source code. Images and the demo video show the AVVA demonstrator developed at IPEK, KIT, and are not licensed for reuse.

For questions about the project and its continuation, please contact Univ.-Prof. Dr.-Ing. Tobias Düser (IPEK, KIT).
