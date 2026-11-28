# SMART MESS — Complete Project Folder

**Project title:** Smart Mess: A Low-Cost Food-Waste Measurement and Reduction System for Campus Dining  
**Tagline:** Measure. Understand. Reduce.  
**Course:** 2026CSAE102 — Technology and Sustainability  
**Institution:** Bennett University  
**Team listed in the Milestone 1 proposal:**
- Payas Rai — S26CSEU3269 — Batch 111
- Mohit Thakral — S26CSEU2920 — Batch 106

## Start here

1. Read this file and `PROJECT_STATUS_AND_SUBMISSION_CHECKLIST.md`.
2. Open the working website: `03_Development_and_Source_Code/web_app/index.html` in Chrome, Edge or Safari.
3. Read `01_Planning_and_Problem_Identification/Milestone_1_Campus_Food_Waste_Proposal.pdf` for the original problem definition and project plan.
4. Read `02_Design_and_Architecture/Smart_Mess_Project_Design_Documentation.pdf` for architecture, workflow, data flow, module design and a UI wireframe.
5. Use the test checklist in `04_Testing_and_Demonstration/` before recording the demo.

## Folder map

| Folder | Contents |
|---|---|
| `01_Planning_and_Problem_Identification` | Original Milestone 1 proposal, problem definition, stakeholders, SDGs, rationale and initial measurement plan |
| `02_Design_and_Architecture` | Detailed design document, system architecture diagram and design decisions |
| `03_Development_and_Source_Code` | Standalone website source code, usage notes and technical report |
| `04_Testing_and_Demonstration` | Test plan, static validation evidence, manual test checklist and demo instructions |
| `05_Results_and_Discussion` | What the software prototype demonstrates and what has not been empirically measured |
| `06_Conclusion_and_Future_Work` | Conclusion, limitations, next implementation steps and final report draft |
| `07_Presentation_and_Demo` | 120-second demo script and presentation/video checklist |
| `08_Data_and_Appendices` | Illustrative dataset, data dictionary, proposed collection protocol and feedback/contribution templates |
| `09_Team_and_Project_Management` | Initial responsibilities and blank project log templates |
| `10_References_and_Course_Material` | Course guidelines, course deck and reference list |

## Important implementation truth

The current website is a **front-end software demonstration**. It contains illustrative sample records, manual entry and generated simulated values. It is not connected to a physical load cell, HX711 or ESP32. It does not receive live sensor telemetry and it does not contain real Bennett University waste measurements. No percentage reduction, carbon saving, campus baseline or stakeholder feedback result is claimed in this folder.

The proposed hardware chain remains:

`Load Cell → HX711 → ESP32 → Wi-Fi → Data Storage → Smart Mess Dashboard`

The dashboard stores records in the current browser's LocalStorage. It is not a central multi-user database.

## Before submission

- Verify the official team roster. The supplied Milestone 1 proposal lists two members, while the course guidelines state a team size of 3–5 students. Confirm with the course instructor/LMS whether the registered team has changed or whether another member needs to be recorded.
- Add actual screenshots or a screen recording after personally running the website in your browser. No fabricated field photos or stakeholder feedback are included.
- Complete the manual testing checklist and update the status based on tests actually performed.
- Add genuine campus measurements only after permission and use of a consistent measurement method.
- Add the final presentation deck and recorded video when available. A 120-second script is included; a recorded video is not included in this folder.
- Update the contribution log based on work actually completed by each member.

## Open the prototype

Double-click `03_Development_and_Source_Code/web_app/index.html`. No build step or package installation is required. The app uses browser LocalStorage for persistence and can work without a backend.
