# Maternal and Perinatal Death Surveillance and Response - Implementation Guide { #rmncah-mpdsr-implementation }

## Introduction { #mpdsr-impl-introduction }

This guide explains how to introduce the DHIS2 Maternal and Perinatal Death Surveillance and Response (MPDSR) toolkit in a country. It brings together practical lessons from early work with the toolkit in countries.

The toolkit gives a country a set of ready-made forms, indicators, and dashboards. This saves time, but it does not answer the most difficult questions. Does the country need new forms, or does it need to connect the ones that it has? Which hospitals hold real review meetings, and which have a committee only on paper? Who can read the record of a woman who died, and what happens if that record is misused? The configuration of the software cannot answer these questions. The people who work with maternal and newborn health have to answer them, and the answers decide if the tool will be used.

For this reason, the guide spends more time on decisions than on software. It follows the work in the order in which it usually happens: prepare with the Ministry of Health, compare, adapt, assess, and decide. For each step it explains what to do, why it matters, and what often goes wrong.

The guide answers these questions:

- What must be in place before the work starts?
- How do you compare the toolkit with the data that a country already collects?
- How do you adapt the toolkit to an existing national MPDSR system?
- How do you find out if health facilities are ready for the case review trackers?
- How do you decide where to introduce the trackers, and where to wait?
- How do you protect the people behind the data?
- How do you make sure that a review leads to an action?

### Who this guide is for { #mpdsr-impl-audience }

The guide is for the people who plan the work and the people who do it. You do not need to read it from the beginning to the end. If you manage a program or a budget, start with the lessons and with Step 5. If you configure DHIS2, start with Step 2, but read the section on confidentiality before you create the first user.

