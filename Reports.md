Report | Internal Name | Ticket
--- | --- | ---
Stats Game by Game for quarter|[LocalScoreboard](#LocalScoreboard)|[#32](https://github.com/pdarg/tmlpstats/issues/32)
Application Status - detailed|[LocalTeamExpansion](#LocalTeamExpansion)|[#34](https://github.com/pdarg/tmlpstats/issues/34)
GITW list by name|[LocalGITWByName](#LocalGITWByName)|[#35](https://github.com/pdarg/tmlpstats/issues/35)
TDO list by name|[LocalTDOByName](#LocalTDOByName)|[#36](https://github.com/pdarg/tmlpstats/issues/36)
Accountability List with GITW and TDO provided|[LocalAccountability](#LocalAccountability)|[#37](https://github.com/pdarg/tmlpstats/issues/37)
Summary % of promise week by week|[RegionPromisePercentage](#RegionPromisePercentage)|[#38](https://github.com/pdarg/tmlpstats/issues/38)
Summary Registration Effectiveness - % of closed courses|[RegionRegEffectiveness](#RegionRegEffectiveness)|TBD
Summary % of TDO against the number of CAP registrations for the week.|[TBD(GlobalCAPReg)](#TBDGlobalCAPReg)|TBD
Summary of T1/T2 totals|[RegionT1XSummary](#RegionT1XSummary)|TBD
Summary of application status|[TBD(GlobalApplicationStatus)](#TBDGlobalApplicationStatus)|TBD
Summary of WDs by Applications/Team/Conversations to WD|[TBD(GlobalWithdrawSummary)](#TBDGlobalWithdrawSummary)|TBD
Summary of Original to repromise at Classroom 2.|[TBD(GlobalCR2Repromise)](#TBDGlobalCR2Repromise)|TBD
TDO|[TBD(ProgManagerTDO)](#TBDProgManagerTDO)|TBD
Stat of Applications|[TBD(ProgManagerAppStats)](#TBDProgManagerAppStats)|TBD
GITW %|[TBD(ProgramManagerGITW)](#TBDProgramManagerGITW)|TBD
Overall List of WDs by Applications/Team/Conversation to WD|[TBD(ProgramManagerWD)](#TBDProgramManagerWD)|TBD
CAP & CPC Gross/Net numbers|[TBD(ProgramManagerCAPCPCGROSS)](#TBDProgramManagerCAPCPCGROSS)|TBD
Registrations Per Participant|[UnknownRegPerParticipant](#UnknownRegPerParticipant)|TBD
GITW report with actual names of team|[LocalGitwClassroom](#LocalGitwClassroom)|[#39](https://github.com/pdarg/tmlpstats/issues/39)
Stats Game by Game for current week|[TBD(15)](#TBD15)|TBD

<a name="LocalScoreboard" id="LocalScoreboard"></a>
### LocalScoreboard
Local scoreboard is the "bread and butter" report that most team members will look at. It contains the status of the six major games, broken down by week for the whole quarter.

Look at any stats sheet to get the games for this.
```yaml
name: Stats Game by Game for quarter
scope: local
access: ['all']
```

<a name="LocalTeamExpansion" id="LocalTeamExpansion"></a>
### LocalTeamExpansion
Application status is the breakdown of every current T1X and T2X applicants and where they are in their application process.
```yaml
name: Application Status - detailed
scope: local
access: ['all']
```

<a name="LocalGITWByName" id="LocalGITWByName"></a>
### LocalGITWByName
I don't know what this is. give me more info?
```yaml
name: GITW list by name
scope: local
access: ['local']
```

<a name="LocalTDOByName" id="LocalTDOByName"></a>
### LocalTDOByName

```yaml
name: TDO list by name
scope: local
access: ['local']
```

<a name="LocalAccountability" id="LocalAccountability"></a>
### LocalAccountability

```yaml
name: Accountability List with GITW and TDO provided
scope: local
access: ['TBD']
```

<a name="RegionPromisePercentage" id="RegionPromisePercentage"></a>
### RegionPromisePercentage
Find this report: `North America Sheet -> Scoreboard`

This scoreboard shows the current quarter for the region for the six major games; broken up by week and each column pair shows promise/actual for a week within the quarter.

Effectively, it is almost exactly the local scoreboard except the promise/actual is the summation of the totals for the region.
```yaml
name: Summary % of promise week by week
scope: regional
access: ['global', 'global_leader']
```

<a name="RegionRegEffectiveness" id="RegionRegEffectiveness"></a>
### RegionRegEffectiveness
Find this report: `North America Sheet -> Registration Fulfillment`

For courses upcoming and closed courses, for this quarter, each city in its own row, this report shows the registration fulfillment effectiveness of CAP courses and the percentage of courses above and below the 80% reg fulfillment mark.

In addition, the existing report shows outstanding apps and apps that have not moved for T1X and T2x
```yaml
name: Summary Registration Effectiveness - % of closed courses
scope: regional
access: ['global', 'global_leader', 'program_manager']
```

<a name="TBDGlobalCAPReg" id="TBDGlobalCAPReg"></a>
### TBDGlobalCAPReg
Peter thinks this is a new report. needs clarification.
```yaml
name: Summary % of TDO against the number of CAP registrations for the week.
scope: unknown
access: ['global', 'global_leader']
```

<a name="RegionT1XSummary" id="RegionT1XSummary"></a>
### RegionT1XSummary
Find this report: `North America Sheet -> Team 1 Summary`

This report shows for each city the team 1 expansion progress summarized by the number of applicants at each step in the application process, including withdraws.
```yaml
name: Summary of T1/T2 totals
scope: region
access: ['global', 'global_leader']
```

<a name="TBDGlobalApplicationStatus" id="TBDGlobalApplicationStatus"></a>
### TBDGlobalApplicationStatus
North america sheet -> Team1 / Team 2
```yaml
name: Summary of application status
scope: unknown
access: ['TBD']
```

<a name="TBDGlobalWithdrawSummary" id="TBDGlobalWithdrawSummary"></a>
### TBDGlobalWithdrawSummary
Peter thinks this is a new report. Needs clarification.
```yaml
name: Summary of WDs by Applications/Team/Conversations to WD
scope: unknown
access: ['TBD']
```

<a name="TBDGlobalCR2Repromise" id="TBDGlobalCR2Repromise"></a>
### TBDGlobalCR2Repromise
Peter thinks this is a new report
```yaml
name: Summary of Original to repromise at Classroom 2.
scope: unknown(regional?)
access: ['TBD']
```

<a name="TBDProgManagerTDO" id="TBDProgManagerTDO"></a>
### TBDProgManagerTDO

```yaml
name: TDO
scope: unknown
access: ['program_manager']
```

<a name="TBDProgManagerAppStats" id="TBDProgManagerAppStats"></a>
### TBDProgManagerAppStats
I suspect this is actually the same as the local TeamExpansion stats.

Get more information on what this is actually about.
```yaml
name: Stat of Applications
scope: local
access: ['program_manager']
```

<a name="TBDProgramManagerGITW" id="TBDProgramManagerGITW"></a>
### TBDProgramManagerGITW

```yaml
name: GITW %
scope: unknown
access: ['program_manager', 'TBD']
```

<a name="TBDProgramManagerWD" id="TBDProgramManagerWD"></a>
### TBDProgramManagerWD

```yaml
name: Overall List of WDs by Applications/Team/Conversation to WD
scope: unknown
access: ['program_manager', 'TBD']
```

<a name="TBDProgramManagerCAPCPCGROSS" id="TBDProgramManagerCAPCPCGROSS"></a>
### TBDProgramManagerCAPCPCGROSS

```yaml
name: CAP & CPC Gross/Net numbers
scope: unknown
access: ['program_manager', 'TBD']
```

<a name="UnknownRegPerParticipant" id="UnknownRegPerParticipant"></a>
### UnknownRegPerParticipant
**NOTE** Unknown whether this is reg per participant global by center or local.
```yaml
name: Registrations Per Participant
scope: unknown
access: ['program_manager', 'TBD']
```

<a name="LocalGitwClassroom" id="LocalGitwClassroom"></a>
### LocalGitwClassroom
Unsure what this report is exactly. Is it the same as the other local GITW report?
```yaml
name: GITW report with actual names of team
scope: local
access: ['classroom_leader', 'regional', 'global']
```

<a name="TBD15" id="TBD15"></a>
### TBD15
(James) I'm not sure what this is exactly. Is it any different from the local version?
```yaml
name: Stats Game by Game for current week
scope: local
access: ['classroom_leader']
```
