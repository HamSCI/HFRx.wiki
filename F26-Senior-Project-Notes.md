This page is used to keep track of project planning and notes for the F26 senior project to deploy an HFRx station at CWRU Farm.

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
        Docs—About                        :docabout, 2026-09-15, 7d
        Docs—Mat'ls                     :docmatls, after docabout, 7d
        Docs—Build                     :docbuild, after docmatls, 14d
        Docs-Software                     :docsoft, after docbuild, 7d
        Docs—Antenna                     :doctenna, after docsoft, 7d
        Docs—Admin                     :docadmin, after doctenna, 7d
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

Heathkit documentation example: https://www.vintage-radio.info/download.php?id=24