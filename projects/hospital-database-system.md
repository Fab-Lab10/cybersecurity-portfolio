# Hospital Administration Database System

**Theme:** AI and software · **Type:** Team of four, university project (Top Project Award) · **Year:** 2025
**Skill areas:** [Databases and application development](../SKILLS.md#databases-and-application-development)

## Summary

A multi-user database application for a private hospital's administration, replacing a paper-based system that made it hard to track doctors' fees, medication costs and patient payments. It was built in C# with Microsoft Access by a team of four over eight weeks, following the Waterfall lifecycle. The team won the Unitec Top Project Award in 2025.

## What we did

- Planned the project with a Gantt chart and a risk matrix, and held weekly meetings, including three with the supervisor and three with the sponsor.
- Analysed requirements using use case diagrams and narratives, activity diagrams and class matrices, then designed with sequence diagrams, annotated screen designs, a database design and a deployment diagram.
- Built the application in C# and Visual Studio with a 32-option main menu covering admissions, billing, research, pharmacy and facilities.
- Tested in three ways: database tests with SQL against sample data and limits, system tests documented in an Excel test plan with pass and fail results, and informal integration tests after merging.
- I demonstrated the finished system live from a 33-step script across four packages (A to D): patients and doctors; payments, admissions and prescriptions; invoices, doctor allocations, research topics and medications; and wards, closing admissions and research projects.
- The demonstration included edge cases, such as deleting records that have linked data (a patient with admissions, a ward with admissions, a medication with prescriptions) and closing an admission that cannot yet be closed.


## What went as expected

- The team delivered the working system on schedule within the eight weeks.
- Risk planning paid off: everyone kept backups on a shared drive, and no risk event occurred.
- Visual Studio and C# merged each member's packages without trouble.

## What didn't

- The first time we merged everyone's packages it took a lot of time, and integration exposed more bugs than expected.
- Waterfall says you do not go back to an earlier phase, but we still had to go back and fix errors found during integration.

## Learnings

- Integrate early and often, not once at the end.
- Test each form with different kinds of input, including blanks, symbols and over-length text.
- Gantt charts, timesheets and a risk matrix kept a team of four on schedule.

## Tools

C#, Visual Studio, Microsoft Access, SQL, Excel (test plan), Gantt chart

[Back to portfolio](../README.md) · [Skill areas](../SKILLS.md)
