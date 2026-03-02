# CMU Undergraduate Data Access & Advantages: Comprehensive Research

## 1. Unique Research Datasets CMU Produces or Hosts

### Robotics Institute (RI) Datasets

- **TartanAir** - A challenging dataset for visual SLAM and robot navigation with photo-realistic simulation data including stereo RGB, depth images, segmentation, optical flow, camera poses, and LiDAR point clouds. Collected in environments with moving objects and various light/weather conditions.
  - URL: http://theairlab.org/tartanair-dataset
  - Source: CMU AirLab (part of RI)

- **CMU Panoptic Studio Dataset** - Massively multiview social motion capture system. 480 synchronized VGA cameras, 31 HD cameras, 10 Kinect II sensors. Captures 3D body keypoint data, 3D face keypoint data, and social interaction recordings.
  - URL: http://domedb.perception.cs.cmu.edu/
  - GitHub: https://github.com/CMU-Perceptual-Computing-Lab/panoptic-toolbox

- **CMU Panoptic Dataset 2.0** - 86 subjects captured with 140 VGA cameras, 31 HD cameras, and 15 IMUs, averaging 6.5 minutes of activities per subject (range of motion, daily living tasks).
  - URL: https://simtk.org/projects/cmupanopticdata

- **OpenPose** - Real-time multi-person keypoint detection for body, face, hands, and foot estimation. Not a dataset per se, but the open-source library (trained partly on Panoptic Studio data) that enables generation of pose data at scale.
  - GitHub: https://github.com/CMU-Perceptual-Computing-Lab/openpose

- **CMU PIE (Pose, Illumination, Expression) Database** - 41,368 face images of 68 people under 13 poses, 43 illumination conditions, and 4 expressions.
  - URL: https://www.ri.cmu.edu/project/pie-database/

- **CMU Multi-PIE Face Database** - 750,000+ images of 337 people recorded in up to 4 sessions over 5 months, under 15 viewpoints and 19 illumination conditions with varying expressions.
  - URL: https://www.cs.cmu.edu/afs/cs/project/PIE/MultiPie/Multi-Pie/Home.html

- **CMU Graphics Lab Motion Capture Database** - Free motion capture data from 140+ subjects performing 2,548 distinct motions (walking, dancing, sports, etc.) in ASF/AMC format (BVH conversions also available).
  - URL: http://mocap.cs.cmu.edu/
  - Kaggle mirror: https://www.kaggle.com/datasets/kmader/cmu-mocap

- **NREC Agricultural Person-Detection Dataset** - Labeled stereo video of people in orchards (oranges, apples) from tractor and pickup truck platforms, with RTK GPS position data.
  - Source: National Robotics Engineering Center (part of RI)

- **AirLab Failure and Anomaly (ALFA) Dataset** - Data collected from autonomous systems to study failures and anomalies in aerial robotics.
  - URL: https://theairlab.org/datasets/

### Machine Learning Department (MLD) Datasets

- **MOMENT Time Series Foundation Models & Time Series Pile** - Pre-trained foundation models for time series analysis (forecasting, classification, anomaly detection, imputation). Models and the "Timeseries-PILE" training dataset available on HuggingFace.
  - HuggingFace: https://huggingface.co/AutonLab
  - Source: Auton Lab (joint RI/MLD)
  - GitHub: https://github.com/moment-timeseries-foundation-model

- **Open Images Dataset (V4-V7)** - Collaborative effort between Google, CMU, and Cornell. ~9 million images, 16M bounding boxes for 600 object classes, image-level labels, object bounding boxes, visual relationships, instance segmentation masks, and localized narratives.
  - URL: https://storage.googleapis.com/openimages/web/factsfigures.html

### Language Technologies Institute (LTI) Datasets

- **CMU Pronouncing Dictionary (CMUdict)** - Open-source machine-readable pronunciation dictionary for North American English. 134,000+ words mapped to ARPAbet phoneme pronunciations. The standard dataset for speech recognition (CMU Sphinx) and synthesis (Festival).
  - URL: http://www.speech.cs.cmu.edu/cgi-bin/cmudict
  - GitHub: https://github.com/cmusphinx/cmudict
  - PyPI: https://pypi.org/project/cmudict/

