This page is used to keep track of project planning and notes for the F26 senior project to deploy an HFRx station at CWRU Farm.

```mermaid
gantt
    title Reproducible Guide for Personal Space Weather Station Deployment - Baseline Plan (Sep 14)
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
        Final Technical Checkout         :milestone, 2026-12-02, 0d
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

## Reproducible Guide for Personal Space Weather Station Deployment - As Executed

```mermaid
gantt
    title As Executed, Fall 2026
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    section Course Milestones
        Project Plan Presentation          :milestone, 2026-09-14, 0d
        Progress Review 1                  :milestone, 2026-09-21, 0d
        Progress Review 2                  :milestone, 2026-09-28, 0d
        Midterm Oral Presentation          :milestone, 2026-10-07, 0d
        Progress Review 3                  :milestone, 2026-10-26, 0d
        Progress Review 4                  :milestone, 2026-11-02, 0d
        Progress Review 5                  :milestone, 2026-11-16, 0d
        Progress Review 6                  :milestone, 2026-11-23, 0d
        Final Technical Checkout           :milestone, 2026-12-02, 0d
        Intersections Poster Session       :milestone, 2026-12-04, 0d
    section Planning
        Project concept and definition     :done, a1, 2026-08-24, 2026-09-09
        Develop project plan               :done, a2, 2026-09-07, 7d
        Farm research form and coordination :done, a3, 2026-09-03, 2026-09-22
        Revise plan for process design     :done, a4, 2026-09-28, 2026-10-05
        Scope reset (redo docs from scratch) :milestone, crit, m1, 2026-10-27, 0d
        Define scope, audience, section map :done, a5, 2026-10-27, 2026-11-03
    section Learning and Fieldwork
        PSWS background (video, papers)    :done, b1, 2026-09-08, 2026-09-22
        Pick up components                 :done, b2, 2026-09-22, 3d
        Antenna assembly case study        :done, b3, 2026-09-28, 2026-10-09
        K3LR site visit                    :done, b4, 2026-10-09, 1d
    section Documentation
        Review and audit existing docs     :done, c1, 2026-09-08, 2026-10-27
        Midterm presentation               :done, c2, 2026-09-28, 2026-10-07
        Archive old content, new sections, sidebar :done, c3, 2026-11-04, 2026-11-07
        Rules and standards page           :done, c4, 2026-11-05, 2026-11-10
        Consolidate content (Dave, Gary, SigMonD) :done, c5, 2026-11-10, 2026-12-01
        Antenna notes and tips             :done, c6, 2026-11-24, 2026-12-01
        Contributing page and versioning   :done, c7, 2026-11-24, 2026-12-01
        v0.1.0 prerelease tagged           :milestone, m2, 2026-12-01, 0d
    section Documentation V and V
        Weekly advisor review of pages     :done, d1, 2026-11-03, 2026-12-01
        Contrast check (WCAG 2.2 AA)       :done, d2, 2026-11-10, 1d
        Cold test with outside reviewer    :done, d3, 2026-12-01, 1d
        Link check and change register     :active, d4, 2026-12-01, 2026-12-03
    section Deliverables
        Poster                             :active, e1, 2026-11-24, 2026-12-04
        Final report                       :e2, 2026-12-01, 2026-12-07
    section Deferred to Future Work
        Deploy station at Farm             :crit, f1, 2026-10-22, 10d
        Verify operation and PSWS upload   :crit, f2, 2026-11-01, 2026-11-21
        Guide v1.0 release                 :crit, f3, 2026-11-23, 1d
```

**Why the schedule changed**
- **Oct 27:** Dr. Collins redirected the work from editing the existing guide to rewriting it from scratch. The section-by-section drafting and walkthroughs in the baseline were replaced by a scope definition, a full site restructure, and consolidation from current sources.
- **Software and deployment:** the configured node PC was not to be modified, and Farm deployment was dropped from this term's scope. Deployment and upload verification are deferred to future work.
- **Release:** the planned v1.0 became the v0.1.0 prerelease (Dec 1), so the poster, report and checkout cite a fixed version while work continues on main.

Heathkit documentation example: https://www.vintage-radio.info/download.php?id=24