| Reader | Most useful sections |
|---|---|
| Maternal and child health program managers | [Lessons](#mpdsr-impl-lessons), [Step 1](#mpdsr-impl-prepare), [Step 4](#mpdsr-impl-readiness), [Step 5](#mpdsr-impl-decide), [Response](#mpdsr-impl-response) |
| Health management information system (HMIS) and DHIS2 teams | [Step 2](#mpdsr-impl-map), [Step 3](#mpdsr-impl-adapt), [Confidentiality](#mpdsr-impl-protect), [Data quality](#mpdsr-impl-quality) |
| HISP groups and technical partners | All sections, and the templates in the annexes |
| MPDSR focal persons and review committees | [Step 5](#mpdsr-impl-decide), [Confidentiality](#mpdsr-impl-protect), [Review meeting](#mpdsr-impl-meeting), [Response](#mpdsr-impl-response) |
| UNFPA country offices and other funders | [Lessons](#mpdsr-impl-lessons), [Step 1](#mpdsr-impl-prepare), [Step 5](#mpdsr-impl-decide), [Plan and budget](#mpdsr-impl-plan) |

The sections for managers do not need technical knowledge of DHIS2. When a DHIS2 word is necessary, you can find it in [Terms and abbreviations](#mpdsr-impl-abbreviations).

For the configuration of the toolkit, see the [System Design Guide](#rmncah-mpdsr-design). For the technical steps, see the [Installation Guide](#rmncah_mpdsr-installation). This guide does not repeat them.

### What the evidence covers { #mpdsr-impl-evidence }

The advice on DHIS2 comes from the preparation phase: comparing the toolkit with national data, adapting it, and assessing readiness. This is the phase in which most of the important decisions are made, but it is not the whole story. The guide does not measure the effect of the toolkit on the quality of death reviews or on mortality. It also has less to say about the years after the introduction, because this experience does not exist yet.

The recommendations are practical advice, not a standard. Discuss them with the Ministry of Health, and adapt them to the national context. If your experience is different, share it, so that a later version of this guide can include it.

### How the guide uses WHO guidance { #mpdsr-impl-who }

World Health Organization (WHO) guidance is the reference for the MPDSR process. This guide adds how to support that process with DHIS2. If the two differ, follow WHO and your national guidelines. For more evidence on what helps or blocks MPDSR, see the review of 58 studies by Kinney and others [[1]](#mpdsr-impl-references).

- **A number in square brackets** shows the source of a statement, with the page when possible. See [References](#mpdsr-impl-references).
- **A statement without a number** is practical advice from the implementation work, or a fact about the toolkit.

The main source is the WHO publication *Maternal and perinatal death surveillance and response: materials to support implementation* [[2]](#mpdsr-impl-references). The toolkit uses its forms and its situation mapping tool. WHO also published a manual on legal frameworks and a global report on MPDSR in 2024 [[3]](#mpdsr-impl-references) [[4]](#mpdsr-impl-references).

### Where to start { #mpdsr-impl-start }

Find your situation in the table. It tells you what to do in the first month, and what to avoid. Many projects lose time because they start with the part that is easiest to install, and not with the part that is missing.

| Your situation | Start with | Do not |
|---|---|---|
| The first 6 months of a humanitarian emergency | Counting deaths, and essential health services. See [Work in fragile settings](#mpdsr-impl-fragile) | Introduce MPDSR [[2, p. 47]](#mpdsr-impl-references) |
| No regular death reviews | National guidelines and a first committee. Reviews on paper | Install the trackers |
| Reviews on paper in some or all facilities, with or without monthly counts in the HMIS | [Step 1](#mpdsr-impl-prepare), then the situation mapping in [Step 4](#mpdsr-impl-readiness). It shows which facilities have a working process | Give a tracker to all facilities because some of them do reviews |
| A national MPDSR tracker is in use | [Step 1](#mpdsr-impl-prepare), then the comparison in [Step 2](#mpdsr-impl-map) | Install a second tracker next to it |
| Someone asks for a dashboard, and you have only monthly counts of deaths | [What you can show first](#mpdsr-impl-dashboard-limits) | Promise a dashboard with causes and delays |

In all situations, start on the [confidentiality rules](#mpdsr-impl-protect) in the first month. They take time, and no case can be entered without them.

### Acknowledgements { #mpdsr-impl-acknowledgements }

This guide was developed in collaboration with UNFPA. HISP Centre thanks the Ministries of Health, the HISP groups, the UNFPA country offices, and the health workers who shared their experience.

## Summary of lessons { #mpdsr-impl-lessons }

These seven lessons summarize the guide. Each one links to the section that explains it. If you have only ten minutes, read this section and [Where to start](#mpdsr-impl-start).

### 1. The process comes before the tool { #mpdsr-impl-lesson-process }

A case review tracker records the work of a committee. It does not create the committee. If nobody meets to discuss a death, the first pages of the form can be filled in from the patient file, but the pages on delays and modifiable factors stay empty. Those are the pages that the dashboards need. WHO also recommends an assessment of the current situation before MPDSR starts [[2, p. 11]](#mpdsr-impl-references). [Screen the facilities](#mpdsr-impl-decide) before you introduce a tracker, and use the result to decide who starts and who needs other support first.

### 2. Monthly counts of deaths do not fill the standard dashboards { #mpdsr-impl-lesson-counts }

Most countries already count maternal deaths each month. It is natural to expect that these numbers will appear in the dashboards after the installation. They do not. Of the 24 standard charts, 20 describe *why* women and babies died, and a monthly count does not contain this information. [Compare the toolkit with the national data](#mpdsr-impl-map) first, and explain the result to the people who expect to see the charts. This conversation is easier before the installation than after it.

### 3. Start from the national system { #mpdsr-impl-lesson-national }

If a country has its own MPDSR tracker, that tracker contains years of decisions: which officer reports, which form is official, and which words the clinicians use. A second tracker next to it means that the same nurse enters the same death twice, and that two offices present two different totals. Choose [one base](#mpdsr-impl-adapt), and bring the useful parts of the toolkit into it.

### 4. Notification is not review, and review is not response { #mpdsr-impl-lesson-response }

These are three different tasks, and a facility can be good at one and weak at the others. A hospital can report each death within hours and never discuss it. Another can hold careful reviews and never check if the blood bank opened at night, as the committee asked. The main purpose of MPDSR is action [[2, p. 11]](#mpdsr-impl-references). Look at the three tasks separately when you assess a facility, and follow up the decisions with an [action register](#mpdsr-impl-response).

### 5. A readiness score is only as good as its evidence { #mpdsr-impl-lesson-score }

An assessment with a questionnaire gives a percentage for each facility. The percentage looks exact, but it depends on who answered, on what the person understood, and on the questions that nobody could answer. A score can look high because the most difficult topics were left out. [Report what was not assessed](#mpdsr-impl-readiness-read) next to the score, and check the important answers on site before you act on them.

### 6. Confidentiality rules come before case data { #mpdsr-impl-lesson-confidential }

The record of a maternal death identifies a woman, her family, and often the staff who were on duty. When it moves from a paper file to a database, more people can reach it, and it can be copied in seconds. [Agree on the rules](#mpdsr-impl-protect) before the first case is entered. It is difficult to take back information that was already shared.

### 7. Approvals set the pace { #mpdsr-impl-lesson-approvals }

In most plans, the configuration is the longest activity. In practice, a configured system often waits for a letter, a clinical approval, or a workshop. [Plan for approvals](#mpdsr-impl-prepare-approvals) as real activities, with a person and a date, and prepare a remote alternative for each one that needs travel.

## MPDSR and the toolkit { #mpdsr-impl-toolkit }

### The MPDSR cycle { #mpdsr-impl-cycle }

MPDSR is a cycle of four actions: identify deaths, report them, review them, and respond [[2, p. 2]](#mpdsr-impl-references). If one step fails, the cycle breaks. A death that is not notified is not reviewed, and a review without an action changes little. It helps to look at each step on its own, because each one has different people, different problems, and a different place in the toolkit.

**Identify.** Somebody must recognize that a death belongs to MPDSR. This is not always obvious. A woman can die in the emergency department, in the intensive care unit, or in a surgical ward, where nobody asks if she was pregnant. WHO recommends that facilities look at all deaths of women of reproductive age, and find those that occurred during pregnancy or within 42 days after its end [[2, p. 15]](#mpdsr-impl-references). In the same way, a baby can die in the pediatric ward after a readmission, and not in the maternity unit. The toolkit can store a death only after someone has found it.

**Report.** The facility informs the responsible office quickly, usually before all the details are known. The purpose of this first message is to start the review, not to explain the death. In many places it is a telephone call. Decide who makes the call, who receives it, and who enters the notification in DHIS2. If nobody has this last task, the telephone system and the digital system will show different numbers.

**Review.** A committee studies the death. It looks for the medical cause, and also for the factors that can change: a late decision to seek care, no transport, no blood, no senior doctor at night. The discussion needs people from different professions, a chairperson who keeps the conversation fair, and information that was prepared before the meeting. The section [Run a review meeting with the tracker](#mpdsr-impl-meeting) explains this in detail.

**Respond.** The committee proposes actions, and somebody carries them out. Do not wait for totals or trends before you act. The committee can start an action after a single review [[2, p. 35]](#mpdsr-impl-references). Later, program managers look at patterns across many deaths, which can show problems that one hospital cannot see or solve alone.

WHO recommends these time limits and rules:

| Step | WHO recommendation |
|---|---|
| Notification | Within 24 hours for a death in a health facility, and within 48 hours for a death in the community [[2, p. 16]](#mpdsr-impl-references) [[5]](#mpdsr-impl-references) |
| No deaths | Report zero deaths, and hold the meeting. Use it to look at trends and to follow up actions [[2, p. 12]](#mpdsr-impl-references) |
| Meetings | If possible, meet within a week of a maternal death. Hold a regular meeting each month or each quarter [[2, p. 12]](#mpdsr-impl-references) |
| Maternal deaths | Review all of them [[2, p. 21]](#mpdsr-impl-references) |
| Stillbirths and neonatal deaths | Record basic data on all of them. A facility with many deaths can review a selection [[2, p. 21]](#mpdsr-impl-references) [[6]](#mpdsr-impl-references) |
| Response | Agree on specific actions with a responsible person and a time limit, and follow them up [[2, pp. 36-37]](#mpdsr-impl-references) |

Use the national time limits if they are different.

The following figure shows what must exist at each step, and which part of the toolkit supports it.

![Figure 1. The MPDSR cycle, what must exist at each step, and the toolkit component that supports it](resources/images/MPDSR_IMPL_01_cycle.png)

The figure also shows a limit. Version 1.0.0 of the toolkit records causes, delays, and modifiable factors, but the forms and the dashboards have no field or chart to follow up the actions that a committee decides. The fourth step of the cycle is therefore the one that the software supports least. Plan how to do it from the start. See [Follow up the response](#mpdsr-impl-response).

### An example: one death through the cycle { #mpdsr-impl-example }

This example is invented. It shows how the process and the tool work together in a facility that is ready for the maternal tracker.

A woman dies in a district hospital at three o'clock on a Monday morning, two hours after she gave birth. She lost a lot of blood. The midwife in charge informs the MPDSR focal person at the start of the day. The focal person calls the district office, and enrolls the case in the tracker the same morning: the facility, the date, and the information that the woman was referred from a health center. The system generates a case number. The focal person writes this number in a paper list, next to the name of the woman, and locks the list in a cabinet. The name is not entered in DHIS2.

During the next two days, the focal person and a second nurse collect the information. They read the patient file, the delivery register, and the referral note, and call the health center to ask when the woman left. They fill in the stages of the tracker on pregnancy, referral, admission, labor, and interventions. The temperature at admission is not in the file, so they enter "unknown" where the form allows it, and make a note for the meeting.

The committee meets on Friday: two midwives, a doctor, the head of the laboratory, the hospital director, and a community representative. The focal person presents a short summary without names. The group agrees that the cause was bleeding after birth. It also finds that the referral was fast, but that no blood was available at night, because the person with the key to the blood store was not on duty. In the tracker, the focal person records the cause, chooses *Delay 3* (receiving care), and marks an administration-related factor.

The committee then agrees on an action: the hospital director will write a night procedure for the blood store within two weeks, and the key will stay with the head nurse of each shift. The tracker has no field for this action, so the focal person writes it in the action register, with the name of the role and the date.

That night, the scheduled jobs update the totals. The next day, the district office can see in the dashboard that one more death was reviewed, and that it had an administration-related factor. The office does not see the case record. At the next meeting, the committee opens the action register before it discusses new deaths. The procedure exists, and the duty list shows who has the key. The action is closed.

Each part of this story can fail, even if the software works. The midwife can forget to inform the focal person. The committee can fail to meet. The director can be absent, and nobody follows the action. The rest of this guide is about how to prevent this.

### Three parts with different requirements { #mpdsr-impl-choose }

The toolkit has three parts. Each part needs something different from the country, so you do not need to introduce them together. Many problems start when all the parts are installed, opened, and presented on the same day, although only one of them can be used.

![Figure 2. How data moves through the toolkit](resources/images/MPDSR_IMPL_02_data_flow.png)

**Situation mapping.** This is an event program with one record for each facility, completed once or twice a year. It asks if the elements of MPDSR exist: committees, notification procedures, registers, review forms. When the user answers that an element exists, more questions appear about who is responsible and how it works. It needs only a contact person in each facility, so it can start early. It does not contain information about any person who died. In this guide, it is the main tool of [Step 4](#mpdsr-impl-readiness).

**Case review trackers.** There are two tracker programs, with one record for each death. The maternal tracker has eight stages: pregnancy and antenatal care, pathway before admission, admission, labor and birth, neonate, interventions, details of death, and critical delays and modifiable factors. The stillbirth and neonatal tracker has four: pregnancy progress and care, labor and birth, details of death, and critical delays and modifiable factors. In both, the first stages come from the patient file, and the last one comes from the discussion of the committee. The trackers therefore need working review committees, assigned staff, and confidentiality rules. They start after [Step 5](#mpdsr-impl-decide), and only in the facilities that are ready.

**Data set and dashboards.** One dashboard is for the facility, and one is for the subnational and national levels. A data set stores the totals that feed the charts. It is not a form, and nobody should type numbers into it to replace a missing review. A chart is useful when the information behind it exists, so introduce the dashboards when the first source is in place, and explain which charts are still waiting for data.

The three parts also have different risks. A situation mapping with errors gives a wrong picture of a facility, and you can repeat it. A tracker that starts too early creates incomplete records of real deaths, tires the staff, and can expose private information. This is why the guide is careful with the trackers and more relaxed with the mapping.

### What you can show first { #mpdsr-impl-dashboard-limits }

The first question of many managers is: "When can we see the dashboard?" The honest answer depends on the information that the country has, and not on the date of the installation.

The two dashboards have 24 charts. Of these, 20 show information from the review of individual deaths. They answer four questions: which delays occurred, which modifiable factors contributed, what the causes were, and when the babies died (before labor, during labor, or after birth). The other 4 charts show the results of the situation mapping: which committees exist, and which notification and certification procedures exist.

![Figure 3. Source of the information in the 24 dashboard charts of version 1.0.0](resources/images/MPDSR_IMPL_03_dashboard_sources.png)

For example, the following chart shows the percentage of reviewed maternal deaths with each type of delay. A monthly form that counts deaths cannot fill it, because the delay is known only after a review. The word *reviewed* is important. If a hospital had ten deaths and reviewed four, the chart describes the four. It says nothing about the other six.

![Figure 4. Example of a dashboard chart that needs case reviews (demonstration data)](resources/images/MPDSR_02_01.png)

What you can show depends on the sources that you have:

| Source | What you can show |
|---|---|
| Monthly counts in the HMIS | None of the 24 standard charts. You can add simple charts: number of deaths, facilities that reported, and the institutional maternal mortality ratio |
| Monthly counts and the situation mapping | 4 standard charts: committees, and notification and certification procedures |
| Monthly counts, the situation mapping, and a national tracker that records reviews | The charts for which the national tracker has the same information |
| Monthly counts, the situation mapping, and the toolkit trackers | All 24 charts, for the facilities that use the trackers |

**Start with simple charts.** If you have only monthly counts, you can still build a small and useful page outside the standard dashboards. Show the number of maternal deaths for each month, the number of facilities that sent a report, and the institutional maternal mortality ratio for the year. For example, a district with 12 maternal deaths and 4,000 deliveries in its health facilities has an institutional ratio of 300 for each 100,000 deliveries.

The *institutional* maternal mortality ratio covers only deaths in health facilities. Do not label it "maternal mortality ratio". WHO accepts that name only if the system includes deaths in facilities and in the community [[2, p. 106]](#mpdsr-impl-references). The difference is not a detail. In an area where many women die at home, a low institutional ratio can hide a high mortality.

**Be careful with small numbers.** Most districts have few maternal deaths in a quarter. If a facility reviewed four deaths and one had a transport problem, the chart shows 25%. One more case changes the picture completely. For a facility, talk about the cases themselves, and use the percentages only for larger areas or longer periods.

> **Note**
>
> Do not present the dashboards as a complete MPDSR monitoring system until a source exists for the review data. An empty chart looks like an error, or like an absence of deaths.

## The implementation path { #mpdsr-impl-path }

The work has five steps. Each step is complete when the partners agree on its result, and not when the document is written. A mapping sheet that only the technical team has seen is not a finished mapping.

![Figure 5. The five steps, and when each one is complete](resources/images/MPDSR_IMPL_04_pathway.png)

In [Step 1](#mpdsr-impl-prepare), the Ministry and its partners form one group, agree on what the project will do, and ask for the approvals. In [Step 2](#mpdsr-impl-map), they compare the toolkit with the national data and find out which charts can be used. In [Step 3](#mpdsr-impl-adapt), they choose one base system and adapt the content. In [Step 4](#mpdsr-impl-readiness), they find out if the review process works in the facilities. In [Step 5](#mpdsr-impl-decide), the Ministry decides where the case review trackers start, and where they wait.

Steps 2, 3, and 4 can overlap. For example, the questionnaires of Step 4 can go to the facilities while the causes of death are still under discussion. This saves weeks. It also has an advantage for the content: what the facilities say about their forms often helps to improve the comparison.

Only one order is fixed: do not introduce a case review tracker in a facility before Step 5. There will be pressure to do so, because a tracker with real cases looks like progress. A pilot in a hospital that is not ready teaches little about the tool, and it can make the staff lose confidence in it.

## Step 1. Prepare the work with the Ministry of Health { #mpdsr-impl-prepare }

### What to do { #mpdsr-impl-prepare-do }

The first weeks decide how the rest of the project will go. The tasks are simple, but they depend on people who have many other duties, so start all of them at the same time.

1. Create one technical working group for MPDSR in DHIS2.
2. Name one contact person for each member: the maternal and child health program, the HMIS team, the quality of care team, UNFPA, and the HISP group.
3. Agree in writing on what the work includes and what it does not include.
4. Ask which official letters are needed, who signs them, and how long this takes.
5. List the existing MPDSR guidelines, forms, trackers, and planned trainings.
6. Agree on a remote alternative for each activity that needs travel, with a date to switch to it.

You can cover most of these points in two or three meetings. In the first meeting, let the maternal health program explain how a death is reported and reviewed today, with the real forms on the table. Let the HMIS team explain what is already in DHIS2. Only then show the toolkit. If the toolkit comes first, the discussion becomes a discussion about software, and the group can miss that the country already has a part of what it needs.

### Bring the two departments together { #mpdsr-impl-prepare-group }

In many countries, two departments share MPDSR. The maternal health program owns the review process. The HMIS unit owns DHIS2. They often have separate plans, budgets, and partners, and they can work for years without a common meeting on this subject. If only one of them takes part, the system does not match the way reviews are done. A tool designed by the HMIS unit alone can be technically correct and impossible to use in a review. A tool requested by the maternal health program alone can be impossible to maintain.

![Figure 6. The working group and the role of each member](resources/images/MPDSR_IMPL_05_working_group.png)

Invite two other groups when their subject is on the agenda:

- **Quality of care team.** WHO recommends one overarching team for quality improvement in a facility, to avoid double work [[2, p. 11]](#mpdsr-impl-references). Actions from death reviews get more support when they are part of the quality improvement plan [[2, p. 36]](#mpdsr-impl-references).
- **Civil registration and vital statistics (CRVS) office.** It holds official data on births and deaths. The review data can be compared with it [[2, p. 31]](#mpdsr-impl-references).

Meet often during the first months. A short weekly meeting is enough to decide on the questionnaires, the indicators, and the calendar. Write down each decision on the same day, with the name of the person who will act on it. If the two departments do not work together yet, a partner such as the UNFPA country office can invite both to the same discussion. The partner can also help when a decision is blocked, but the Ministry must lead. A group that meets only when the partner calls will stop when the project ends.

Not all decisions belong to the same person. Agree on this early, because many delays come from questions that wait for somebody who does not know that the answer is their task:

| Decision | Who decides | Who gives input |
|---|---|---|
| Scope and calendar | Ministry of Health, both departments | UNFPA, HISP group |
| Indicators and definitions | Maternal and child health program | HMIS team, HISP group |
| Causes of death | Maternal and child health program, with clinical experts | DHIS2 team |
| Forms and dashboards | Both departments | Facility and state users, HISP group |
| Rules for access to the data | Ministry of Health | Legal or ethics unit, DHIS2 team |
| Where to introduce the tools | Ministry of Health | State teams, UNFPA, HISP group |

### Agree on the scope in writing { #mpdsr-impl-prepare-scope }

Partners can have different ideas about the size and the length of the project. One partner thinks about an assessment. Another expects a national rollout with computers for each hospital. Both can use the same project title for months before they notice the difference. A one-page scope, shared before the first technical meeting, prevents this. [Annex F](#mpdsr-impl-annex-scope) contains a template. It answers these questions:

- What will exist at the end? For example, a mapping report, a configured dashboard in a test instance, and a readiness report.
- What is not included? For example, devices, internet connection, or a national rollout.
- Which reporting forms change, and which stay the same?
- Who owns the configuration and the results after the project?
- What happens after the end date, and who decides?

The second question is the most useful one, and the one that people prefer to avoid. Write clearly what the project will not do. If the project does not pay for devices, say it before the facilities are selected, and not when they ask for them. If the end of the project is not the end of the work, describe who will continue, even if the budget is not known.

### Plan for approvals { #mpdsr-impl-prepare-approvals }

Technical work can be ready before the permission to use it. Three types of approval often take the most time:

- the official letter that authorizes data collection at state, district, or facility level
- the clinical approval of the causes of death and the indicators
- the workshop where the Ministry validates the results

Each one is slow for a different reason. The letter passes through several offices, and each office sees it for the first time. The clinical approval needs specialists who also work in hospitals, and who can disagree about a list of causes. The workshop depends on the calendars of senior people, on travel, and on the situation in the country.

Ask for the letters in the first week. Offer a draft, because it is faster to correct a letter than to write one. For the clinical approval, send a short document with clear choices, for example "Do you agree with these eight groups?", and not the complete configuration. Give each approval its own line in the work plan, with a responsible person and a date. For each workshop, agree on a second date and on an online alternative, and decide in advance on which day you will change to it.

### Connect to the training calendar { #mpdsr-impl-prepare-training }

Ask about planned trainings at the start. Another partner can have a budget for MPDSR training in the same year, with dates that were decided long before your project. If a training is planned before the new version is ready, agree with the Ministry and the partners to move it. A training on a version that is about to be replaced is expensive to repeat, and it confuses users.

If the date cannot change, separate the content. The MPDSR process, the review without blame, and the confidentiality rules do not depend on the version of the software. Participants can learn them now, and practice with the forms later in a shorter session.

## Step 2. Compare the toolkit with the national data { #mpdsr-impl-map }

The comparison, or *mapping*, shows which parts of the dashboards the country can use at once, and which parts need new data. It is desk work, and it can look like a formality. In practice, it is the step that corrects most of the wrong expectations. It also gives the Ministry a list of its own data gaps, which is useful even if the country never installs the toolkit.

### What to do { #mpdsr-impl-map-do }

1. Install the toolkit in a separate instance. Do not use the production instance.
2. Open the [metadata reference](https://packages.dhis2.org/en/RMNCAH_MPDSR/1.0.0/DHIS2.41/RMNCAH_MPDSR_COMPLETE_1.0.0_DHIS2.41.xlsx). It lists the indicators and data elements of the toolkit.
3. For each indicator, look for the numerator and the denominator in the HMIS data sets, in existing trackers, and in other systems.
4. Give each indicator one of four classes.
5. Repeat the exercise in the other direction: list the national indicators that the toolkit does not have.
6. Review the result with the maternal health program and the HMIS team. Agree on which gaps matter.

Two people can do the first version in one or two weeks: one person who knows the national forms, and one who knows DHIS2. It is better if they work side by side. The names of data elements do not show how they are used. Only a person who knows the program can explain them. For example, "maternal deaths" can include deaths on the way to the hospital in one data set, and exclude them in another.

Do the exercise in both directions. If you only look for the toolkit indicators in the national system, the result is a list of what the country does not have. The other direction shows what the country has and the toolkit does not. This part is important for the discussion with the Ministry, because it shows the value of the existing work and prevents its loss during the adaptation.

### Points to check during the installation { #mpdsr-impl-map-install }

The [Installation Guide](#rmncah_mpdsr-installation) gives the steps. A first installation often looks successful, because the import finishes and the dashboards open, but the charts stay empty or the users see nothing. These points are easy to miss:

| Check | If you miss it |
|---|---|
| The package is published for DHIS2 v41. Test the import first if your instance has a later version | The import can fail, or parts can work differently |
| Replace the placeholder `<OU_ROOT_UID>` with the UID of your top organisation unit, and adjust the organisation unit levels | Charts and maps do not show your data |
| Check if your instance already has the tracked entity type *Person* and the same indicator types | You create duplicates |
| Assign the programs to the organisation units | Users do not see the programs |
| Add your facilities to the group *HMIS: All Health Facilities* | Some charts are empty |
| Give users a user role and a user group | Users cannot open the forms |

After the installation, enter two or three invented cases and one situation mapping, and look for them in the dashboards. If they do not appear, solve this now. It is much more difficult to find the reason later, when national changes are also in the system.

### Classify each indicator { #mpdsr-impl-map-classes }

The four classes give the working group a common language. Without them, the result of the comparison is a long list of comments that nobody can add up. The following figure shows how to choose the class.

![Figure 7. How to classify an indicator](resources/images/MPDSR_IMPL_06_classification.png)

| Class | Meaning | Next action |
|---|---|---|
| Fully computable | The numerator and denominator exist, with the same definition, in one or more national systems | In the test instance, change the formula of the indicator to use the national data elements. Compare the result with a known value |
| Partially computable | Some data exists, but the definition, disaggregation, or level is different | Align the definition, or show the national version with a clear label |
| Needs new aggregate data | The information can be counted, but no form collects it | Propose the change at the next revision of the HMIS forms |
| Needs case data | The information comes only from the review of a death | Wait for the decision in [Step 5](#mpdsr-impl-decide) |

Three examples show how to use the classes.

*Maternal deaths notified within 24 hours.* The national tracker has the date and time of the death and of the notification. The definition is the same. The indicator is **fully computable**, and you can test it this week.

*Deaths within 24 hours of arrival.* The national form asks for the number of days between admission and death. A woman who dies five hours after her arrival is recorded as "0 days", or as "1 day" if midnight passed in between. The information is close, but not the same. The indicator is **partially computable**. The group can add the time of admission to the form, or show the national version with its own label.

*Reviewed deaths by type of delay.* No form asks about delays, and the national reviews are written as free text. No change to a monthly report can solve this. The indicator **needs case data**.

[Annex A](#mpdsr-impl-annex-mapping) contains a template for the mapping sheet. Keep the sheet in the working languages of the country, so that state and district teams can use it.

**Write the rules before you start.** For example, a national system can measure shortages with separate indicators for blood, oxytocin, and magnesium sulfate, while the toolkit has one indicator. Decide if this counts as fully or partially computable, and write the rule in the sheet. Two people who use different rules get different totals from the same list, and a different total in each version of a report damages the trust in the whole exercise.

**Test the indicators that you call "fully computable".** Choose a period and an area for which you know the correct number. Calculate the indicator in the test instance, and compare. Sometimes the data element exists but nobody uses it, or only one region does. An indicator is not computable if the data is not there.

### Include the WHO core indicators { #mpdsr-impl-map-core }

The toolkit is not the only reference. WHO proposes a small set of core indicators for all countries [[2, p. 108]](#mpdsr-impl-references). They describe how well the MPDSR system works, and not only the deaths. Add them to your mapping sheet, even if the toolkit has no chart for them.

| WHO core indicator | What you need |
|---|---|
| National and subnational MPDSR committees that function | Minutes, or the situation mapping |
| Annual report | A yearly report that is published |
| Recommendations implemented in the last year, by level (%) | An [action register](#mpdsr-impl-response) |
| Expected maternal and perinatal deaths that were notified (%) | Notified deaths, and an estimate of the expected deaths |
| Expected maternal and perinatal deaths that were reviewed (%) | Reviewed deaths, and the same estimate |
| Institutional maternal mortality ratio | Maternal deaths and deliveries in health facilities [[2, p. 117]](#mpdsr-impl-references) |
| Institutional perinatal mortality rate | Perinatal deaths and total births in health facilities [[2, p. 117]](#mpdsr-impl-references) |
| Maternal mortality ratio and perinatal mortality rate | The same data, with deaths and births in the community |
| Deaths by cause | Causes coded with ICD-MM (maternal) and ICD-PM (perinatal) |

Several of these indicators use *expected* deaths as the denominator. This is a different way of thinking for many teams. The usual question is: "How many of the notified deaths were reviewed?" The WHO question is harder: "How many of the deaths that probably occurred did we hear about?" The section [Check the quality of the data](#mpdsr-impl-quality) gives an example of the calculation.

WHO also has a longer catalogue of indicators for each level. Do not collect all of them. Choose the ones that help to solve your problems [[2, p. 109]](#mpdsr-impl-references). A small number of indicators that people discuss at each meeting is more useful than a long list that nobody reads.

### What to expect { #mpdsr-impl-map-results }

Routine reports usually count events. They rarely explain them. This is not a weakness of the national system. A monthly report must be short, because each facility fills it in twelve times a year.

![Figure 8. Where the information for MPDSR usually comes from](resources/images/MPDSR_IMPL_07_information_sources.png)

A cause of death can be available before a review, for example from a death certificate. The review confirms it or corrects it. Record which of the two you use. If information is missing, enter "unknown". Do not guess, and do not leave the field empty [[2, p. 20]](#mpdsr-impl-references). An empty field can mean that the person forgot the question. "Unknown" means that somebody looked for the answer and did not find it, and this is information about the quality of the records.

Start with the maternal and reproductive health data sets. Three gaps appear often:

- **Scope.** The national system covers maternal deaths only, while the toolkit also covers stillbirths and neonatal deaths. This is a decision for the Ministry, and not a technical gap. Perinatal deaths are more frequent, so they need more staff time. Decide if and when to extend the scope, and do not add forms before the review process exists.
- **Denominators.** The number of deaths is in one system, and the number of births or deliveries is in another. Sometimes the second system covers public facilities only, or uses a different calendar. Find the source, and check that the period, the area, and the type of facility are the same. If they are not, the ratio is wrong even if both numbers are correct.
- **Response.** Reviews produce recommendations, but nobody records if they were implemented. This is usually the most important gap, and it is also the cheapest to close. Start an [action register](#mpdsr-impl-response), and add one indicator.

A national system can also be more detailed than the toolkit, for example on the time limits for reviews, or on the availability of blood, medicines, and specialists. Keep these indicators. They were added because somebody needed them.

### Present the result { #mpdsr-impl-map-present }

The mapping sheet can have more than a hundred rows. Do not present it in a meeting. Prepare one page with four numbers (how many indicators are in each class) and three messages: what the country can show now, what it can show after a small change, and what needs death reviews. Then ask the group to choose the gaps that matter. Five gaps with an owner and a date are a better result than fifty gaps in an annex.

Expect one difficult question: "Why did we install a dashboard that we cannot use?" Answer it with the example of the delays. The information does not exist in any system, because it is created in a discussion between people. The dashboard shows what the country will be able to learn when these discussions are recorded.

## Step 3. Adapt the toolkit { #mpdsr-impl-adapt }

In this step, the toolkit stops being a general package and becomes a national tool. The technical work is limited. Most of the time goes into decisions on content, translation, and tests with users.

### What to do { #mpdsr-impl-adapt-do }

1. Decide with the Ministry which system is the base: the national program or the toolkit.
2. Meet the needs of the national program first. Then add the toolkit indicators and charts that the program chooses.
3. Translate forms, options, and dashboards into the working language.
4. Test each form with the people who will use it.
5. Ask the maternal health program to approve the causes of death, the indicators, and the dashboards.
6. Train users only after this approval.

The order of these points is important. Teams often start with the translation, because it is easy to plan. Then the clinicians change the causes of death, and the translation starts again. Agree on the content first.

### Choose the base { #mpdsr-impl-adapt-base }

The choice depends on what already exists.

![Figure 9. Two ways to adapt the toolkit](resources/images/MPDSR_IMPL_08_adaptation_paths.png)

| If the country has | Then |
|---|---|
| An MPDSR tracker that is in use | Path A. Keep the national tracker as the base. Add what is missing from the toolkit |
| Guidelines and paper tools, but no digital system | Path B. Use the toolkit as the base. Extend it to match the guidelines |
| Neither | Start with the guidelines and reviews on paper. Do not install the trackers yet |

The words "in use" matter. A tracker that was configured three years ago and has twelve records is not in use. Look at the number of records for each month and each facility before you decide. If the national tracker is almost empty, ask why. The reason (no training, no time, a form that is too long) will also affect the new system.

In all cases, keep one system. Two MPDSR systems in the same country mean double data entry and two different totals. If a partner supports another MPDSR tool in some regions, bring this partner into the working group now.

### Path A: update the national program { #mpdsr-impl-adapt-national }

Install the standard toolkit in a separate instance. Compare it with the national tracker, form by form, and then update the national tracker. It is not necessary to add everything. Ask for each missing field: which decision will use this information? If nobody can answer, leave the field out. Each extra question costs time in each case, and long forms are finished less often.

**Follow the way the work is done.** The standard maternal tracker has eight stages, which follow the care of the woman from pregnancy to the review. The perinatal tracker has four. A national program can use fewer stages, as in the following example, where each stage has a different user. The officer at the facility completes the notification and does not have to open pages that belong to the doctor. This makes responsibilities clear: if a stage is empty, you know who to call.

![Figure 10. Example of a national maternal death program with three stages, and coded causes of death](resources/images/MPDSR_IMPL_09_cause_of_death.png)

**Start early with the cause of death.** A text field is slow to enter and hard to analyze. In a text field, "PPH", "postpartum hemorrhage", and "bleeding after birth" are three different causes, and a chart shows three bars. Use coded lists: the user chooses a group, and the next list shows only the causes in that group. This needs clinical approval, so do not leave it to the end.

WHO has two classifications for these deaths. Use their groups:

- **ICD-MM** for maternal deaths [[7]](#mpdsr-impl-references)
- **ICD-PM** for stillbirths and neonatal deaths. It also records the condition of the mother [[8]](#mpdsr-impl-references)

Both are based on the 10th revision of the International Classification of Diseases (ICD-10). WHO is changing its maternal mortality statistics to ICD-11 [[9]](#mpdsr-impl-references). Ask which revision the country uses for death certificates, and use the same one. If the country plans to change to ICD-11, keep the ICD code of each cause, so that you can convert the list later.

Keep the list short enough to use. A clinician who looks for a cause in a list of 200 items will choose the first one that seems acceptable. Test the list with ten real situations, described without names, and see if two doctors choose the same cause. If they do not, the names in the list are not clear.

**Plan for the cases that already exist.** If the national tracker has causes of death as text, decide who converts them to the new list, and check a sample. Keep the original text until this is done. If the old records are few or incomplete, the Ministry can also decide to start again from a fixed date, and to keep the old data only for reference.

### Before you change a standard form { #mpdsr-impl-adapt-forms }

A standard form looks like a list of independent questions. It is not. Some questions appear only after a certain answer, and the charts count certain answers. A small change can therefore have an effect in a place where you do not look.

The two standard trackers also record the cause of death in different ways:

| | Maternal tracker | Stillbirth and neonatal tracker |
|---|---|---|
| Cause of death | A list for the group of the underlying cause, and a text field for its name | A list |
| Condition of the mother | Not applicable | A list, and a text field for the main condition |

![Figure 11. Details of Death stage in the standard Maternal Death Case Review tracker](resources/images/MPDSR_details_death.png)

Decide if you also need a list for the name of the maternal cause. With the standard form, the charts can show the groups of causes, but you cannot count the specific causes, because they are text.

The forms use program rules to show and hide fields, and the charts use program indicators. If you remove or change a field, a rule or a chart can stop working. Change one form at a time in the test instance, and check the rules and the charts after each change. Write each change in a simple log: what changed, why, who asked for it, and the date. This log is the only way to know, one year later, how the national version differs from the standard one.

**Explain the delays before you translate them.** The maternal form calls the first delay "recognizing need of care" and the second "seeking care". Many clinicians learned the three delays with other words: deciding to seek care, reaching care, and receiving care. In the System Design Guide, transport problems and long distances belong to the second delay. If the translation is only literal, users will record a transport problem in different places. Use the terms of the national guidelines, and add a short help text with an example for each delay.

Keep questions about committees out of the case forms. The situation mapping collects them once or twice a year. If you ask the same question in each case, the staff answer it again and again, and the answers can contradict each other.

### Path B: extend the toolkit { #mpdsr-impl-adapt-toolkit }

National guidelines can cover more than the standard toolkit. The toolkit starts at the facility. Guidelines can also include deaths in the community. In this case, extend the toolkit with programs that follow the guidelines:

| Level | Maternal deaths | Stillbirths and neonatal deaths | Structures |
|---|---|---|---|
| Community | Notification within 48 hours, then verbal autopsy [[2, p. 16]](#mpdsr-impl-references) | Notification within 48 hours, and verbal autopsy if the guidelines require it | Not applicable |
| Facility | Notification and review | Notification and review | Situation mapping |

Change the standard content as little as possible, and add what the guidelines require. This makes later updates of the toolkit easier. Put new elements in new programs or in separate sections, and give them names that show that they are national additions.

Community programs are not part of toolkit version 1.0.0. You need to design them. A community notification is very different from a facility review. The person who reports can be a community health worker with a telephone and little time. A short form is enough: the place, the date, the approximate age, whether the person who died was a woman or a baby, and a contact for the follow-up. The verbal autopsy comes later. It is an interview with a family in mourning, and it needs a trained person. WHO suggests that you start with facilities and districts, and link the community process to them [[2, p. 1]](#mpdsr-impl-references).

**Be careful with notification by mobile phone.** WHO recommends notification of deaths with mobile devices only as part of rigorous research, and only if the health system or the CRVS system can respond to the notifications [[10]](#mpdsr-impl-references). The condition is easy to understand. If a family or a health worker reports a death and nothing happens, the next death will not be reported. If you plan it, include an evaluation, and keep the existing channel open.

Test each part while you build it. Do not wait for the complete system. A user who sees one form every two weeks gives better comments than a user who sees six forms on the last day.

### Move the results to the dashboards { #mpdsr-impl-adapt-dataset }

The trackers store cases. The dashboards show totals. Something must count the cases and move the results, and this part is invisible to most users until it stops. Then the committee enters its reviews, and the charts do not change.

The dashboards use a data set that stores totals. The data set is not a form for direct reporting. The toolkit guides do not describe how the totals reach it, so check this in the test instance before you plan the training.

DHIS2 has built-in tools for this. The following figure shows the usual way.

![Figure 12. How totals move from the case records to the dashboards](resources/images/MPDSR_IMPL_10_tracker_to_dataset.png)

1. Check that each data element in the data set has a program indicator that counts the cases, and that the two are linked by a code or an identifier.
2. Configure a data exchange that copies the results of the program indicators to the data set. Include past months, because a review can take place long after the death.
3. Test it. Enter invented cases, generate the analytics tables, run the exchange, and generate the analytics tables again. Then compare the totals with the cases.
4. Schedule these jobs in the same order, for example each night. The DHIS2 administrator at the Ministry checks that they run.

The analytics tables are generated two times for a reason. The first time, DHIS2 reads the new cases, so that the program indicators can count them. The exchange then writes the totals to the data set. The second time, DHIS2 reads these totals, so that the charts can show them. If the second step is missing, the charts are always one day late.

Explain this to users in one sentence: "What you enter today, you will see tomorrow." Otherwise, they will enter a case, open the dashboard, find nothing, and enter the case again.

For more information, see [Integrating tracker and aggregate data](https://docs.dhis2.org/en/implement/maintenance-and-use/tracker-and-aggregate-data-integration.html). From DHIS2 v42, disaggregated program indicators reduce the number of program indicators that you need.

This method also protects the data: people who need only totals can use the data set and the dashboards, without access to the case records.

### Use separate instances { #mpdsr-impl-adapt-instances }

You need more than one installation of DHIS2 during this work. The reason is safety. A change that breaks a form is a small problem in a test instance and a serious one in the national system.

- **Comparison instance.** It contains the standard toolkit, without national changes. Use it to see the original forms next to the national ones. It contains no data, or demonstration data. After the comparison, you do not need it every day, but keep it until the national version is approved.
- **Test instance.** Here you configure and test the adapted version. Use invented cases. For the indicators, you can also use a copy of national totals, because totals for large areas do not identify anybody.
- **Training instance.** Users practice here before and after a training. It must be the same version that they will use. The cases are invented and labeled as training data.
- **Production instance.** This is the real system. The adapted version arrives here only after the approval of the program. Real cases arrive only after the [confidentiality conditions](#mpdsr-impl-protect-before) are met.

Never copy real cases into a test or training instance. These instances have more users, weaker passwords, and less control, and people take screenshots of them. Also label training data clearly on the dashboards, because a screenshot without a label can be mistaken for real results. Use names of facilities that do not exist, for example "Training Hospital A".

### Check the dashboards before you deploy { #mpdsr-impl-adapt-check }

A chart can be wrong and look correct. Nobody receives an error message when a percentage uses the wrong denominator. These checks take one day and find most of the problems:

- Enter a small number of invented cases for which you know the correct result. Compare the dashboard with it.
- Check the period of the charts for the situation mapping. The mapping is done once or twice a year, so a chart for the last quarter can be empty.
- Look for percentages higher than 100. They usually show that the numerator and the denominator come from different sources, periods, or levels.
- Open the dashboard with the account of a facility user and of a national user. Check that each one sees the correct area.
- Check the names of indicators and charts in each language.
- Ask three users to explain what a chart shows. If their answers differ, change the title.

The last check is the cheapest one, and it is often forgotten. The title "Reviewed maternal deaths by delay (%)" is clear to the person who configured it. A hospital director can read it as the percentage of all deaths, or as the percentage of delays. If the reader needs an explanation, write it in the title or in the description of the chart.

## Step 4. Assess readiness { #mpdsr-impl-readiness }

A readiness assessment shows if the MPDSR process works well enough for the case review trackers. It looks at systems, not at the performance of individual staff. Say this clearly to each facility, in the letter and in the first call. If the staff think that the assessment is an inspection, they will describe the hospital as it should be, and not as it is. WHO recommends an assessment of the current situation before MPDSR starts [[2, p. 11]](#mpdsr-impl-references).

### What to assess { #mpdsr-impl-readiness-topics }

Assess two levels, with two forms:

- **Facilities.** Use the Situation Mapping event program of the toolkit. It is based on the *situation mapping tool* in the WHO guidance [[2, p. 67]](#mpdsr-impl-references). [Annex B](#mpdsr-impl-annex-facility) lists the items, with 10 useful additions.
- **National level.** The situation mapping tool does not cover policy, coordination, funding, and access rules. Use the short form in [Annex C](#mpdsr-impl-annex-national).

The two levels explain each other. If most hospitals have no signed confidentiality agreements, the reason is probably not in the hospitals. It is possible that no national text exists that they could sign. In the same way, a national guideline can describe a complete process that no facility has ever received.

**Choose the facilities with care.** Include facilities of different levels, and both urban and rural areas. If you cannot include all of them, write down how you chose them, and do not present the result as a national figure. A list of hospitals that answered the telephone is not a sample of the country. Primary care facilities are often left out, although some deaths occur there or on the way to a hospital. In some places, most deaths occur in the community or on the way [[2, p. 16]](#mpdsr-impl-references).

### How to collect the information { #mpdsr-impl-readiness-collect }

There are three main methods. They answer different questions, and you can combine them.

**A desk review** uses documents and existing data: guidelines, reports, meeting minutes, HMIS data, and earlier assessments. It is fast, and it is possible without access to facilities. It is good for a first discussion with the Ministry. Its limit is that documents describe the plan more often than the practice. A desk review usually has little information on review practices, response, staff, and funding.

**A questionnaire to facilities** asks the staff directly, after a short remote orientation. It can cover many facilities without travel, and it gives a national picture that is good enough to plan the next phase. Its limit is that the answers are self-reported. A person can answer "yes" because the committee existed last year, because the question was not clear, or because "no" feels like a failure.

**A site visit** checks the evidence. The team reads the minutes, opens the register, and turns on the computer. It is the most reliable method, and also the slowest and the most expensive. You need it for one decision above all: to introduce a tracker in a specific facility.

A good sequence is to use the desk review to prepare the questions, the questionnaire to find the facilities that could be ready, and the visits to confirm it only in those facilities. In this way, the expensive method is used where it changes a decision.

Where travel is difficult, a remote questionnaire can cover many facilities in a short time.

![Figure 13. How to collect information from facilities at a distance](resources/images/MPDSR_IMPL_11_assessment_workflow.png)

These practices are useful:

- **Rewrite short labels as full questions.** The original tool uses labels such as "Quality improvement", as the following form shows. A "yes" to this label is not clear. Replace each label with a complete question.
- **Use an event program that can be repeated.** An assessment in DHIS2 can be done again once or twice a year and compared with the first one.
- **Translate the form** into the language that facility staff use at work.
- **Prepare paper forms.** Where the connection is poor, facilities complete the form on paper, and the state or district team enters it.
- **Use local staff and support their time.** Agree with the Ministry in advance on an allowance, communication costs, and supervision.
- **Check recent assessments first.** Do not ask again for information that was collected in the same year.

![Figure 14. Situation Mapping event program in the standard toolkit, with short labels](resources/images/MPDSR_SMT.png)

The first point has the largest effect on the quality of the answers. Compare these two questions:

- *Label:* "Maternal death review committee."
- *Full question:* "Has a committee in this facility met in the past three months to review maternal deaths?"

A facility with a list of members and no meetings can answer "yes" to the first one. The second one asks about an activity and a period, so the answer has only one meaning. Ask for a detail when the answer is "yes", such as the date of the last meeting. It takes a few seconds, and it makes the person look at the minutes.

### How to read the result { #mpdsr-impl-readiness-read }

The result of an assessment is usually a table with percentages and colors. Before you write the conclusions, look at how the numbers were made.

- **Report the topics that were not assessed.** If "unknown" answers are left out of a score, the score can look high while the most important topics are missing. Treat the result as preliminary until these topics are assessed.
- **Do not use an average alone.** A hospital can have a low average and still meet the conditions for the tracker.
- **Say who answered.** A focal person, a director, and a statistics officer can give different answers to the same question.
- **Look at the difference between types of facility.** A national average hides it.
- **Validate the result with the Ministry** before you use it for a decision.

This invented example shows the first point. A form has ten topics. A hospital answers "yes" to five, "no" to one, and "unknown" to four: funding, legal protection, access rules, and follow-up of actions. If the unknown answers are left out, the score is five of six, or 83%. If they stay in the calculation, it is five of ten, or 50%. Both numbers are correct, but they tell a different story. The report should say: "Five of ten topics are in place. Four topics, including legal protection, were not assessed."

**Write the report for a decision.** The Ministry does not need a chapter for each question. It needs to know which facilities could start, which problems are common to all, what is not known, and what it should decide now. Put this on the first page. Share the draft with the state teams before the validation meeting, because they often know why a result is strange.

### Where to look for weak points { #mpdsr-impl-readiness-weak }

Follow the results along the MPDSR cycle. In this way, a list of gaps becomes a story: up to this point the process works, and here it stops. These questions often show where:

- **From notification to review.** Which facilities notify deaths but have no active committee or review form?
- **From review to response.** Do action plans have a deadline and a responsible person? Who verifies the result?
- **Telephone and written notification.** Is a death reported by telephone within the time limit, while the written form comes later? A digital form closes this gap only if someone has the task of entering it.
- **Level of care.** Is there a difference between basic and comprehensive emergency obstetric care, or between rural and referral hospitals?
- **Shared problems.** Which gaps exist in almost all facilities? Training, access rules, and confidentiality agreements need a national answer, not a solution for each facility.

The last question helps to plan the budget. If one hospital has no internet, that hospital needs a connection. If nearly all the hospitals have no access rules, forty hospitals do not need forty solutions. They need one national rule, one letter, and one explanation.

## Step 5. Decide where to introduce the case review trackers { #mpdsr-impl-decide }

This is the most important decision of the project, and the most sensitive one. A hospital that is not selected can feel judged. A politician can ask why a region was left out. Clear rules, agreed before the results are known, make the decision easier to explain and harder to change under pressure.

### Screen each facility { #mpdsr-impl-decide-screen }

A small set of conditions helps to decide which facilities can start. The WHO mapping tool does not say which items are essential before the start, because this depends on the context [[2, p. 11]](#mpdsr-impl-references). These conditions are therefore a proposal of this guide. Agree on them with the Ministry, and test them in a few facilities before wider use.

![Figure 15. Screening of a facility for the case review trackers](resources/images/MPDSR_IMPL_12_screening.png)

| Group | Rule |
|---|---|
| **Introduce** | An active maternal committee exists, its reviews identify causes and modifiable factors, the equipment works, and staff are trained in DHIS2 |
| **Prepare** | An active maternal or perinatal committee exists, but one or more of the other conditions is missing |
| **Defer** | No active committee exists |

The order of the questions has a reason. The first question is about people who meet, because this is the condition that takes the longest to create. You can repair a computer in a week and train a data clerk in a few days. A committee that meets, trusts its chairperson, and discusses a death honestly needs months. If the committee does not exist, good equipment does not help.

A committee is *active* if it met at least once in each of the past two quarters, and has minutes. This follows the WHO advice to hold a regular meeting each month or each quarter, also when there are no deaths [[2, p. 12]](#mpdsr-impl-references). A condition without evidence counts as "No". [Annex D](#mpdsr-impl-annex-screening) contains the form and the evidence to check during a visit.

**Confidentiality is a separate condition.** A facility can be in the Introduce group without signed agreements, but it cannot enter a case until all the points in [Before the first case is entered](#mpdsr-impl-protect-before) are true. The reason for the separation is practical. The agreements usually depend on a national text, and it would be unfair to classify a good hospital as "not ready" because the Ministry has not finished it.

**Facilities with only a perinatal committee.** They are in the Prepare group, because these conditions are designed for the maternal tracker. If all the other conditions are met, the Ministry can decide to start with the perinatal tracker there. WHO accepts that one of the two processes is more advanced, but recommends that they are linked [[2, p. 25]](#mpdsr-impl-references).

**Three invented examples.** Hospital A meets each month, has minutes and completed review forms, a working computer, and two trained staff. It is in the *Introduce* group. Hospital B is larger and better equipped, and its committee also meets each month. But its forms contain only the medical cause, without modifiable factors. It is in the *Prepare* group, although its average score in the questionnaire was higher than the score of Hospital A. Hospital C has new computers from another project and an official committee list, but the last minutes are from the year before. It is in the *Defer* group. The equipment does not change this.

**Prepare the visit.** One visit takes about half a day. Tell the facility in advance which documents you want to see, and explain that the visit does not judge the care of any patient. Sit with the focal person first, and then with the director. Read the two most recent minutes together. Ask the focal person to show how the last death was notified, from the register to the report. At the end, tell the facility the result and the reasons. Do not let them learn it from a table that arrives by email.

### Support the facilities in the Prepare group { #mpdsr-impl-decide-prepare }

The Prepare group is usually where the investment has the best effect. These facilities already have people who meet and discuss deaths. They miss one or two things, and most of them can be solved in a few months.

Agree on one plan for each facility, with a date for the next screening. One page is enough: what is missing, what will be done, who does it, and by when. Use the same time to explain and sign the confidentiality agreements.

- **Only a perinatal committee is active.** Extend it to maternal deaths, or start a maternal committee. The facility director leads this, with the state or district team. It is easier to add two or three members to a group that works than to create a second group with the same people.
- **Reviews do not identify causes and factors.** The committee discusses the medical events and stops there. Introduce the review form, and do the first reviews together with a referral hospital. The MPDSR focal person can lead. A useful habit is to ask "Why?" several times. The woman died because she received blood too late. Why was it late? The store was closed. Why was it closed at night? This is where the modifiable factor appears.
- **Equipment does not work.** Repair or replace it. Then agree on who pays for the connection and the power each month, because a donated computer without a monthly budget stops within a year. The Ministry of Health and the partners decide this together.
- **Staff are not trained in DHIS2.** Organize basic DHIS2 training with the HMIS team. The training on the tracker comes later, just before the facility starts. Skills that are not used are forgotten in a few weeks.

### Support the facilities in the Defer group { #mpdsr-impl-decide-defer }

These facilities have no active committee, so a digital tool does not help yet. *Defer* does not mean that nothing happens. It means that the support is different: people first, and the tool later.

Appoint members, agree on terms of reference, and review the next deaths on paper with a referral hospital or a state team. Continue to notify each death.

WHO recommends members from different professions [[2, pp. 11-12]](#mpdsr-impl-references):

- **maternal deaths:** obstetrics, midwifery, anesthesiology, medicine, and pathology
- **perinatal deaths:** obstetricians, pediatricians or neonatologists, midwives, and neonatal nurses
- **both:** managers who can act on the recommendations, and a community representative

In a small facility, the committee is the staff who are available. WHO has a template for the terms of reference [[2, p. 68]](#mpdsr-impl-references). A small rural hospital with four people who meet regularly has a real committee. A regional hospital with fifteen names on a letter and no meetings does not.

If a facility has very few deaths, it can be difficult to keep the habit of meeting. It can join a neighboring hospital for its reviews, or use the meeting to follow up old actions and to discuss women who had serious complications and survived.

Screen the facility again when the committee is active.

### Plan for a small start { #mpdsr-impl-decide-start }

Expect few facilities to meet all the conditions at first. This can disappoint partners who hoped for a larger launch. Prepare them for it early. A small first phase is a normal result of an honest screening, and not a failure of the project.

Plan the first phase for a small number of facilities, and reserve part of the budget for those in the Prepare group. Choose facilities that are different from each other, for example one referral hospital and some district hospitals, so that you learn how the tool works in different conditions. Stay close to them. During the first two months, call each one every week, and visit or meet online for the first real review. Most of the changes to the forms will come from these first cases.

The maternal tracker usually comes first. The perinatal tracker also needs a committee that reviews stillbirths and neonatal deaths, with the forms to do it. There are usually more of these deaths, so the work is greater.

Do not let the perinatal process wait for the tracker. A committee that reviews maternal deaths can add a small selection of stillbirths during labor and deaths on the first day of life [[2, p. 25]](#mpdsr-impl-references). It can use paper forms for this.

### Decide which deaths to enter { #mpdsr-impl-decide-selection }

A review takes time. Reading a file, completing the form, and discussing the case can take several hours of work for several people. For maternal deaths, there is no choice: each one is reviewed. For stillbirths and neonatal deaths, a large hospital must often choose, and it should choose with a rule.

| Deaths | What WHO recommends | What to do in DHIS2 |
|---|---|---|
| Maternal | Review all of them [[2, p. 21]](#mpdsr-impl-references) | One record in the tracker for each death |
| Stillbirths and neonatal | Record basic data on all of them. Review all in a small facility, or a selection in a large one [[2, p. 21]](#mpdsr-impl-references) | Count all of them in the HMIS. Enter the reviewed ones in the tracker |

If you review a selection:

1. Start with 1 or 2 cases for each meeting. Later, 2 or 3 cases are possible [[2, p. 21]](#mpdsr-impl-references).
2. Write down how you choose. The easiest way is a fixed interval, for example each fifth death. An experienced committee can choose the deaths that are easier to prevent, such as stillbirths during labor [[2, p. 21]](#mpdsr-impl-references).
3. Show the number of deaths reviewed next to the number notified in each chart. The causes in the charts describe only the reviewed deaths.

An invented example: a referral hospital has about 60 stillbirths and neonatal deaths in a quarter. The committee meets each month and can study two of these cases well. This gives six reviews in a quarter, or one of ten deaths. The committee writes the rule "each tenth death in the register, starting with a number chosen at random". All 60 deaths are counted in the HMIS, and six are entered in the tracker. The report says: "6 of 60 perinatal deaths were reviewed. The causes and factors in this chart describe these 6 deaths."

After a year, the committee can change to a different rule, for example all deaths during labor of babies with a normal weight. This is a good decision, because these deaths are often easier to prevent. But the charts before and after the change cannot be compared. The percentage of deaths during labor will increase because of the rule, and not because the care became worse. Write the date of the change in the report.

WHO has a list of the minimum data for each birth and death [[2, p. 103]](#mpdsr-impl-references). Compare it with your HMIS forms and registers.

### Choose a national option { #mpdsr-impl-decide-options }

The decision belongs to the Ministry of Health, with its partners. The technical team prepares it, but does not make it. Give the Ministry a short note with the results of the screening, the conditions that are not met, the costs, and these three options as a starting point.

| Option | Choose it if | Consequence |
|---|---|---|
| **Do not deploy the trackers yet** | Confidentiality rules or funding are not in place | Reviews continue on paper. The dashboards show the situation mapping and simple counts |
| **Screen, verify, and then pilot** (recommended) | Rules and funding are agreed, and some facilities meet the conditions | The maternal tracker starts in the facilities that pass. The others follow a preparation plan |
| **Deploy to all proposed facilities without screening** | Not recommended, even if there is pressure to start everywhere | Many facilities receive forms that they cannot use |

The decision not to proceed is a valid result of the assessment. It can be the best result, if the money goes to the committees and to the confidentiality rules first. Write the decision down, with the reasons and the date on which the group will look at it again. Without a date, "not yet" easily becomes "never".

The third option will come up in most discussions. The argument is usually fairness: why should some hospitals have the tool, and others not? The answer is that a form that nobody can complete is not a benefit. It is one more task, and it produces empty charts that others will read as bad performance. What each hospital should receive is support that fits its situation.

### Consider equity { #mpdsr-impl-decide-equity }

Screening has a side effect. The facilities that pass are usually larger, closer to a city, and better supported. If the trackers start only there, the data says a lot about the places with more resources, and little about rural facilities, where many deaths can go unrecorded. After some time, the dashboard can give the impression that the problem is in the hospitals that report, because the others are silent.

Give the other facilities a simpler path, such as paper notification and reviews supported by a referral hospital or a state team. Make sure that at least the number of deaths arrives from everywhere. On each map and chart, show which areas do not take part. No reports from an area does not mean no deaths.

## Protect people and data { #mpdsr-impl-protect }

Death reviews work only if staff can speak without fear of blame, and if families can trust that the information is safe. WHO calls this principle "No Name, No Blame and No Shame". It rests on confidentiality, anonymity, and respect [[2, p. 51]](#mpdsr-impl-references) [[11]](#mpdsr-impl-references). If names become known, staff can be punished, and deaths can go unreported [[2, p. 51]](#mpdsr-impl-references).

Think about the situation of a midwife who was alone at night when a woman died. In the review, she can say that she called the doctor and nobody answered. This is exactly the information that the committee needs, because the call system can be improved. If she thinks that her words can reach the police, a newspaper, or her director, she will say that everything was done correctly. The review will find no modifiable factor, and the next woman will find the same problem. Confidentiality is therefore not only a duty to the people involved. It is a condition for good data.

A digital system changes the risk. A paper form is in one room, and few people can open the cabinet. A digital record can be opened from another city, searched by date and hospital, copied, and sent by message. The benefits are real, but the rules for paper are not enough.

Check that the national rules cover these points:

- **Confidentiality.** Who can see the records, and what can be shared.
- **Legal protection.** WHO describes two legal protections as essential: the data stays confidential, and nobody can use it in legal or disciplinary proceedings [[3]](#mpdsr-impl-references). A digital record is easy to copy and to search, so this protection becomes more important.
- **Separation from legal cases.** Lawyers can help to write the rules. They do not take part in the reviews [[2, p. 25]](#mpdsr-impl-references).

![Figure 16. Layers of protection around case records](resources/images/MPDSR_IMPL_13_access_layers.png)

The figure shows three layers around the case records. The outer layer is the rules, because technical settings cannot replace them. An administrator can restrict access to a program, but cannot stop a person with access from taking a photo of the screen. The inner layers reduce the number of people who can see a record, and the area that each one can see. The right side of the figure is often forgotten. Information can leave the protected area in a slide, a report, or an exported file, although all the settings are correct.

**Work on the culture, and not only on the agreement.** A signature does not make people feel safe. WHO describes ten strategies to reduce blame, such as regular meetings with all professions, a trained chairperson, and leaders who show that the purpose is to learn [[2, pp. 52-54]](#mpdsr-impl-references). What the director does after the first difficult review is more important than what the document says.

### Before the first case is entered { #mpdsr-impl-protect-before }

This is the complete list. No facility enters a case until all the points are true.

- [ ] A site visit confirmed the screening conditions.
- [ ] A written rule covers confidentiality. It protects staff who report deaths or take part in reviews, and says that the data is not used for legal or disciplinary action.
- [ ] Each review participant has signed a code of practice and a confidentiality agreement. See [Annex F](#mpdsr-impl-annex-agreement).
- [ ] Access in DHIS2 is restricted and tested, and a named person or team is responsible for it.
- [ ] A rule defines where the data is hosted, and for how long it is kept.
- [ ] The Ministry has decided which identifiers are used for mothers and babies.

The MPDSR focal person at the Ministry keeps this list for each facility, and signs it when it is complete. If one point is missing, the facility continues with paper. This can delay the start by some weeks. It is still faster than repairing the trust of the staff after a leak.

### If confidential information is shared by mistake { #mpdsr-impl-protect-breach }

It can happen in a good system. A slide shows a list of cases, a file goes to the wrong address, or a report includes a real name. Decide in advance what to do:

1. Tell the MPDSR focal person and the DHIS2 administrator on the same day.
2. Ask each person who received the information to delete it. Remove the file from shared folders, and replace it with a clean version.
3. Check what was visible, and for whom. If the information came from DHIS2, close the access that made it possible.
4. Decide with the legal or ethics unit if the family, the staff, or an authority must be informed. National law can require this.
5. Write down what happened and what you changed, without repeating the confidential information.

Treat the person who reports the mistake with respect. If the first person who speaks is punished, the next mistake will stay hidden.

### Decide which identifiers to use { #mpdsr-impl-protect-names }

In a paper review, the name is on the file, and nobody thinks about it. In DHIS2, you must decide for each field. Both standard trackers can hold names:

| Tracker | Field in the enrollment form | Required |
|---|---|---|
| Maternal | UID, an identifier that the system generates | Yes |
| Maternal | Full name of mother | No |
| Stillbirth and neonatal | ID or full name of the mother | Yes |
| Stillbirth and neonatal | ID or full name of the baby | Yes |

**Use a case number, and not a name, unless the Ministry has a clear reason.** WHO recommends case summaries without identities, also in a small facility where people can guess who the person was [[2, p. 19]](#mpdsr-impl-references). Records with names or full dates are not de-identified.

The most common argument for names is that they help to find duplicates, for example when two facilities report the same woman after a referral. This is a real problem. But you can solve it without names in the database. The two focal persons can compare the date, the age, and the referral, and call each other to confirm.

- In the maternal tracker, use the UID as the case number. Hide or remove the name field, so that users do not fill it in.
- In the stillbirth and neonatal tracker, do not remove the two required fields. Tell users to enter an ID, and change the label so that it does not ask for a name.
- Keep the list that connects the case number with the name on paper, at the facility, in a locked place. Use it to find duplicates.
- If a national law or procedure requires names in DHIS2, do not show the field in working lists, and never in dashboards or reports.
- If old records contain names, decide with the Ministry if they are needed before you move them to a new program.

### Configure access in DHIS2 { #mpdsr-impl-protect-configure }

The toolkit arrives with sharing settings and three user groups. They are a good start, but they do not know your country. After the import, a user can have more access than you expect, because DHIS2 combines several settings: the user role, the groups, the organisation units, and the access level of the program. Check all of them.

Use the three user groups of the toolkit, and add one for people who need only totals.

| User group | Typical users | Case records | Dashboards |
|---|---|---|---|
| MPDSR - Data capture | Staff who enter notifications and reviews | Capture and view | View |
| MPDSR - Access | Committee members and focal persons who need to see cases | View | View |
| MPDSR - Admin | DHIS2 administrators who maintain the configuration | None, unless the Ministry decides otherwise | View and edit |
| A new group, for example *MPDSR - Dashboard only* | Managers and partners who need totals | None | View |

The fourth group is important. Most people who ask for access to MPDSR want to follow the situation, and not to read cases. If the only choice is between full access and no access, they will receive full access. With a group for the dashboards, you can say yes without a risk.

After the import, check these settings:

1. **Public access.** Open the sharing settings of each MPDSR program and program stage. Set the public access to *No access*, for metadata and for data. Be careful with the tracked entity type *Person*: other programs can use it. Restrict it only if MPDSR is the only program that does.
2. **Admin group.** The toolkit guides give different information about its access to case data. Check it, and change it if necessary.
3. **Organisation units.** A user has three settings: data capture, data view (for dashboards and analysis), and search (for cases). Give each user the smallest area that the work requires in each setting. A national manager needs the national level for data view, but no organisation units for search.
4. **Access level of the program.** The default level is *Open*. For MPDSR, choose *Protected* or *Closed*. In a protected program, a user who finds a case outside the capture area must write a reason before it opens, and DHIS2 keeps a log. In a closed program, the case does not open. See [Access levels](#webapi_tracker_access_levels).
5. **Superusers.** A user with full authority can see all data, whatever the sharing settings are. Keep the number of these accounts small, and ask each person to sign the confidentiality agreement.
6. **Test.** Log in with one account of each group. Check what it can open, and what it cannot.

Repeat this check two times a year. People change position, and their accounts stay. Compare the list of users with the list of people who still have this task, and disable the accounts that are not needed.

### Dashboards, reports, and screenshots { #mpdsr-impl-protect-outputs }

Most of the people who will see MPDSR information will never log in to DHIS2. They will see a slide, a printed report, or a picture in a message. Apply the same care there.

- **Do not add lists of cases to dashboards.** A list shows each record, and can include the hospital, the date of death, and sometimes the name.
- **Check each screenshot before you share it.** Use invented data in reports, slides, and training materials.
- **Combine small numbers.** In a district with one or two deaths, the period and the cause can be enough to recognize a person, even without a name. Show a longer period or a larger area.
- **Do not name facilities or staff** when you present findings outside the review committee.
- **Do not share case forms outside the committee** without a clear written agreement. You can share minutes and reports [[2, p. 70]](#mpdsr-impl-references). Check first that they contain no names.

An example shows why small numbers are a risk. A quarterly report says that a district had one maternal death, in a woman of 19 years, after an unsafe abortion. There is no name. But in a small district, everybody knows which young woman died in that period, and now everybody also knows why. The report should give the total for the region, or for the whole year, and describe the cause in a larger group.

## Run a review meeting with the tracker { #mpdsr-impl-meeting }

The review meeting is the center of MPDSR, and the tracker must serve it. A frequent mistake is to turn the meeting into a data entry session: one person types, the others wait, and the time for the discussion is gone. WHO recommends that the forms are completed before the meeting, so that the time is used for recommendations and actions [[2, p. 26]](#mpdsr-impl-references).

This section describes a simple way to combine the two. It is written for the MPDSR focal person and the chairperson.

### Before the meeting { #mpdsr-impl-meeting-before }

Two people prepare the cases. WHO recommends at least two, so that the work continues when one of them is absent or leaves [[2, p. 25]](#mpdsr-impl-references). They read all the sources, and not only the patient file: the registers of admission, labor, and surgery, the laboratory results, and the referral note. If the woman was treated in another facility, they ask for its information too.

They complete all the stages of the tracker except the last one. Then they write a short summary for the discussion: what happened, at what time, who was called (by role, and not by name), and what was available. The times are the most useful part. "The woman arrived at 21:10, and the surgery started at 01:30" gives the committee more to discuss than a page of clinical notes.

They also look for contradictions. If the register says that the baby was born alive and the file says stillbirth, the committee must know it. Do not correct it silently in the system.

Finally, they print or open two things: the list of open actions from the last meeting, and the number of births and deaths in the period.

### During the meeting { #mpdsr-impl-meeting-during }

WHO gives an example of an agenda [[2, p. 56]](#mpdsr-impl-references). Adapted to a facility that uses the tracker, it looks like this:

1. Read the code of practice together. It takes one minute, and it reminds everybody of the purpose.
2. Read the action register. Ask for each open action: was it done, and how do we know?
3. Look at the numbers for the period. If there were no deaths, record this, and use the time for the actions.
4. Present the summary of the case, without names.
5. Discuss the care step by step, and compare it with the clinical guidelines. Agree on the cause.
6. Identify the delays and the modifiable factors. Separate what the facility can change from what others must change.
7. Agree on a few actions, each with a responsible person and a date.

The chairperson protects the discussion. This person does not need to be the most senior doctor. WHO also suggests nurses and midwives for this role [[2, p. 26]](#mpdsr-impl-references). A good chairperson changes the question "Who did this?" into "What made this possible?", and asks the junior staff to speak before the senior staff.

Do not enter data during the discussion. One person takes notes. If the meeting has a screen, use it to show the summary, and not the open case record.

### After the meeting { #mpdsr-impl-meeting-after }

On the same day, the focal person completes the last stage of the tracker, and corrects the cause of death if the committee changed it. The focal person then writes the actions in the register, and sends the minutes to the members, without names. Actions for the district go to the district office in the same week.

Give feedback to the staff who were not in the meeting. A short message is enough: "We reviewed one death. We learned that the emergency box was not complete. From Monday, the head of each shift checks it." When people see that a review leads to a change, they report the next death more willingly.

New committees should start with one or two cases, and study them well [[2, p. 21]](#mpdsr-impl-references). A meeting that discusses eight cases in one hour produces eight times the same recommendation: "Improve the quality of care."

## Follow up the response { #mpdsr-impl-response }

The response is the purpose of MPDSR. All the other steps exist to reach it. It is also the step that most often fails, and it fails silently. A missing notification is visible in a report. A recommendation that nobody followed is visible only when the same problem causes another death.

A common problem is that an action has an owner, but no due date and no register. Then nobody knows if it was done. WHO describes weak monitoring of the response as a common feature of MPDSR [[2, p. 36]](#mpdsr-impl-references). In a survey of 17 countries in East and Southern Africa, most reported that they had no system of accountability to act on the recommendations [[12]](#mpdsr-impl-references).

In version 1.0.0, the last stage of both trackers records delays and modifiable factors. It has no field for actions, as the following form shows. The System Design Guide mentions actions in its description of the trackers, but the forms do not include them.

![Figure 17. Last stage of the stillbirth and neonatal tracker: delays and modifiable factors, without actions](resources/images/MPDSR_newborn_CDMF.png)

### Write an action that can be done { #mpdsr-impl-response-smart }

Many recommendations are too general to follow. "Improve the management of bleeding" is correct, but nobody can say when it is finished. WHO recommends SMART recommendations: specific, measurable, appropriate, relevant, and time-bound [[2, pp. 36-37]](#mpdsr-impl-references). Compare these invented examples:

| General | SMART |
|---|---|
| Train the staff on bleeding after birth | The head midwife organizes a one-hour practice session for all delivery staff before 30 June, and keeps the list of participants |
| Improve the supply of blood | The hospital director writes a night procedure for the blood store before 15 May, and puts it on the wall of the delivery room |
| Sensitize the community | The community representative and a midwife explain the danger signs at the monthly meetings of three villages before the end of September |

The word "appropriate" has a special meaning here: is the action possible for the person who receives it? A ward cannot build a road. If the action belongs to another level, address it to that level, with a person who follows it up.

### Use a simple action register { #mpdsr-impl-response-register }

Start with a register on paper or in a spreadsheet:

1. Write each action as a SMART recommendation: specific, measurable, appropriate, relevant, and time-bound [[2, pp. 36-37]](#mpdsr-impl-references). Give it one responsible person, a due date, and a status. See [Annex E](#mpdsr-impl-annex-action).
2. Read the open actions at the beginning of each committee meeting.
3. Close an action only when there is evidence that it was done.
4. Send the actions that the facility cannot solve to the district or state level.
5. Count the actions each quarter: agreed, done, and late. The WHO catalogue has a target for facilities: more than 80% of the recommendations implemented [[2, p. 110]](#mpdsr-impl-references).
6. Share the results. WHO suggests a summary report each quarter for a facility or district, and each year or every two years for the national level [[2, p. 26]](#mpdsr-impl-references). Community representatives can help to follow the actions [[2, p. 40]](#mpdsr-impl-references).

The third point needs discipline. "The director said that it was done" is not evidence. A copy of the procedure, a duty list, or a visit to the storeroom is. It does not need to be a formal document. It needs to be something that another person can check.

The fourth point needs an agreement with the district. A facility that sends the same request three times without an answer will stop asking. Ask the district office to answer each request within an agreed time, also when the answer is no.

### Bring the follow-up into DHIS2 later { #mpdsr-impl-response-digital }

When the register works, there are two ways to bring it into DHIS2:

- Add the number of actions agreed and implemented to an aggregate data set. This is enough for the indicator on recommendations implemented. It is simple, and it works for facilities that do not use the tracker.
- Add a stage for actions to the tracker, with one event for each action. This gives more detail, but it needs regular updates after the review is closed.

Do not start with the digital solution. A form for actions does not create the habit of checking them. If the register is empty after six months on paper, it will also be empty in DHIS2.

## Check the quality of the data { #mpdsr-impl-quality }

A dashboard shows the deaths that were reported, not the deaths that occurred. If notifications are not compared with registers or HMIS data, the program does not know how many deaths are missing. In this situation, an increase in the number of deaths can mean better reporting. This often happens in the first year of a good MPDSR system. Warn managers about it before they see the first chart, because an increase that comes without an explanation looks like a failure.

| Check | How often | Who |
|---|---|---|
| Compare ward, mortuary, and health information records | Each month | Facility statistics staff and the review committee |
| Check all deaths of women of reproductive age, also outside the maternity ward. Was the woman pregnant, or did a pregnancy end in the past 42 days? [[2, p. 15]](#mpdsr-impl-references) | Each month | Review committee |
| Compare notified deaths with the deaths in the HMIS and in civil registration [[2, p. 120]](#mpdsr-impl-references) | Each quarter | State or district team |
| Compare notified deaths with the number of expected deaths, from national or international estimates [[2, p. 120]](#mpdsr-impl-references) | Each year | National level |
| Ask facilities to report zero deaths, so that "no deaths" and "no report" are different [[2, p. 12]](#mpdsr-impl-references) | Each month | HMIS team |
| Check that each notified maternal death has a review. The WHO target is 100% [[2, p. 111]](#mpdsr-impl-references) | Each quarter | Review committee |
| Check that the selection of stillbirths and neonatal deaths follows the written rule | Each quarter | Review committee |
| Check the percentage of deaths with an unknown cause | Each quarter | Maternal and child health program |
| Check the quality of a sample of reviews: minutes, causes, factors, and actions. A review rate of 100% does not show that the reviews were good | Each quarter | National level, with state teams |

### Compare the sources { #mpdsr-impl-quality-sources }

The most useful check needs no new technology. Take the same month and the same facility, and put three numbers next to each other: the deaths in the registers, the deaths in the monthly HMIS report, and the deaths in the tracker. If they are different, look for the reason together with the facility. These reasons are common:

- a death outside the maternity ward
- a woman who was referred, and counted in two places
- a report sent before the end of the month
- a death that nobody wanted to classify

Do not correct one number to match the other before you know the reason. The difference is a finding. If the HMIS has eight deaths and the tracker has five, the three missing deaths also have no review.

### Compare with the expected number { #mpdsr-impl-quality-expected }

The comparison between systems does not find the deaths that are missing in all of them. For this, use an estimate. This is an invented example.

A district has about 20,000 live births in a year. The national estimate of the maternal mortality ratio is 400 deaths for each 100,000 live births. The expected number is 20,000 × 400 ÷ 100,000 = 80 maternal deaths in a year. The district notified 30. This means that the system hears about 38% of the expected deaths.

The estimate is not exact, and a district can be better or worse than the national average. Do not use it to criticize one facility. Use it to ask the right question: where are the other deaths? The answer is often in the community, in private hospitals, or in areas without reports.

### Read the trends with care { #mpdsr-impl-quality-trends }

Show the number of facilities that reported next to the number of deaths. Without it, users cannot interpret a trend. If the number of deaths decreased by 20% and the number of facilities that reported also decreased by 20%, the situation did not improve.

Ask three questions before you explain a change: did the number of reports change, did the rules or the forms change, and are the numbers large enough? Only when the answer to the first two is "no" and to the third is "yes", look for a change in the care itself.

## Train users { #mpdsr-impl-training }

A training on MPDSR teaches two different things. One is how to use a form. The other is how to talk about a death without looking for a guilty person. The second one is more difficult, and it is often reduced to a slide.

Use a training of trainers: train a small team first, and then the next level. The training can be virtual if travel is not possible. In this case, use shorter sessions on several days, and give the participants tasks between them. A full day in front of a screen with a poor connection does not work.

For the MPDSR process, use existing materials. WHO lists courses and a training of trainers package from its partners [[2, p. 19]](#mpdsr-impl-references).

Cover the MPDSR process and the system together. Participants need to know why a question is asked before they learn where to enter the answer. If they do not understand what a modifiable factor is, they will choose an answer at random, and the chart will show it as a fact.

| Part | Content | Participants |
|---|---|---|
| 1. The MPDSR process | National guidelines, the cycle, roles, review without blame | All |
| 2. Confidentiality | The rules, the agreement, what can be shared | All |
| 3. DHIS2 basics | Log in, organisation units, navigation | Users who are new to DHIS2 |
| 4. Data entry | Notification, investigation, and review with invented cases, on web and Android | Data entry staff and focal persons |
| 5. Cause of death | How to choose the group and the specific cause | Clinicians and focal persons |
| 6. Data use | Read the dashboards, prepare a review meeting | Committees and managers |
| 7. Follow-up | Action register, support contacts, next practice session | All |

Plan about half of the time for practice. Prepare three invented cases with a short patient file for each: one simple case, one with a referral, and one with missing and contradictory information. The third one is the best teacher. Let the participants play a review meeting with the case, with a chairperson and different roles, and discuss afterwards how the conversation felt. Then let them enter the result in the training instance.

These practices help:

- Train on the version that users will use, after the program has approved it.
- Keep a training instance open after the course, so that trainers can practice.
- Collect the changes that participants ask for, and decide on them as a group. Plan time for one more round of changes after the training.
- Train at least two people in each facility to collect the data and prepare the cases. WHO recommends this number [[2, p. 19]](#mpdsr-impl-references). Trained staff can leave or change position. A team of trainers in each state or district is more stable than one expert.

### Support after the training { #mpdsr-impl-training-support }

Many facilities have only a few maternal deaths in a year. This is good news, but it means that months can pass between the training and the first real case. By then, people have forgotten the steps. Plan for this:

- Give each facility a two-page guide with screenshots of invented cases.
- Name one person in each state or district who answers questions, and publish the telephone number.
- Ask each facility to enter one invented case in the training instance each quarter.
- When a facility has its first real review, join it online or in person.

## Work in fragile settings { #mpdsr-impl-fragile }

Conflict, displacement, and limited access affect the MPDSR process and the implementation work. In these settings, women and babies can face a higher risk, and the system that should record their deaths is weak. This creates a strong wish to act quickly. The question is which action helps.

### First, decide if this is the right time { #mpdsr-impl-fragile-phase }

WHO gives different advice for each phase [[2, pp. 47-48]](#mpdsr-impl-references):

| Phase | WHO advice | What it means for the toolkit |
|---|---|---|
| **Acute:** the first 6 months after the disruption | Do not implement MPDSR. Count deaths with rapid surveillance, and restore essential health services | Do not introduce the trackers. Use a simple count of deaths |
| **Stabilized:** essential services work | Consider MPDSR. First strengthen services and quality of care. Start with health facilities, and add the community later | Follow the five steps in this guide, with a small number of facilities |
| **Refugee settings** | MPDSR is possible, together with the host government and inside the national system. Use its forms if they exist | Use the national DHIS2 configuration. Do not create a separate one |

The advice for the acute phase can seem surprising. Why not learn from each death when many women are dying? The reason is that a review leads to recommendations, and in the first months nobody has the staff, the supplies, or the safety to carry them out. The same staff are needed to provide care. In this phase, it is more useful to know how many deaths occur and where, so that services can go there.

One country can have areas in different phases. Decide for each area, and not for the whole country. The phase can also change in both directions. If fighting returns to an area, the facilities there go back to simple counting, and the tracker waits.

When you introduce MPDSR in these settings, keep the system simple and flexible, work in stages, and use a simpler list of causes [[2, p. 48]](#mpdsr-impl-references). Give most attention to the response: MPDSR is successful only if the recommendations can be implemented [[2, p. 48]](#mpdsr-impl-references).

**Think about safety before data.** Experts who work in these settings also warn that a review with blame can do harm, and that the safety of health workers needs attention [[13]](#mpdsr-impl-references). A record that shows which hospital treated which patient on which date can be dangerous for the staff and for the family. Ask who could want this information, and what would happen if they had it. If the answer worries you, collect less: no names, no exact dates, and no small places. Host the data where the Ministry can protect it.

### Plan for interruptions { #mpdsr-impl-fragile-plan }

In a stable country, a delay is an exception. In a fragile setting, it is normal, and the plan should expect it.

**Travel.** Site visits and workshops can be cancelled from one day to the next. Plan the remote alternative from the start, and not as an emergency solution: remote meetings, remote orientation, and data collection by facility staff. For each mission or workshop, agree in the first work plan on a date after which the remote alternative starts. Without this date, everybody waits for the travel permission, and the project loses months.

**Power and internet.** Keep a paper process for all facilities, also after the tracker starts, with data entry at a higher level when the facility has no connection. The DHIS2 Android Capture app can also work without a connection and send the data later. In this case, the device itself contains confidential records. Protect it with a password, and agree on what to do if it is lost.

**Areas that cannot take part.** Describe the coverage in each table and chart, so that missing areas are visible. Write "9 of 12 regions", and not "national".

**Areas that move at different speeds.** Different parts of the country can have different administrations, partners, or guidelines. Use compatible configurations, with the same definitions and the same codes, so that some areas can start and the data can be combined later.

**Staff who leave.** Trained people move, or are displaced. Do not depend on one expert in each place. Build a group of trainers in the state or district teams, repeat the training each year, and keep the materials where a new person can find them.

## Plan and budget { #mpdsr-impl-plan }

A realistic plan helps to protect the quality of the work. If the plan promises a national system in three months, the team will skip the screening to keep the promise.

The following plan is indicative. The first steps can take about three months. Validation, screening, and the preparation of facilities need more time.

![Figure 18. Indicative plan for the first year](resources/images/MPDSR_IMPL_14_plan.png)

**Months 1 to 3** produce documents and decisions: the scope, the mapping, a first version in the test instance, and the first results of the assessment. Nothing changes yet for the facilities. Partners can become impatient, so show them the intermediate results each month.

**Months 3 to 6** depend most on other people. The Ministry validates the results, the legal unit works on the confidentiality text, and the teams visit the facilities. If this phase takes longer, do not take the time from the next one.

**Months 6 to 12** are the pilot. A few facilities enter real cases and hold their reviews with the tracker. The most important result of the pilot is not the number of cases. It is what you learn: which questions nobody can answer, how long the entry takes, and if the actions are followed up.

**After month 12**, the Ministry decides on the expansion with this experience. More facilities can join when they pass a new screening.

### The team { #mpdsr-impl-plan-team }

The team is small, but each role is necessary. In a small country, one person can have two roles. A project without a focal person at the Ministry, or without a DHIS2 administrator who stays after the end, should not start with the trackers.

| Role | Main tasks | When |
|---|---|---|
| MPDSR focal person at the Ministry | Leads the working group, approves content, and follows the approvals | All steps |
| DHIS2 administrator at the Ministry | Installation, access, instances, and user support | All steps, and after the project |
| Clinical expert | Causes of death, and the content of the review forms | Steps 2 and 3 |
| DHIS2 implementer (HISP group) | Mapping, configuration, tests, and training of trainers | Steps 2 to 5 |
| State or district teams | Assessment, screening visits, and supervision | Steps 4 and 5, and after |
| Facility focal person and data entry staff | Notification, data entry, and the action register | When the facility starts |

**Estimate the workload.** Enter 10 invented cases in the test instance and measure the time. Multiply it by the number of deaths that each facility expects in a year. Do this for each tracker.

An invented example: the entry of one maternal case takes 40 minutes, and the collection of the information takes three hours. A hospital with 24 maternal deaths in a year needs about 88 hours, or 11 working days. This is possible for one focal person with a backup. The same hospital has 180 stillbirths and neonatal deaths. If it reviews all of them, with two and a half hours for each, it needs 450 hours, or more than 50 working days. With a selection of one in ten, it needs less than 6. This calculation often explains better than any argument why the perinatal tracker needs its own decision.

### Budget items { #mpdsr-impl-plan-budget }

Costs differ too much between countries to give an amount here. Use this section to ask for national prices. Separate the costs of the introduction, which are paid once, from the yearly costs, which continue. Most budgets describe the first group well and forget the second.

**Technical assistance** covers the mapping, the configuration, the tests, and the training of trainers. Add time for one round of changes after the training, because the participants will find problems that nobody saw before.

**Meetings and workshops** include the working group, the clinical approval, and the validation. Plan for a second date if the first one is postponed.

**The readiness assessment** needs more than a form. Include support for the time of facility staff, communication costs, translation, and printed forms.

**Site visits** for the screening are often calculated once. Facilities in the Prepare group need another visit after about 6 months.

**Devices, internet, and backup power** have a purchase price and a monthly price. The second one decides if the equipment still works after a year. Include repairs.

**Training** includes the first course, practice sessions, and a yearly repeat for new staff.

**Supervision and review meetings** are the heart of the system, and they are easily forgotten because they look like normal work. Include the transport for committee members who come from other facilities, and refreshments for long meetings.

**DHIS2 hosting, administration, and user support** continue after the project. Agree with the HMIS team on who pays for them.

Also reserve a small amount for the response. Many actions cost little, such as a lock, a lamp, or a printed protocol, but they fail because no budget line exists. A committee that can solve small problems quickly keeps its motivation.

### After the end of the project { #mpdsr-impl-plan-after }

A project ends, and the deaths continue. The system survives if it became part of the normal work of the Ministry before the partner left. Look for these signs:

- MPDSR is a fixed point in the quarterly meetings of the maternal health program, and the dashboard is used there.
- The DHIS2 administrator at the Ministry can add a facility, create a user, and repair a failed job without external help.
- The costs of the connection, the hosting, and the training are in the yearly budget of the Ministry or of a named partner.
- The MPDSR tasks are in the job descriptions, and not only in the memory of the people who were trained.
- One person decides on changes to the forms, and keeps the log of the changes.

If several of these signs are missing, use the last months of the project for them, and not for more facilities. Ten facilities that continue are better than fifty that stop.

### Follow the progress { #mpdsr-impl-plan-monitor }

Follow the implementation itself, and not only the deaths. These measures are a suggestion, and they do not replace the [WHO core indicators](#mpdsr-impl-map-core). Choose the ones that the working group can collect without extra work.

| Measure | Shows |
|---|---|
| Percentage of toolkit indicators with a data source | Progress of the mapping and of new data |
| Percentage of proposed facilities that were screened on site | Progress of Step 5 |
| Percentage of facilities that moved from Prepare to Introduce | Result of the preparation |
| Percentage of notified maternal deaths with a completed review | Use of the tracker |
| Percentage of agreed actions that were implemented | Response |

Discuss them in the working group each quarter. The fourth and the fifth are the most important. If facilities enter cases but do not complete the reviews, the tracker has become a register of deaths. If the reviews are complete but the actions are not implemented, the system describes the problem and does not solve it. In both cases, stop the expansion, and find the reason first.

## Checklist { #mpdsr-impl-checklist }

| Step | Complete when |
|---|---|
| 1. Prepare | The working group meets. The scope is written. The official letters are signed |
| 2. Compare | Each indicator has a class. The Ministry has agreed on the priority gaps |
| 3. Adapt | The program has approved causes, indicators, and dashboards. Users have tested the forms |
| 4. Assess | The Ministry has validated the national and facility results in writing. Missing topics are listed |
| 5. Decide | The Ministry has chosen an option. Each proposed facility has been screened on site. Facilities in the Prepare group have a plan |
| Before data entry | All the points in [Before the first case is entered](#mpdsr-impl-protect-before) are true |
| After 6 months | Facilities in the Prepare group are screened again |

## Annex A. Mapping sheet { #mpdsr-impl-annex-mapping }

Use one row for each toolkit indicator. The rows in this table are examples.

| Toolkit or WHO indicator | Numerator | Denominator | Class | National equivalent | Comments |
|---|---|---|---|---|---|
| Maternal deaths notified within 24 hours (%) | Facility maternal deaths notified within 24 hours | Facility maternal deaths notified | Fully computable | Same indicator in the national tracker | The national version also records how the death was notified |
| Deaths within 24 hours of arrival (%) | Facility maternal deaths less than 24 hours after admission | Facility maternal deaths | Partially computable | Average length of stay before death | Times of admission and death exist. Add the 24-hour limit |
| Institutional maternal mortality ratio | Maternal deaths in health facilities | Deliveries in health facilities | Fully computable | Both numbers exist, in two systems | Combine the tracker and the HMIS. Check the period and the area. Some countries use live births: write which one you use |
| Recommendations implemented (%) | Recommendations implemented | Recommendations made | Needs new aggregate data | None | Requires an action register |
| Reviewed deaths by delay (%) | Reviewed deaths with each delay | Reviewed maternal deaths | Needs case data | None | Requires a review |

Add these columns if they are useful: data set or program, responsible person, decision of the working group, and date.

## Annex B. Facility questions { #mpdsr-impl-annex-facility }

This list has 38 items, with the answers Yes, No, and Unsure. A "Yes" can open two more questions: who is responsible, and how the process works. Of the 38 items, 28 come from the WHO situation mapping tool [[2, p. 67]](#mpdsr-impl-references). The 10 items in *italics* are additions.

| Topic | Items |
|---|---|
| Governance and committees (7) | Quality improvement committee; maternal death review committee; perinatal death review committee; other committees, such as child death or near-miss; *guidelines, procedures, and non-punitive policies*; legal protection for staff in reviews; confidentiality agreements |
| Certification and notification (6) | Death certification; maternal death notification; *maternal deaths notified within 24 hours*; perinatal death notification; *ward registers compared with mortuary and health information records*; births and deaths notified to civil registration |
| Registers and forms (11) | Perinatal death certificate; birth certificate; birth register (paper, electronic); postnatal register (paper, electronic); maternal death review form; perinatal death review form; births and deaths recorded in the HMIS; burial permit; other forms |
| Community (7) | Community outreach; community birth register; data on maternal deaths, stillbirths, and neonatal deaths in the community; verbal autopsy tools; social autopsy tools |
| Review and action (3) | *Reviews identify medical causes and modifiable factors*; *time-bound action plans with focal persons*; *documented improvement after recommendations* |
| Information system and staff (4) | *Computers, internet, and backup power*; *complete patient files stored securely*; *staff trained in DHIS2*; *staff trained in MPDSR* |

Write each item as a full question. For example: "Does this facility have a committee that reviews maternal deaths?"

## Annex C. National questions { #mpdsr-impl-annex-national }

Ask these questions to the national MPDSR focal person in a short online form.

| Topic | Questions |
|---|---|
| Policy | Is there an approved national policy, strategy, or guideline? When was it last updated? Does it cover identification, notification, review, and response for maternal deaths, stillbirths, and neonatal deaths? |
| Governance | Is there a national body that leads MPDSR? Is there a national coordinator? Does it have terms of reference? How many times did it meet in the past 12 months? How is it connected to the states? |
| Notification | Is a maternal death a notifiable event by national policy? What are the time limits for facilities and communities? Where are deaths notified with a standard procedure: public facilities, private facilities, communities? How does the program check that notifications are complete and on time? |
| Review | Where are deaths reviewed with a standard procedure? Does the national level have figures on deaths notified and reviewed? How is the quality of reviews checked? |
| Response | Is there a process to turn recommendations into actions? Does each action have an owner and a due date? Is completion checked? Was a national report shared in the past 12 months? |
| Protection | Which protections are written into national arrangements? Can review data be used in legal or disciplinary proceedings? Who is responsible for access to the records? |
| Digital readiness | How are notifications and reviews recorded today? Are these ready: leadership, access rules, trained staff, power and internet, DHIS2 support, and funding? |
| Context | How much did insecurity or limited access disrupt MPDSR in the past 12 months? |

## Annex D. Facility screening form { #mpdsr-impl-annex-screening }

This form is a proposal. Test it before wider use. State or district teams complete it during a visit, together with the MPDSR focal person and the health information staff.

| No. | Condition | Evidence to check on site | Met? |
|---|---|---|---|
| 1a | The facility has an active maternal death review committee | List of members, and minutes of at least one meeting in each of the past two quarters | Yes / No |
| 1b | The facility has an active perinatal death review committee (it can be the same committee) | List of members, and minutes from each of the past two quarters that show reviews of stillbirths and neonatal deaths | Yes / No |
| 2 | Reviews identify medical causes and modifiable factors | Completed review forms from the past 6 months | Yes / No |
| 3 | Computers, internet, and backup power work | Equipment seen working during the visit | Yes / No |
| 4 | Health information staff are trained in DHIS2 | Training record from the past 24 months | Yes / No |

**Result:**

- **Introduce:** 1a, 2, 3, and 4 are Yes.
- **Prepare:** 1a or 1b is Yes, but not all the conditions for Introduce are met.
- **Defer:** 1a and 1b are No.

**Before data entry:** check the list in [Before the first case is entered](#mpdsr-impl-protect-before).

## Annex E. Action register { #mpdsr-impl-annex-action }

The rows in this table are invented examples.

| No. | Date | Problem found | Action | Owner (role) | Due date | Status | Evidence |
|---|---|---|---|---|---|---|---|
| 1 | 2027-02-10 | Magnesium sulfate stored far from the delivery room | Keep an emergency box in the delivery room, and check it each week | Head of maternity | 2027-02-28 | Done | Weekly check sheet |
| 2 | 2027-02-10 | No blood available at night | Agree on a night procedure with the regional blood bank | Hospital director | 2027-03-31 | Open | |
| 3 | 2027-03-12 | Late referral from two health centers | Share the referral criteria and a contact number | District health office | 2027-04-15 | Late | Moved to state level |

Do not write the names of patients in the register, or of the staff who gave the care. For the owner, the role is enough if one person has that role.

## Annex F. Scope page, code of practice, and confidentiality agreement { #mpdsr-impl-annex-scope }

### Scope page { #mpdsr-impl-annex-scope-page }

| Heading | What to write |
|---|---|
| Purpose | One sentence. For example: "Find out how the national system can use the MPDSR toolkit" |
| Results at the end | A list of documents and configurations, with dates |
| Not included | For example, devices, internet connection, and national rollout |
| Changes to current reporting | Which forms change, and which stay the same |
| Members and contact persons | Name, department, and role |
| Approvals | Each letter or validation, who signs it, and the date |
| Ownership | Who owns the configuration, the data, and the reports |
| After the end date | Who decides on the next phase, and when |

### Points for a confidentiality agreement { #mpdsr-impl-annex-agreement }

WHO has a sample code of practice for meetings [[2, p. 69]](#mpdsr-impl-references) and examples of agreements [[2, p. 57]](#mpdsr-impl-references). Use them as a base, and add the points on digital records.

Ask the legal or ethics unit of the Ministry to write the final text, in line with national law. These points are a starting list:

- The purpose of the review is to improve care, and not to find a guilty person.
- Review information is not used for legal or disciplinary action.
- What the participant hears or reads in a review is confidential, also after the end of the work.
- Documents and photos of cases do not leave the review, and are not shared by message or email.
- Names of women, babies, families, and staff do not appear in minutes, reports, or slides.
- The participant uses a personal DHIS2 account and does not share the password.
- What happens if someone breaks the agreement, and who to inform.
- Name, role, date, and signature.

## Terms and abbreviations { #mpdsr-impl-abbreviations }

| Term | Meaning |
|---|---|
| Access level | A setting of a tracker program that controls who can open a case from another area |
| Aggregate data | Totals for a facility and a period, without information on individual cases |
| CRVS | Civil registration and vital statistics: the official system that registers births and deaths |
| Event program | A DHIS2 form where each record is independent, for example one assessment of a facility |
| Focal person | The person who is responsible for MPDSR in a facility, district, or state |
| HISP | Health Information Systems Programme, the network that supports DHIS2 in countries |
| HMIS | Health management information system |
| ICD-10, ICD-11 | International Classification of Diseases, 10th and 11th revision |
| ICD-MM, ICD-PM | WHO groups of causes for maternal deaths (ICD-MM) and for stillbirths and neonatal deaths (ICD-PM), based on ICD-10 |
| Institutional maternal mortality ratio | Maternal deaths in health facilities for each 100,000 deliveries in health facilities [[2, p. 117]](#mpdsr-impl-references) |
| Instance | One installation of DHIS2, with its own users and data |
| Maternal death | The death of a woman during pregnancy or within 42 days after its end, from a cause related to the pregnancy or its management. Accidental causes are not included [[2, p. 5]](#mpdsr-impl-references) |
| Metadata | The configuration of DHIS2: forms, indicators, dashboards, and user groups |
| Modifiable factor | Something that contributed to a death and that can be changed, for example a missing medicine |
| MPDSR | Maternal and perinatal death surveillance and response |
| Neonatal death | The death of a baby within the first 28 days of life [[2, p. 6]](#mpdsr-impl-references) |
| Organisation unit | A place in the DHIS2 hierarchy, for example a facility or a district |
| Perinatal death | In this guide and in the toolkit, a stillbirth or a neonatal death. **The WHO definition of perinatal mortality is narrower:** stillbirths, and deaths in the first 7 days after birth [[2, p. 6]](#mpdsr-impl-references). Use the WHO definition for the perinatal mortality rate |
| SMART | Specific, measurable, appropriate, relevant, and time-bound |
| Stillbirth | For international comparison, the death of a fetus before birth, with a weight of 1,000 g or more, or after 28 weeks or more of pregnancy. Use the national definition in the country [[2, p. 5]](#mpdsr-impl-references) |
| Three delays | The delays in deciding to seek care, in reaching care, and in receiving adequate care |
| Tracker program | A DHIS2 form that follows one case through several stages |
| UNFPA | United Nations Population Fund |
| Verbal autopsy | An interview with the family to find the probable cause of a death outside a facility |
| WHO | World Health Organization |
| Zero reporting | A report that says that no deaths occurred in the period |

In this guide, *state* means the first level below the national level. Your country can use a different name, such as region or province.

## Resources { #mpdsr-impl-resources }

- [MPDSR System Design Guide](#rmncah-mpdsr-design)
- [MPDSR Installation Guide](#rmncah_mpdsr-installation)

These parts of the WHO guidance [[2]](#mpdsr-impl-references) are useful as templates:

| Template | Page |
|---|---|
| Situation mapping tool | 67 |
| Terms of reference for a review committee | 68 |
| Code of practice for meetings | 69 |
| Minutes and action items | 71 |
| Monthly summary form for facilities | 78 |
| Maternal death case review form | 82 |
| Stillbirth and neonatal death case review form | 94 |
| Minimum perinatal data set | 103 |
| Monitoring framework and indicators | 104 |

## References { #mpdsr-impl-references }

1. Kinney MV, Walugembe DR, Wanduru P, Waiswa P, George A. Maternal and perinatal death surveillance and response in low- and middle-income countries: a scoping review of implementation factors. *Health Policy and Planning*. 2021;36(6):955-973. [doi:10.1093/heapol/czab011](https://doi.org/10.1093/heapol/czab011).
2. World Health Organization. *Maternal and perinatal death surveillance and response: materials to support implementation*. Geneva: WHO; 2021. [ISBN 978-92-4-003666-6](https://www.who.int/publications/i/item/9789240036666).
3. World Health Organization. *Strengthening legal and regulatory frameworks for maternal and perinatal death surveillance and response*. Geneva: WHO; 2024. [ISBN 978-92-4-010226-2](https://www.who.int/publications/i/item/9789240102262).
4. World Health Organization. *Maternal and perinatal death surveillance and response: global report on decade of implementation*. Geneva: WHO; 2024. [ISBN 978-92-4-010031-2](https://iris.who.int/server/api/core/bitstreams/fd5fe3c2-0351-4010-80c0-380cf529eda7/content).
5. World Health Organization. *Maternal death surveillance and response: technical guidance. Information for action to prevent maternal death*. Geneva: WHO; 2013. [ISBN 978-92-4-150608-3](https://cdn.who.int/media/docs/default-source/mca-documents/maternal-nb/maternal-death-surveillance-and-response/mdsr-technical-guidance.pdf?sfvrsn=8f9eb437_2).
6. World Health Organization. *Making every baby count: audit and review of stillbirths and neonatal deaths*. Geneva: WHO; 2016. [ISBN 978-92-4-151122-3](https://www.who.int/publications/i/item/9789241511223).
7. World Health Organization. *The WHO application of ICD-10 to deaths during pregnancy, childbirth and the puerperium: ICD-MM*. Geneva: WHO; 2012. [ISBN 978-92-4-154845-8](https://www.who.int/docs/default-source/mca-documents/maternal-nb/9789241548458_eng.pdf).
8. World Health Organization. *The WHO application of ICD-10 to deaths during the perinatal period: ICD-PM*. Geneva: WHO; 2016. [ISBN 978-92-4-154975-2](https://www.who.int/publications/i/item/9789241549752).
9. World Health Organization. *Maternal mortality ratio (per 100 000 live births)*. [Indicator metadata registry](https://www.who.int/data/gho/indicator-metadata-registry/imr-details/26). Accessed 28 December 2026.
10. World Health Organization. *WHO guideline: recommendations on digital interventions for health system strengthening*. Geneva: WHO; 2019. [ISBN 978-92-4-155050-5](https://www.who.int/publications/i/item/9789241550505).
11. Kinney MV, Day LT, Palestra F, Biswas A, Jackson D, Roos N, et al. Overcoming blame culture: key strategies to catalyse maternal and perinatal death surveillance and response. *BJOG*. 2022;129(6):839-844. [doi:10.1111/1471-0528.16989](https://doi.org/10.1111/1471-0528.16989).
12. UNFPA East and Southern Africa Regional Office. *Maternal and perinatal death surveillance and response: status report 2021. Assessment of countries in East and Southern Africa*. UNFPA; 2022.
13. Russell N, Tappis H, Mwanga JP, Black B, Thapa K, Handzel E, et al. Implementation of maternal and perinatal death surveillance and response (MPDSR) in humanitarian settings: insights and experiences of humanitarian health practitioners and global technical expert meeting attendees. *Conflict and Health*. 2022;16:23. [doi:10.1186/s13031-022-00440-6](https://doi.org/10.1186/s13031-022-00440-6).