- **CMU-MOSI (Multimodal Opinion Sentiment Intensity)** - 2,199 opinion video clips annotated with sentiment intensity [-3, 3], subjectivity labels, per-frame visual features, and per-millisecond audio features. Standard benchmark for multimodal sentiment analysis.
  - URL: http://multicomp.cs.cmu.edu/resources/cmu-mosi-dataset/

- **CMU-MOSEI (Multimodal Opinion Sentiment and Emotion Intensity)** - Largest multimodal sentiment analysis dataset: 23,500+ sentence utterance videos from 1,000+ YouTube speakers. Annotated for sentiment and emotions.
  - URL: http://multicomp.cs.cmu.edu/resources/cmu-mosei-dataset/

- **Social-IQ** - Benchmark for artificial social intelligence: questions and answers for social media videos with naturalistic interpersonal interactions.
  - Source: CMU MultiComp Lab

- **CMU Multimodal Data SDK** - Python SDK for loading and time-aligning data from multiple modalities (vision at 30fps, audio, text at variable frequencies).
  - GitHub: https://github.com/CMU-MultiComp-Lab/CMU-MultimodalSDK

- **LTI Catalogue** - Centralized registry of NLP resources, datasets, and statistics produced by CMU's Language Technologies Institute.
  - URL: http://catalogue.lti.cs.cmu.edu/

### Other CMU Datasets

- **CMU Common Cold Project** - Aggregated data from 5 prospective viral-challenge studies conducted over 25 years on healthy adults (ages 18-55). Includes British Cold Study, three Pittsburgh Cold Studies, and Pittsburgh Mind-Body Center Cold Study.
  - URL: https://www.cmu.edu/common-cold-project/data/index.html
  - KiltHub: https://kilthub.cmu.edu/articles/dataset/Aggregated_Cold_Study_Studies_1-5_/5146171/1

- **KiltHub** - CMU's institutional repository (built on FigShare) for research data and scholarly outputs. Open access to datasets from all CMU departments.
  - URL: https://kilthub.cmu.edu/
  - Guide: https://guides.library.cmu.edu/kilthub

- **CMU S&DS Data Repository** - Curated statistical datasets from the Department of Statistics & Data Science.
  - URL: https://cmustatistics.github.io/data-repository/

---

## 2. CMU's Relationship with UPMC and Pittsburgh Healthcare Data

### Pittsburgh Health Data Alliance (PHDA)

Formed in March 2015 as a three-way partnership between CMU, University of Pittsburgh, and UPMC.

- **Funding**: $10-20 million/year over six years from UPMC, plus several hundred million dollars in existing research grants across all three institutions.
- **URL**: https://enterprises.upmc.com/phda/

### CMU Center for Machine Learning and Health (CMLH)

- **Founding Director**: Eric Xing, CMU Professor in the Department of Machine Learning
- **Five research areas**:
  1. Big healthcare data analytics
  2. Personalized medicine and disease modeling
  3. Privacy, security, and compliance in big data contexts
  4. Data-driven patient and provider education/training
  5. General frameworks for big data in healthcare
- **URL**: https://www.cs.cmu.edu/cmlh/

### What This Means for Data Access

UPMC is one of the largest healthcare systems in the U.S. with extensive patient data. Through PHDA and CMLH, CMU researchers (and affiliated students) can access de-identified clinical datasets, electronic health records for approved research, and UPMC's commercialization expertise. This is a unique pipeline not available at most universities.

### Auton Lab Healthcare Work

The Auton Lab (part of CMU School of Computer Science/Robotics Institute) has decades of healthcare ML collaboration, working directly with clinicians on clinical AI, anomaly detection, and risk quantification using time-dependent clinical data.
- **URL**: https://autonlab.org/

---

## 3. Industrial/Manufacturing Data in the Pittsburgh Ecosystem

### ARM Institute (Advanced Robotics for Manufacturing)

