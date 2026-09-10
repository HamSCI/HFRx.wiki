This page is used to keep track of project planning and notes for the F26 senior project to deploy an HFRx station at CWRU Farm.

```mermaid
gantt
    title HFRx Project Timeline
    dateFormat YYYY-MM-DD
    section Course Milestones
        Project Plan Presentation          :milestone, 2026-09-14, 1d
        Midterm Oral Presentation     :milestone, 2026-10-05, 0d
        Technical Checkout            :milestone, 2026-11-30, 0d
        Final Report                :milestone, 2026-12-02, 0d
        Intersections Presentation     :milestone, 2026-12-04, 0d
    section Planning
        Project Concept      :done, concept, 2026-08-24, 2026-08-28
        Project Definition   :done, definition, after concept, 2026-09-09
        Project Plan         :active, after definition, 2026-09-14, 1d
        Farm Harvest Festival:          harvest, 2026-09-26, 1d
        K3LR Site Visit      :k3lr, 2026-10-09, 1d
    section Build
        Submit Farm research form: done, form, 2026-09-03, 1d
        Procure HFRx components:procurement, 2026-09-14, 15d
        Test components in lab: test, after procurement, 14d
        Deploy station at Farm: deploy, after test, 20d
        Test station: test2, after deploy, 20d
    section Documentation
        Attend HamSCI presentation on OSH: 2026-09-10, 1d
        Review current HFRx documentation: 2026-09-10, 20d
        Update HFRx documentation: after test2, 7d
    section Personnel
        KC unavailable: done, 2026-10-15, 5d
        


```