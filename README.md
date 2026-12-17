<div align="center">

<img src="static/images/OSG-Q3-bg-trans.png" alt="OSG-Q3 logo" height="96">

# OSG-Q3: Robust OpenSCENARIO Generation with Advanced Strategies on Large Language Models

**Tran Cao Tri Doan**<sup>1</sup> · **Huy Tran**<sup>1</sup> · **Dac Hoang Phu Nguyen**<sup>1</sup> · **Duc Dung Nguyen**<sup>1,†</sup>

<sup>1</sup> AITech Lab, Ho Chi Minh City University of Technology, VNUHCM, Vietnam<br>
<sup>†</sup> Corresponding author

[![Conference](https://img.shields.io/badge/EAI%20AICON-2026-1e90ff?style=flat-square)](https://aicon-conf.eai-conferences.org/2026/)
[![Paper](https://img.shields.io/badge/Paper-coming%20soon-lightgrey?style=flat-square&logo=readthedocs&logoColor=white)](#citation)
[![Project Page](https://img.shields.io/badge/Project-Page-2ea44f?style=flat-square&logo=githubpages&logoColor=white)](https://adml4u.github.io/OSG-Q3/)
[![Code](https://img.shields.io/badge/Code-GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ADML4U/OSG-Q3)
[![Simulator](https://img.shields.io/badge/Simulator-esmini-orange?style=flat-square)](https://github.com/esmini/esmini)
[![Standard](https://img.shields.io/badge/ASAM-OpenSCENARIO%20%7C%20OpenDRIVE-blueviolet?style=flat-square)](https://www.asam.net/standards/)

<img src="static/gifs/football-kid-merged.gif" alt="Generated scenario: a kid chases a ball into the road and the ego car swerves into the next lane" width="80%">

<sub>The ego car is driving at 40 km/h in the middle lane. A kid drops a ball and runs after it into the road, so the ego car swerves left into the next lane, right in front of a car coming up from behind at 68 km/h, and gets hit.</sub>

</div>

---

## Abstract

Advanced Driver Assistance System (ADAS) testing is a critical process for validating driving functions before deployment. This process requires practitioners to transform natural language scenario descriptions into standardized formats for simulation. However, manual creation of executable scenarios is often laborious, complex, and time-consuming. Direct Large Language Model (LLM) application frequently fails due to syntax errors and hallucinations.

In this work, we propose **OSG-Q3**, a simulator-aware LLM-based framework that generates a structured JSON representation through context-acquisition tools and then deterministically converts it into standardized scenarios. To ensure rigorous evaluation, we introduce a criteria-based benchmark of 162 collected ADAS test cases written in natural language, covering multiple ADAS functionalities.

On the 32 held-out test scenarios, OSG-Q3 improves Sonnet 4.6 scenario success from **6.2%** to **25.0%** and criteria success from **36.0%** to **61.6%**, compared with direct OpenSCENARIO generation. Within OSG-Q3, fine-tuning Qwen3-4B raises scenario success from **15.6%** to **34.4%**. These results highlight the benefits of simulator-aware structured generation and fine-tuning for compact models.

**Keywords:** ADAS testing · scenario generation · large language models · intermediate scenario representation · checklist evaluation

## Background

[esmini](https://github.com/esmini/esmini) executes scenarios described in **OpenSCENARIO** (`.xosc`), which specifies entities, maneuvers, and triggers, and references an **OpenDRIVE** (`.xodr`) road network. A generated scenario must therefore be schema-valid and consistent with the map topology and the simulator's asset catalogs.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="static/gifs/xosc-scroll.gif" alt="Scrolling through an OpenSCENARIO XML file"><br>
      <b>OpenSCENARIO</b> (<code>.xosc</code>)<br>
      <sub>Scenario description</sub>
    </td>
    <td align="center" width="50%">
      <img src="static/gifs/Town07SISignals-map-tour-explained-en.gif" alt="Annotated tour of the Town07 OpenDRIVE road network"><br>
      <b>OpenDRIVE</b> (<code>.xodr</code>)<br>
      <sub>Road network (Town07)</sub>
    </td>
  </tr>
</table>

## Method

<div align="center">
  <img src="static/images/OSG-Q3%20Framework.png" alt="Overview of the OSG-Q3 framework" width="90%">
</div>

OSG-Q3 separates **scenario reasoning**, **simulator-specific context acquisition**, and **XML synthesis**:

1. **Context acquisition.** Given a natural-language ADAS requirement, an LLM-based agent may call simulator-aware tools to query available maps, road topology, lane configurations, and catalog assets.
2. **Structured generation.** The agent produces a structured JSON representation of the scenario semantics instead of a monolithic, error-prone XML file.
3. **Deterministic conversion.** The JSON output is parsed, validated, and converted into OpenSCENARIO XML by a deterministic converter.
4. **Execution and evaluation.** The scenario is executed in esmini, and the resulting trace is converted into an observed checklist that is compared with the expected checklist of the requirement.

## Benchmark and Evaluation

The benchmark contains **162** natural-language ADAS test cases derived from the Euro NCAP Safety Assist protocols, each paired with checklist-style execution criteria (spawn, lane, speed, and interaction metrics).

| Functionality | Subtypes | Share |
| :--- | :--- | ---: |
| ACC | ACC | 22.2% |
| AEB | AEB | 40.7% |
| LSS | ELK | 7.4% |
| | LKA | 6.8% |
| | LDW | 4.9% |
| | LCC | 17.9% |

Scenarios are evaluated as **executable artifacts** rather than text. A scenario passes only when esmini execution completes successfully *and* all expected criteria match; criteria success measures the share of matched criteria, independent of execution completion.

## Results

Held-out test set (n = 32). Training-set results (n = 130) are reported in the paper.

| Approach | Scenario success (%) | Criteria success (%) |
| :--- | ---: | ---: |
| End2End (Sonnet 4.6) | 6.2 | 36.0 |
| OSG-Q3 (Base Qwen3-4B) | 15.6 | 51.2 |
| OSG-Q3 (Sonnet 4.6) | 25.0 | **61.6** |
| OSG-Q3 (Fine-tuned Qwen3-4B) | **34.4** | 60.8 |

## Generated Scenarios in esmini

<table>
  <tr>
    <td align="center" width="25%"><img src="static/gifs/ML4U_ACC_01.03.gif"><br><sub>Adaptive cruise control at 60 km/h</sub></td>
    <td align="center" width="25%"><img src="static/gifs/ML4U_LCC_011.gif"><br><sub>Adaptive cruise control under adverse weather</sub></td>
    <td align="center" width="25%"><img src="static/gifs/ML4U_AEB_032.gif"><br><sub>Lane change for construction ahead</sub></td>
    <td align="center" width="25%"><img src="static/gifs/ML4U_LCC_001.01.gif"><br><sub>Curved road with radius 50 m</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="static/gifs/ML4U_ACC_29.gif"><br><sub>ACC on highway with two vehicles ahead</sub></td>
    <td align="center"><img src="static/gifs/ML4U_AEB_001.02.gif"><br><sub>Stationary car ahead, 75% overlap</sub></td>
    <td align="center"><img src="static/gifs/ML4U_ACC_32.gif"><br><sub>Target vehicle slowing to a stop</sub></td>
    <td align="center"><img src="static/gifs/ML4U_L2_AEB_033.gif"><br><sub>50 m curve with an oncoming car</sub></td>
  </tr>
</table>

## Citation

The paper is published at [EAI AICON 2026](https://aicon-conf.eai-conferences.org/2026/). If you find this work useful, please cite:

```bibtex
@inproceedings{tri2026osgq3,
  title     = {OSG-Q3: Robust OpenSCENARIO Generation with Advanced Strategies on Large Language Models},
  author    = {Tran Cao Tri Doan and Huy Tran and Dac Hoang Phu Nguyen and Duc Dung Nguyen},
  booktitle = {EAI AICON 2026},
  year      = {2026},
  url       = {https://github.com/ADML4U/OSG-Q3}
}
```

## Contact

Correspondence: Duc Dung Nguyen ([nddung@hcmut.edu.vn](mailto:nddung@hcmut.edu.vn)) · First author: Tran Cao Tri Doan ([dtctri.sdh242@hcmut.edu.vn](mailto:dtctri.sdh242@hcmut.edu.vn))

AITech Lab, Ho Chi Minh City University of Technology (HCMUT), VNUHCM, Vietnam.
