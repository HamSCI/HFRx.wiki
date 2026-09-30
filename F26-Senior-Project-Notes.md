This page is used to keep track of project planning and notes for the F26 senior project to deploy an HFRx station at CWRU Farm.
<!--
```mermaid
gantt
    title HFRx Project Timeline
    dateFormat YYYY-MM-DD
    section Course Milestones
        Project Plan Presentation        :milestone, 2026-09-14, 0d
        Progress Review 1                :milestone, 2026-09-21, 0d
        Progress Review 2                :milestone, 2026-09-28, 0d
        Midterm Oral Presentation        :milestone, 2026-10-05, 0d
        Progress Review 3                :milestone, 2026-10-26, 0d
        Progress Review 4                :milestone, 2026-11-02, 0d
        Final Report & Intersections     :milestone, 2026-11-11, 0d
        Progress Review 5                :milestone, 2026-11-16, 0d
        Progress Review 6                :milestone, 2026-11-23, 0d
        Final Technical Checkout         :milestone, 2026-11-30, 0d
    section Planning
        Project Concept                  :done, concept, 2026-08-24, 2026-08-28
        Project Definition               :done, definition, after concept, 2026-09-09
        Submit Farm research form        :done, form, 2026-09-03, 1d
        Farm site approval                :done, approval, after form, 2026-09-10
        Develop project plan             :active, plan, 2026-09-07, 7d
        Farm Harvest Festival            :harvest, 2026-09-26, 1d
        K3LR Site Visit                  :k3lr, 2026-10-09, 1d
    section Documentation
        Review current HFRx documentation :reviewdoc, 2026-09-07, 28d
        Prepare and deliver presentations :prespres, 2026-09-14, 28d
        Docs—Mat'ls                     :docmatls, 2026-09-30, 7d
        Docs—Build                     :docbuild, after docmatls, 14d
        Docs-Software                     :docsoft, after docbuild, 7d
        Docs—Antenna                     :doctenna, after docsoft, 7d
        Docs—Tips                     :doctips, after doctenna, 7d
        Docs—About                        :docabout, after doctips, 7d
        Revise HFRx documentation          :updatedoc, after verify, 7d
        Prepare final report               :finalreport, after updatedoc, 7d
    section Hardware
        Procure HFRx components          :procure, after plan, 14d
        Assemble & modify hardware       :hwprep, after procure, 14d
    section Software
        Install & configure OS/BIOS      :osinstall, 2026-09-28, 14d
        Configure WSPRDaemon & register  :swconfig, after osinstall, 14d
    section Integration
        Integrate hardware               :hwint, after hwprep, 7d
        Integrate hw/sw & validate at Sears Lab :hwswint, 2026-10-12, 14d
    section Testing & Verification
        Deploy station at Farm           :deploy, after hwswint, 10d
        Verify station operation & PSWS upload :verify, after deploy, 10d
    section Personnel
        KC unavailable                   :done, 2026-10-15, 5d
```
-->
```mermaid
gantt
    title Reproducible Guide for Personal Space Weather Station Deployment
    dateFormat YYYY-MM-DD
    section Course Milestones
        Project Plan Presentation        :milestone, 2026-09-14, 0d
        Progress Review 1                :milestone, 2026-09-21, 0d
        Progress Review 2                :milestone, 2026-09-28, 0d
        Midterm Oral Presentation        :milestone, 2026-10-05, 0d
        Progress Review 3                :milestone, 2026-10-26, 0d
        Progress Review 4                :milestone, 2026-11-02, 0d
        Final Report & Intersections     :milestone, 2026-11-11, 0d
        Progress Review 5                :milestone, 2026-11-16, 0d
        Progress Review 6                :milestone, 2026-11-23, 0d
        Final Technical Checkout         :milestone, 2026-11-30, 0d
    section Planning
        Project Concept                  :done, concept, 2026-08-24, 2026-08-28
        Project Definition               :done, definition, after concept, 2026-09-09
        Submit Farm research form        :done, form, 2026-09-03, 1d
        Farm site approval               :done, approval, after form, 2026-09-10
        Develop project plan             :done, plan, 2026-09-07, 7d
        Farm Harvest Festival            :harvest, 2026-09-26, 1d
        K3LR Site Visit                  :k3lr, 2026-10-09, 1d
    section Documentation
        Review current HFRx documentation     :reviewdoc, 2026-09-07, 28d
        Define doc requirements & style guide :docreq, 2026-09-28, 2026-10-10
        Capture build log                     :buildlog, 2026-09-28, 2026-11-14
        Prepare and deliver presentations     :prespres, 2026-09-14, 28d
        Docs—Mat'ls                           :docmatls, 2026-09-30, 7d
        Docs—Build                            :docbuild, after docmatls, 14d
        Docs—Software                         :docsoft, after docbuild, 7d
        Docs—Antenna                          :doctenna, after docsoft, 7d
        Docs—Tips                             :doctips, after doctenna, 7d
        Docs—About                            :docabout, after doctenna, 7d
        Revise & release guide v1.0           :release, after wtother, 2026-11-23
        Prepare final report                  :finalreport, after release, 7d
    section Documentation V&V
        Walkthrough—Materials            :wtmatls, after docmatls, 4d
        Walkthrough—Build                :wtbuild, after docbuild, 3d
        Walkthrough—Software             :wtsoft, after docsoft, 3d
        Walkthrough—Antenna              :wttenna, after doctenna, 3d
        Walkthrough—Tips & About         :wtother, after doctips, 3d
    section Hardware
        Procure HFRx components          :procure, after plan, 14d
        Assemble & modify hardware       :hwprep, after procure, 14d
    section Software
        Install & configure OS/BIOS      :osinstall, 2026-09-28, 14d
        Configure WSPRDaemon & register  :swconfig, after osinstall, 14d
    section Integration
        Integrate hardware               :hwint, after hwprep, 7d
        Integrate hw/sw & validate at Sears Lab :hwswint, 2026-10-12, 14d
    section Testing & Verification
        Deploy station at Farm           :deploy, after hwswint, 10d
        Verify station operation & PSWS upload :verify, after deploy, 2026-11-21
    section Personnel
        KC unavailable                   :done, 2026-10-15, 5d
```
<!--
    section Project Milestones
        M1 Components received (Santino)            :milestone, m1, 2026-10-02, 0d
        M2 Doc audit & requirements (Jason)         :milestone, m2, 2026-10-09, 0d
        M3 Materials drafted (Santino)              :milestone, m3, 2026-10-09, 0d
        M4 Lab validation at Sears (Sanika)         :milestone, m4, 2026-10-23, 0d
        M5 Build drafted & walked through (Sanika)  :milestone, m5, 2026-10-23, 0d
        M6 Software drafted (Jason)                 :milestone, m6, 2026-10-30, 0d
        M7 Farm install & Antenna drafted (Santino) :milestone, m7, 2026-11-06, 0d
        M8 7-day unattended upload (Jason)          :milestone, m8, 2026-11-20, 0d
        M9 Guide v1.0 released (Sanika)             :milestone, m9, 2026-11-22, 0d
-->

Heathkit documentation example: https://www.vintage-radio.info/download.php?id=24