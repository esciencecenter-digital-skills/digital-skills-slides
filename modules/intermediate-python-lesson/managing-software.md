---
title: Managing Software
type: slides
order: 6
author: Sander van Rijn
description: "Section 5: Managing and Improving Software"
---

<!-- .slide: data-state="title" -->

<style>

/* Blockquote main style */
.blockquote {
    position: relative;
    font-weight: 800;
    padding: 30px 0;
    width: 100%;
    max-width: 500px;
    z-index: 1;
    margin: 80px auto;
    align-self: center;
    border-top: solid 1px;
    border-bottom: solid 1px;
}

/* Blockquote right double quotes */
.blockquote:after {
    position: absolute;
    content: "”";
    font-size: 10rem;
    line-height: 0;
    bottom: -43px;
    right: 30px;
}

/* Blockquote subheader */
.blockquote h4 {
    position: relative;
    font-size: 1.4rem;
    font-weight: normal;
    line-height: 1;
    margin: 0;
    padding-top: 20px;
    z-index: 1;
}

</style>

# Managing and Improving Software

===

<!-- .slide: data-state="standard 10" -->

## Managing and Improving Software

Software not only needs to be developed, but also managed 

Collaborative platforms are a means of communication and documentation

Estimating the required effort for work items is useful to set priorities

===

<!-- .slide: data-state="standard 10" -->

## Managing a Collaborative Software Project

GitHub provides tools to manage the development process:

- **Issues** to document and streamline future work
- **Mentions & referencing** to connect items and people
- Manage software projects with **project boards**

==

<!-- .slide: data-state="standard 10" -->

## Issues

![alt text](media/github_issues.png)


note:
- Manage bug reports, feature requests and future work with _issues_
  - Use (customizable) labels to categorize issues:
    - "bug",
    - "enhancement",
    - "help wanted",
    - etc.
  - [Example](https://github.com/esciencecenter-digital-skills/NEBULA/issues)

==

<!-- .slide: data-state="standard 10" -->

## Mentions & referencing

![alt text](media/notifications_and_referencing.png)

note:
- _Mentions & referencing_ make it easy to connect items and people
  - Issues, pull requests and comments: #71 (creates a hyperlink and hovering
    shows a popup summary)
  - Collaborators with mentions: @JaroCamphuijsen (sends a notification, by default)

==

<!-- .slide: data-state="standard 10" -->

## Project boards

![alt text](media/gh_projects.png)

note:
- Manage software projects with _project boards_
  - Overview of open issues, current work, planned work, etc.
  - Different views available for backlog, progress board, etc.
  - Combining multiple repositories is possible

===

<!-- .slide: data-state="standard 10" -->

## Assessing Software for Suitability and Improvement

<div style="font-size: smaller;">

- This is about judging other people's software... 
- … but also important for developing our own software 
- Software management plans

</div>

==

<!-- .slide: data-state="standard 10" -->

## "Should we depend on this?"

![alt text](media/questionable_dependency.png)

note:
Checks:
- it has a license! (But not a default open source license)
- How recent was the last commit?
- How many contributors/contributions?
- Clear documentation?
- Releases, tagged versions?
- Public issue tracker?
- Check for all the things you learned in this course

==

<!-- .slide: data-state="standard 10" -->

## *Do to others as you would have them do*
  **- Luke 6:31 NIV**

note:
  - Provide contact information
  - Manage support, for instance with an issue tracker
  - Manage expectations: which platforms? What kind of support? How long?

==

<!-- .slide: data-state="standard 10" -->

## Software management plans
![alt text](media/smp_software_levels.png)

  - https://smp.research.software/
  - 10.5281/zenodo.7038280 

note:
Use software management plans to assess the level of management that is needed for your software.

===

<!-- .slide: data-state="standard 10" -->

## Software Improvement Through Feedback

<div style="font-size: smaller;">

- Estimate time
- Prioritize our work 
- Time boxed sprints

</div>

==

<!-- .slide: data-state="standard 10" -->

## Estimate time
  - How much time do we have to resolve requirements (=issues)?
  - How much overall effort do we have available?
  - How long does each requirement need to resolve?
  - -> done by people doing the actual work; keep learning; do it as a team

==

<!-- .slide: data-state="standard 10" -->

## Prioritize our work 
  - Collaborators, researchers, Principle Investigators are all affected by project and may have different interests
  - MoSCoW method: Must have, Should have, Could have, Won't have ( 60% / 20% / 20% / 0% )

==

<!-- .slide: data-state="standard 10" -->

## Sprints tie these things together
  - Work on agreed prioritized things for a given period (1w-1mo)
  - This can be a continuous process

===
