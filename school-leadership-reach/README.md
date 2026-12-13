# School Leadership Reach - Power BI practice case

Training data only. The School Leadership Capacity Building (SLCB) Programme, its participants, activities and results are fictional. NECTA and TIE (Tanzania Institute of Education) are real Tanzanian institutions named only to make the case feel familiar; they are not involved in this programme and nothing here describes their work. "West African School Leadership", "Elimu Policy Research", "Women in Education Mtandao" and "Education Fund" are invented names. Names, phone numbers, email addresses and bank details in the files are made up.

Live dashboard: [open the SLCB Reach Dashboard in Power BI](https://app.powerbi.com/view?r=eyJrIjoiMzMzMzkyOTMtYjY3OS00ZmI1LWI0NzQtOGI2ZDk1NmQyN2YzIiwidCI6ImQyMWUwOGFhLWQ5MTItNDljZi1iZGI4LTMyNmEwYWQzNjFmMSJ9). It opens in your browser; no sign-in is needed.

This case follows the Intro to Power BI workshop. In the workshop you built a one-page report from the Weledi data. Here you practise the same skills on a larger, messier problem: reporting the reach of a national programme.

## 1. The business problem

The SLCB Programme trains and supports secondary school leaders (heads and deputy heads of school) and the education officers who work with them, in Tanzania Mainland and Zanzibar. It started on 28 July 2025 and runs to 2030. Participants join in cohorts (C1 to C5 so far), and some activities, such as facilitator training and policy meetings, sit outside the cohorts.

Four implementers deliver the work, each through a focus area (FA):

| Focus area | Implementer | What they deliver |
|---|---|---|
| FA1 | NECTA | Policy dialogue: national, regional and council policy forums |
| FA2 | West African School Leadership | Professional development: face-to-face training, coaching calls, communities of learning, monitoring visits |
| FA2 | Women in Education Mtandao | Gender work inside FA2: women in school leadership workshops and mentoring |
| FA3 | Elimu Policy Research | Research: grant orientation, fieldwork, data validation and dissemination events |
| FA4 | NECTA | Advocacy: school leadership advocacy meetings and webinars |

Every activity records who attended. Until now, each implementer has sent its own spreadsheet and the programme team has counted people by hand. The counts did not agree, because the same school leader often attends five or more activities, sometimes with different implementers.

The programme team wants one Power BI report that answers a simple question reliably:

How many different people has the programme reached, who are they, and where do they work?

## 2. Who will use the report and what they asked for

| User | Their question | How they want to see it |
|---|---|---|
| Programme manager and M&E officer | How many unique people have we reached, through which implementers and activities, and how has reach grown over time? | Headline cards; a bar chart by implementer; a line showing cumulative reach by month |
| Gender and inclusion lead | Who did we reach? Are women reached as heads of school, or mainly as deputies? Are people with a disability included? | A doughnut for sex that filters the whole page when clicked; position by sex as a stacked bar; age group and disability |
| Regional and council education officers | How many people from my region, council, ward or school took part? | A map of Tanzania with Zanzibar visible; drill down Region > Council > Ward > School; a Mainland or Zanzibar split |
| Programme team | What happened, when and where? How far has each cohort gone? | Activity list or ranked bar, activity type, modality, cohort timeline, attendance |

They also asked for:

- A filter panel (period, implementer, focus area, cohort, sex) with a Reset button.
- Hover tooltips that explain a number, not just repeat it.
- Few colours: one main colour, one accent, and greys.
- Activity names shown as they are, without grouping them into new categories.

## 3. The data

Two tables. Download them from this folder or load them straight from GitHub (see section 6).

### Participation.csv (also Sheet1 of Database.xlsx)

One row = one person in one activity. 19,056 rows, 45 columns.

| Column group | Columns |
|---|---|
| Activity | Focus area, Implementing partner, Activity name, ActivityID, Activity type, Modality, Activity level, Start date, End date, Year, Half, Cohort |
| Attendance | Total activity days, Days attended, Full attendance, Incomplete attendance reason |
| Person | ParticipantID, First name, Middle name, Last name, Sex, Age group, Disability status, Disability type, Education level |
| Work | Organization/Institution, Sector, Position/Title |
| Place where the person works | Region code, Region, Council code, Council, Ward code, Ward, School code, School, School type, School reg.no, Settlement type |
| Personal and consent data | Phone number, Email address, Bank account number, Bank name, Personal data collection & processing consent, Photography & photo use consent |

ParticipantID (for example SLCB-03311) is the same for a person every time they attend. School columns are blank for people who do not work in a school (for example education officers and researchers).

### Activities.csv (also Sheet2 of Database.xlsx)

One row = one activity. 58 rows. Columns: ActivityID, Year, Half, Cohort, Activity level, Modality, Implementing partner, Focus area, Activity type, Start date, End date, Activity name, Link to report, % of participant attending all activity days, Activity manager.

ActivityID joins the two tables. Its format is focus area, year, half and number, for example FA2-2026H2-01.

### Map files

The two .topojson files in this folder hold region boundaries for Mainland and Zanzibar (TopoJSON, from the 2022 census geography) for use with the Shape map visual. A bubble map using Region or Council names also works.

## 4. Rules that make the numbers right

These are the points that make reach reporting hard. Read them before you build.

1. Reach means distinct people, not rows. Use DISTINCTCOUNT on ParticipantID. Counting rows gives attendances, which is a different measure.
2. Do not add up distinct counts. If you count unique people for each implementer and add the four numbers, you get 6,410. The real total is 3,646, because many people attended activities from more than one implementer. Let Power BI calculate the total from the data.
3. Count a person's profile once. Sex, age group, position and place should come from one record per person (their first activity), so that a person is not counted twice in a chart.
4. New participants in a period are people whose first activity falls in that period. Unique participants in a period are everyone who attended in that period. Both are useful; label them clearly.
5. Attendance is not learning. The data shows who took part and for how many days. It does not show what changed in schools.
6. A rate needs a denominator. "Full attendance" is a share of expected attendances, not of all people.
7. Remove personal columns in Power Query (names, phone, email, bank details). The report does not need them, and a published report must never show them.

## 5. Your tasks

### Level 1 - one page (about 1 hour)

1. Load Participation and Activities. Set dates to Date, codes and IDs to Text, and day counts to Whole number.
2. Remove the personal and bank columns.
3. Create the relationship Activities[ActivityID] (one) to Participation[ActivityID] (many).
4. Write the measures:

```dax
Unique participants = DISTINCTCOUNT ( Participation[ParticipantID] )
Participation records = COUNTROWS ( Participation )
Activities delivered = DISTINCTCOUNT ( Participation[ActivityID] )
Female share =
DIVIDE (
    CALCULATE ( [Unique participants], Participation[Sex] = "Female" ),
    [Unique participants]
)
```

5. Build one page: three cards, a bar chart of Unique participants by Implementing partner, a doughnut by Sex, and slicers for Year and Cohort.
6. Check your numbers against section 7.

### Level 2 - reach by place and over time

1. Add a map of Unique participants by Region, and a Mainland or Zanzibar split (the five Zanzibar regions are Kaskazini Unguja, Kusini Unguja, Mjini Magharibi, Kaskazini Pemba and Kusini Pemba).
2. Add a matrix with Region > Council > Ward > School and drill down.
3. Add a date table and a line of cumulative unique participants by month.
4. Add Position/Title by Sex as a stacked bar. Which positions have the lowest female share?

### Level 3 - stretch

1. Build a Participant table with one row per person and their first activity, then a New participants measure.
2. Add a filter panel with a bookmark to show and hide it, and a Reset button.
3. Add an Activities page: activity timeline by cohort, modality, and the share of participants attending all days.
4. Write three sentences for the programme manager: what the report shows, one thing to look into, and one thing the data cannot tell them.

## 6. How to load the data

Option A, from your computer: download the files from this folder, then use Home > Get data > Text/CSV, and choose Participation.csv, then repeat for Activities.csv. Or use Get data > Excel workbook with Database.xlsx and tick Sheet1 and Sheet2 (rename them Participation and Activities).

Option B, straight from GitHub: Home > Get data > Web, paste the Raw link, and choose Anonymous if Power BI asks how to sign in.

- Participation: https://raw.githubusercontent.com/zagaroemanuel/intro-to-power-bi/refs/heads/main/school-leadership-reach/Participation.csv
- Activities: https://raw.githubusercontent.com/zagaroemanuel/intro-to-power-bi/refs/heads/main/school-leadership-reach/Activities.csv

## 7. Check your numbers

With no filters:

| Measure | Expected value |
|---|---:|
| Participation records | 19,056 |
| Unique participants | 3,646 |
| Activities delivered | 58 |
| Schools reached (distinct School code) | 1,500 |
| Female share of unique participants | 41.0% |
| Unique participants working in Zanzibar | 148 |
| Date range of activities | 28 July 2025 to 14 November 2026 |

Unique participants by implementer: West African School Leadership 3,471; NECTA 1,325; Elimu Policy Research 978; Women in Education Mtandao 636. These add up to 6,410, which is more than 3,646. If your total card shows 6,410, you are adding distinct counts (rule 2).

## 8. Reference dashboard

You can explore the finished example online: [SLCB Reach Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMzMzMzkyOTMtYjY3OS00ZmI1LWI0NzQtOGI2ZDk1NmQyN2YzIiwidCI6ImQyMWUwOGFhLWQ5MTItNDljZi1iZGI4LTMyNmEwYWQzNjFmMSJ9). Try the tasks yourself first, then open it to compare your choices. The .pbix file, SLCB Reach Dashboard.pbix, will be added to this folder. To refresh it on your computer, open Transform data > Data source settings, choose Change Source, and point it to Database.xlsx after you download it.