- **Founded**: 2017 via a $253M DoD grant led by CMU ($80M from DoD + $173M from partner organizations)
- **Location**: Mill 19, Hazelwood neighborhood, Pittsburgh (co-located with CMU's Manufacturing Futures Institute)
- **AI Data Foundry Program**: Developing a national resource to collect and aggregate data for robots working in manufacturing settings, in collaboration with CMU's MFI.
- **URL**: https://arminstitute.org/
- **Robotics Manufacturing Hub**: https://arminstitute.org/robotics-manufacturing-hub/

### CMU Manufacturing Futures Institute (MFI)

- **Location**: Mill 19 (265,000 sq ft complex)
- **MFI Partner Program** (launched Jan 2023): Connects CMU faculty, students, and staff with industry, government, academic, and nonprofit partners for advanced manufacturing research.
- **URL**: https://engineering.cmu.edu/mfi/mill19/index.html
- **Partnerships**: https://engineering.cmu.edu/mfi/partnerships/index.html

### NREC (National Robotics Engineering Center)

- Part of CMU's Robotics Institute
- 25+ years developing robots for agriculture, mining, defense, energy, and manufacturing
- Specific sectors with data: autonomous agricultural equipment, coal mining operator assistance, autonomous mining vehicles
- **URL**: https://www.nrec.ri.cmu.edu/

---

## 4. CMU SEI (Software Engineering Institute) Data Advantages

### CERT Vulnerability Notes Database

- **3,500+ vulnerability notes** affecting 2,300+ vendors
- Data from 1998 to present
- **URL**: https://www.kb.cert.org/vuls/

### CERT Vulnerability Data Archive

- Nearly all non-sensitive vulnerability data collected by CERT/CC since May 1998
- Published on GitHub as open data
- **GitHub**: https://github.com/CERTCC/Vulnerability-Data-Archive
- **Tools**: https://github.com/CERTCC/Vulnerability-Data-Archive (companion tools repo)
- **Note**: Data since June 2020 available via VINCE API

### Insider Threat Test Dataset

- Synthetic insider threat test datasets with both background and malicious actor data
- SEI maintains a database of 3,000+ real insider incidents for characterizing insider threat patterns
- **URL**: https://www.sei.cmu.edu/library/insider-threat-test-dataset/

### Cyobstract

- Open-source Python tool for extracting artifacts from free text in incident reports, threat assessments, and other cybersecurity sources
- **Source**: CERT Division of SEI

### CERT Applied Data Science for Cybersecurity

- Courses teach ML/AI techniques for cybersecurity data analysis using NetFlow, malware, and digital forensics data
- **URL**: https://www.sei.cmu.edu/credentials/cert-applied-data-science-for-cybersecurity-professional-certificate/

---

## 5. City of Pittsburgh / Allegheny County Public Data

### Western Pennsylvania Regional Data Center (WPRDC)

The primary open data portal for the region, a project of University of Pittsburgh's UCSUR, City of Pittsburgh, and Allegheny County.

- **Main Portal**: https://data.wprdc.org/dataset/
- **GitHub**: https://github.com/WPRDC
- **Tools**: https://tools.wprdc.org/
- **API**: CKAN-based API with full documentation

### Specific Dataset Categories Available

| Category | Examples |
|----------|----------|
| **Public Safety** | Police blotter logs, arrest data, fire incidents |
| **Property & Real Estate** | Parcel boundaries, property characteristics, sales data, tax liens, foreclosure data |
| **Transportation** | Transit performance, bike-sharing data, traffic counts |
| **Health** | County hospital data, de-identified insurance data for chronic conditions, public health indicators |
| **Housing** | Tenure and vacancy information for county properties |
| **Land Use** | Zoning, land use classifications |
| **Environmental** | Air quality predictions, temperature inversion forecasts |
| **Geographic/GIS** | Address points, street centerlines, parcel boundaries |

### Additional GIS Portals

- **Allegheny County GIS Open Data**: https://openac-alcogis.opendata.arcgis.com/
- **City of Pittsburgh GIS**: https://pghgishub-pittsburghpa.opendata.arcgis.com/
- **Pennsylvania Open Data Portal**: https://data.pa.gov/

---

## 6. Unique Campus Infrastructure That Generates Data

### Mites Smart Building Sensor System

- **314 Mites devices deployed** in TCS Hall at CMU (fully occupied, five-story building)
- Each device has **9 sensors** measuring 12 data types: motion, sound, light, vibrations, temperature, humidity, etc.
- Mounted on walls and ceilings of hallways, conference rooms, and offices
- Led by Prof. Yuvraj Agarwal and PhD student Sudershan Boovaraghavan
- Published paper: "Mites: Design and Deployment of a General-Purpose Sensing Infrastructure for Buildings" (ACM UbiComp 2023)
- **URL**: https://dl.acm.org/doi/10.1145/3580865

### EduSense Classroom Sensing

- Classroom sensing fabric for smart campus classrooms
- Research project building instrumented classrooms to collect educational interaction data

### Computational Decarbonization (CoDec)

- **$12 million NSF Expeditions Award** (5 years)
- Study of computational decarbonization of societal infrastructure
- Generating campus-scale energy and building performance datasets

### Surtrac Smart Traffic System

- Developed by CMU RI Prof. Stephen Smith
- Radar sensors and cameras at 100+ intersections in Pittsburgh
- Real-time AI-optimized traffic signal control
- Reduced travel time 25%, braking 30%, idling 40%+
- Licensed to **Rapid Flow Technologies** (CMU spin-off), deployed in 4+ cities
- **URL**: https://www.cmu.edu/metro21/projects/safe-mobility/surtrac_2.0.html

### Autonomous Vehicle Testing Legacy

- **Navlab Program** (since 1984): Series of autonomous vehicles. Navlab 5 drove Pittsburgh to San Diego in 1995 ("No Hands Across America") - 2,850 miles with only 50 miles of human intervention.
- **DARPA Urban Challenge Winner (2007)**: CMU's "Boss" vehicle
- **Argo AI Center for Autonomous Vehicle Research** (2019): $15M, 5-year partnership for perception, 3D scene understanding, simulation, map-based perception, imitation/reinforcement learning
- Pittsburgh streets serve as real-world testing ground with CMU-connected companies: Aurora, Waymo (testing since late 2025), and others

### Pittsburgh Supercomputing Center (PSC)

- Joint center of CMU and University of Pittsburgh
- **Bridges-2** supercomputer available via NSF ACCESS program
- CMU students can access via Andrew ID / XSEDE (now ACCESS) accounts
- HPC resources for AI, big data, and scientific computing
- **URL**: https://www.psc.edu/

### Google IoT Expeditions Award

- CMU led a Google-funded multi-university project to create a robust IoT platform
- Campus used as living laboratory for connected sensors, gadgets, and building systems

### CyLab IoT Research

- Carnegie Mellon CyLab (50+ faculty, 100+ grad students) has dedicated IoT research projects
- Focus areas: trustworthy computing, secure cyber-physical systems, secure home computing
- **IoT Projects**: https://www.cylab.cmu.edu/research/iot/projects.html

---

## 7. Academic Partnerships and Data-Sharing Agreements

### Carnegie Bosch Institute (CBI)

- **Established**: 1990 via significant Bosch endowment
- **30+ year** alliance between CMU and Robert Bosch GmbH
- Bosch Center for AI (BCAI) Pittsburgh lab with $8M+ in CMU research sponsorship
- CMU Prof. Zico Kolter serves as Bosch chief scientist in AI
- **URL**: https://carnegiebosch.cmu.edu/

### Informatica Partnership (2025)

- Strategic partnership with CMU School of Computer Science
- Focus: Generative AI technologies for data management
- **URL**: https://www.informatica.com/about-us/news/news-releases/2025/04/20250417-informatica-and-carnegie-mellon-university-partner-to-drive-innovation-in-generative-ai-for-data-management.html

### Major Corporate Presence on/near Campus

Companies with established research labs or offices adjacent to CMU:
- Apple, Intel, Google, Microsoft, Disney, Meta (Facebook), IBM, General Motors, Bombardier, Yahoo, Uber/Aurora, Tata Consultancy Services, Ansys, Boeing, Robert Bosch, Rand Corporation

### CMU Open Science & Data Collaborations (OSDC)

- Established 2018
- Comprehensive approach to open science: data management, open-source software, cross-institutional collaboration
- CMU Libraries support open data practices including the Cloud Lab
- **URL**: https://guides.library.cmu.edu/researchdatamanagement/opendata

### CMU-Portugal Program

- International research and education partnership
- Includes startup incubation and technology transfer
- **URL**: https://cmuportugal.org/startups-overview/

### Pittsburgh Health Data Alliance

- (See Section 2) - CMU + University of Pittsburgh + UPMC

### Mobility21 / Traffic21

- National University Transportation Center at CMU
- Multi-institution research on smart transportation, connected vehicles, and urban mobility data

---

## 8. CMU Student-Founded Startups That Built Data Moats

### Duolingo (IPO: NASDAQ: DUOL)

- **Founders**: Luis von Ahn (CMU PhD 2005, CMU CS professor) and Severin Hacker (CMU PhD)
- **Data Moat**: The world's largest dataset on language learning behavior (130.2M monthly active users as of Q1 2025). Every learner interaction generates training data for adaptive, AI-driven lesson personalization. No competitor can replicate this volume of learning data.
- **Precursor Data Innovation**: Von Ahn invented reCAPTCHA at CMU (2007), which turned CAPTCHA solving into a data pipeline for digitizing books - the same "human computation" paradigm that underpins Duolingo's crowdsourced data model.
- **Duolingo English Test**: Accepted by 5,500+ institutions globally, generating additional proprietary assessment data.
- CMU was the first academic partner to validate the Duolingo English Test.

### Astrobotic Technology

- **Founded**: 2007, CMU Robotics Institute spin-off
- **Data Moat**: Lunar logistics data from $600M+ in contracts, 60+ contracts including NASA CLPS missions. Proprietary navigation, terrain mapping, and lunar surface data from actual missions and mission planning.
- Sells data, delivers payloads, and performs services on the Moon
- 47,000 sq ft Pittsburgh HQ with Mission Control Center
- **URL**: https://www.astrobotic.com/

### Rapid Flow Technologies (Surtrac)

- **Founded by**: Stephen Smith, CMU RI Research Professor
- **Data Moat**: Real-time traffic flow data from 100+ instrumented intersections in Pittsburgh. Deployed in 4+ cities. The system improves as it collects more intersection-specific traffic pattern data.
- $10.8M DOT grant for expansion

### Aurora Innovation

- **Co-founder**: Chris Urmson (CMU's Red Team / DARPA Grand Challenges)
- **Data Moat**: Acquired Uber ATG's entire autonomous driving dataset and operation ($400M Uber investment, 26% ownership stake). Autonomous driving data from testing in Pittsburgh, SF Bay Area, and Dallas.
- **NASDAQ: AUR**

### OtterTune (now defunct, but illustrative)

- **Co-founder**: Andy Pavlo, CMU Associate Professor of Databaseology
- **Concept**: ML-based automatic database tuning. The data moat was intended to be accumulated database performance profiles from customer deployments.
- **URL**: https://db.cs.cmu.edu/projects/ottertune/

### Broader Ecosystem Statistics

- CMU alumni have founded **2,104 companies**, raising **$150 billion** total
- **30 active unicorns** among CMU alumni-founded companies
- CMU ranks **#1 among U.S. universities without a medical school** in startups created per research dollar since 2007
- **Swartz Center for Entrepreneurship**: https://www.cmu.edu/swartz-center-for-entrepreneurship/
- **CTTEC (Center for Technology Transfer and Enterprise Creation)**: https://www.cmu.edu/cttec/startups/index.html

---

## Summary: What Makes CMU Unique for Data-Driven Ventures

1. **Vertically integrated robotics data pipeline**: From Navlab (1984) through DARPA challenges through Argo AI / Aurora / Waymo testing in Pittsburgh streets, CMU has an unbroken 40-year lineage of autonomous systems data generation.

2. **Healthcare data access via PHDA**: The CMU-Pitt-UPMC triangle provides a rare academic pathway to large-scale clinical data, with $10-20M/year funding and dedicated research centers.

3. **Manufacturing data at scale**: ARM Institute + MFI at Mill 19 are building a national manufacturing robotics data resource, physically co-located with CMU.

4. **Living laboratory campus**: Mites sensors in TCS Hall, EduSense classrooms, and the broader CoDec infrastructure mean CMU's physical campus generates research-grade data daily.

5. **Cybersecurity data monopoly**: SEI/CERT has been the U.S. government's vulnerability coordination center since the 1988 Morris Worm. Their 25+ year vulnerability database and 3,000+ insider incident database are unmatched.

6. **Regional open data**: WPRDC provides hyperlocal Pittsburgh/Allegheny County data that can be combined with CMU's own sensor and research data for unique analyses.

7. **Corporate lab density**: More major tech companies have research presences adjacent to CMU than almost any other campus, creating informal data-sharing opportunities and research collaborations.

8. **Proven startup-to-data-moat pathway**: Duolingo is the canonical example of a CMU-born company that turned human computation research into a $7B+ public company built on a data moat.
