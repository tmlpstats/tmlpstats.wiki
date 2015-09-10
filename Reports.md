Report | Internal Name | Ticket
--- | --- | ---
Stats Game by Game for quarter|[LocalScoreboard](#LocalScoreboard)|[#32](https://github.com/pdarg/tmlpstats/issues/32)
Application Status - detailed|[LocalTeamExpansion](#LocalTeamExpansion)|[#34](https://github.com/pdarg/tmlpstats/issues/34)
GITW list by name|[LocalGITWByName](#LocalGITWByName)|[#35](https://github.com/pdarg/tmlpstats/issues/35)
TDO list by name|[LocalTDOByName](#LocalTDOByName)|[#36](https://github.com/pdarg/tmlpstats/issues/36)
Accountability List with GITW and TDO provided|[LocalAccountability](#LocalAccountability)|[#37](https://github.com/pdarg/tmlpstats/issues/37)
Summary % of promise week by week|[GlobalPromisePercentage](#GlobalPromisePercentage)|[#38](https://github.com/pdarg/tmlpstats/issues/38)
Summary Registration Effectiveness - % of closed courses|[TBD(GlobalRegEffectiveness)](#TBDGlobalRegEffectiveness)|TBD
Summary % of TDO against the number of CAP registrations for the week.|[TBD(GlobalCAPReg)](#TBDGlobalCAPReg)|TBD
Summary of T1/T2 totals|[TBD(GlobalTeamTotals)](#TBDGlobalTeamTotals)|TBD
Summary of application status|[TBD(GlobalApplicationStatus)](#TBDGlobalApplicationStatus)|TBD
Summary of WDs by Applications/Team/Conversations to WD|[TBD(GlobalWithdrawSummary)](#TBDGlobalWithdrawSummary)|TBD
Summary of Original to repromise at Classroom 2.|[TBD(GlobalCR2Repromise)](#TBDGlobalCR2Repromise)|TBD
Registration Effectiveness of closed courses|[TBD(RegEffectiveness)](#TBDRegEffectiveness)|TBD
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

<a name="GlobalPromisePercentage" id="GlobalPromisePercentage"></a>
### GlobalPromisePercentage

```yaml
name: Summary % of promise week by week
scope: global
access: ['global', 'global_leader']
```

<a name="TBDGlobalRegEffectiveness" id="TBDGlobalRegEffectiveness"></a>
### TBDGlobalRegEffectiveness

```yaml
name: Summary Registration Effectiveness - % of closed courses
scope: unknown
access: ['global', 'global_leader']
```

<a name="TBDGlobalCAPReg" id="TBDGlobalCAPReg"></a>
### TBDGlobalCAPReg

```yaml
name: Summary % of TDO against the number of CAP registrations for the week.
scope: unknown
access: ['global', 'global_leader']
```

<a name="TBDGlobalTeamTotals" id="TBDGlobalTeamTotals"></a>
### TBDGlobalTeamTotals

```yaml
name: Summary of T1/T2 totals
scope: global
access: ['global', 'global_leader']
```

<a name="TBDGlobalApplicationStatus" id="TBDGlobalApplicationStatus"></a>
### TBDGlobalApplicationStatus

```yaml
name: Summary of application status
scope: unknown
access: ['TBD']
```

<a name="TBDGlobalWithdrawSummary" id="TBDGlobalWithdrawSummary"></a>
### TBDGlobalWithdrawSummary

```yaml
name: Summary of WDs by Applications/Team/Conversations to WD
scope: unknown
access: ['TBD']
```

<a name="TBDGlobalCR2Repromise" id="TBDGlobalCR2Repromise"></a>
### TBDGlobalCR2Repromise

```yaml
name: Summary of Original to repromise at Classroom 2.
scope: unknown(regional?)
access: ['TBD']
```

<a name="TBDRegEffectiveness" id="TBDRegEffectiveness"></a>
### TBDRegEffectiveness

```yaml
name: Registration Effectiveness of closed courses
scope: unknown
access: ['program_manager']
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

