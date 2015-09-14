Report | Internal Name | Ticket | Questions
--- | --- | --- | ---
Stats Game by Game for quarter|[LocalScoreboard](#LocalScoreboard)|[#32](https://github.com/pdarg/tmlpstats/issues/32)|no
Application Status - detailed|[LocalTeamExpansion](#LocalTeamExpansion)|[#34](https://github.com/pdarg/tmlpstats/issues/34)|no
GITW list by name|[LocalGITWByName](#LocalGITWByName)|[#35](https://github.com/pdarg/tmlpstats/issues/35)|yes
TDO list by name|[LocalTDOByName](#LocalTDOByName)|[#36](https://github.com/pdarg/tmlpstats/issues/36)|yes
Accountability List with GITW and TDO provided|[LocalAccountability](#LocalAccountability)|[#37](https://github.com/pdarg/tmlpstats/issues/37)|no
Summary % of promise week by week|[RegionScoreboard](#RegionScoreboard)|[#38](https://github.com/pdarg/tmlpstats/issues/38)|yes
Summary Registration Effectiveness - % of closed courses|[RegionRegEffectiveness](#RegionRegEffectiveness)||yes
Summary % of TDO against the number of CAP registrations for the week.|[TBDGlobalCAPReg](#TBDGlobalCAPReg)||yes
Summary of T1/T2 totals|[RegionT1XSummary](#RegionT1XSummary)||yes
Summary of application status|[TBDGlobalApplicationStatus](#TBDGlobalApplicationStatus)||yes
Summary of WDs by Applications/Team/Conversations to WD|[TBDGlobalWithdrawSummary](#TBDGlobalWithdrawSummary)||yes
Summary of Original to repromise at Classroom 2.|[TBDGlobalCR2Repromise](#TBDGlobalCR2Repromise)||yes
TDO|[TBDProgManagerTDO](#TBDProgManagerTDO)||yes
Stat of Applications|[TBDProgManagerAppStats](#TBDProgManagerAppStats)||yes
GITW %|[TBDProgManagerGITW](#TBDProgManagerGITW)||yes
Overall List of WDs by Applications/Team/Conversation to WD|[TBDProgManagerWD](#TBDProgManagerWD)||yes
CAP &amp; CPC Gross/Net numbers|[TBDProgMgrGrossNet](#TBDProgMgrGrossNet)||yes
Registrations Per Participant|[UnknownRegPerParticipant](#UnknownRegPerParticipant)||yes
GITW report with actual names of team|[LocalGitwClassroom](#LocalGitwClassroom)|[#39](https://github.com/pdarg/tmlpstats/issues/39)|yes
Stats Game by Game for current week|[LocalGameByGame](#LocalGameByGame)||yes

<a name="LocalScoreboard" id="LocalScoreboard"></a>
### Stats Game by Game for quarter
```yaml
id: LocalScoreboard
scope: local
access: local, regional, global, global_leader, classroom_leader, program_manager
```
Local scoreboard is the "bread and butter" report that most team members will look at. It contains the status of the six major games, broken down by week for the whole quarter.

Look at any stats sheet to get the games for this.


<a name="LocalTeamExpansion" id="LocalTeamExpansion"></a>
### Application Status - detailed
```yaml
id: LocalTeamExpansion
scope: local
access: local, regional, global, global_leader, classroom_leader, program_manager
```
Application status is the breakdown of every current T1X and T2X applicants and where they are in their application process.


<a name="LocalGITWByName" id="LocalGITWByName"></a>
### GITW list by name
```yaml
id: LocalGITWByName
scope: local
access: local
```
**Questions:**
 * Is there any reason to have this sheet separate from the local list with GITW and TDO provided?



<a name="LocalTDOByName" id="LocalTDOByName"></a>
### TDO list by name
```yaml
id: LocalTDOByName
scope: local
access: local
```
**Questions:**
 * Is there any reason to have this sheet separate from the accountabilities?



<a name="LocalAccountability" id="LocalAccountability"></a>
### Accountability List with GITW and TDO provided
```yaml
id: LocalAccountability
scope: local
access: TBD, global
```


<a name="RegionScoreboard" id="RegionScoreboard"></a>
### Summary % of promise week by week
```yaml
id: RegionScoreboard
scope: regional
access: global, global_leader
```
**Questions:**
 * is this report the north america sheet - scoreboard tab?

This scoreboard shows the current quarter for the region for the six major games; broken up by week and each column pair shows promise/actual for a week within the quarter.

Effectively, it is almost exactly the local scoreboard except the promise/actual is the summation of the totals for the region.


<a name="RegionRegEffectiveness" id="RegionRegEffectiveness"></a>
### Summary Registration Effectiveness - % of closed courses
```yaml
id: RegionRegEffectiveness
scope: regional
access: global, global_leader, program_manager
```
**Questions:**
 * Is this report the same as `North America Sheet -&gt; Registration Fulfillment`?

For courses upcoming and closed courses, for this quarter, each city in its own row, this report shows the registration fulfillment effectiveness of CAP courses and the percentage of courses above and below the 80% reg fulfillment mark.

In addition, the existing report shows outstanding apps and apps that have not moved for T1X and T2x


<a name="TBDGlobalCAPReg" id="TBDGlobalCAPReg"></a>
### Summary % of TDO against the number of CAP registrations for the week.
```yaml
id: TBDGlobalCAPReg
scope: unknown
access: global, global_leader
```
**Questions:**
 * Is this a new report? Peter seems to believe so. What should it look like?

Peter thinks this is a new report. needs clarification.


<a name="RegionT1XSummary" id="RegionT1XSummary"></a>
### Summary of T1/T2 totals
```yaml
id: RegionT1XSummary
scope: regional
access: global, global_leader
```
**Questions:**
 * Is this the same report as `North America Sheet -&gt; Team 1 Summary` ?

This report shows for each city the team 1 expansion progress summarized by the number of applicants at each step in the application process, including withdraws.


<a name="TBDGlobalApplicationStatus" id="TBDGlobalApplicationStatus"></a>
### Summary of application status
```yaml
id: TBDGlobalApplicationStatus
scope: unknown
access: TBD, global
```
**Questions:**
 * is this only at the north america / global level? do you want east/west regional?

North america sheet -> Team1 / Team 2


<a name="TBDGlobalWithdrawSummary" id="TBDGlobalWithdrawSummary"></a>
### Summary of WDs by Applications/Team/Conversations to WD
```yaml
id: TBDGlobalWithdrawSummary
scope: unknown
access: TBD, global
```
**Questions:**
 * Is this a new report? Peter thinks so. What should it look like?

Peter thinks this is a new report. Needs clarification.


<a name="TBDGlobalCR2Repromise" id="TBDGlobalCR2Repromise"></a>
### Summary of Original to repromise at Classroom 2.
```yaml
id: TBDGlobalCR2Repromise
scope: unknown
access: TBD, global
```
**Questions:**
 * Is this a new report? Peter thinks so. What should it look like?

Peter thinks this is a new report


<a name="TBDProgManagerTDO" id="TBDProgManagerTDO"></a>
### TDO
```yaml
id: TBDProgManagerTDO
scope: unknown
access: program_manager
```
**Questions:**
 * Is this a similar view to the local statisticians TDO stats?



<a name="TBDProgManagerAppStats" id="TBDProgManagerAppStats"></a>
### Stat of Applications
```yaml
id: TBDProgManagerAppStats
scope: local
access: program_manager
```
**Questions:**
 * Is this report the same as the local TeamExpansion stats? If not, how does it differ?

I suspect this is actually the same as the local TeamExpansion stats.
Get more information on what this is actually about.


<a name="TBDProgManagerGITW" id="TBDProgManagerGITW"></a>
### GITW %
```yaml
id: TBDProgManagerGITW
scope: unknown
access: program_manager, TBD, global
```
**Questions:**
 * What should this chart be?



<a name="TBDProgManagerWD" id="TBDProgManagerWD"></a>
### Overall List of WDs by Applications/Team/Conversation to WD
```yaml
id: TBDProgManagerWD
scope: unknown
access: program_manager, TBD, global
```
**Questions:**
 * What should this chart be? Is there an existing equivalent?



<a name="TBDProgMgrGrossNet" id="TBDProgMgrGrossNet"></a>
### CAP &amp; CPC Gross/Net numbers
```yaml
id: TBDProgMgrGrossNet
scope: unknown
access: program_manager, TBD, global
```
**Questions:**
 * What should this chart be? Is there an existing equivalent?



<a name="UnknownRegPerParticipant" id="UnknownRegPerParticipant"></a>
### Registrations Per Participant
```yaml
id: UnknownRegPerParticipant
scope: unknown
access: program_manager, TBD, global
```
**Questions:**
 * Unknown whether this is reg per participant global by center or local.

**NOTE** Unknown whether this is reg per participant global by center or local.


<a name="LocalGitwClassroom" id="LocalGitwClassroom"></a>
### GITW report with actual names of team
```yaml
id: LocalGitwClassroom
scope: local
access: classroom_leader
```
**Questions:**
 * Is this the same as the local statisticians GITW report?

Unsure what this report is exactly. Is it the same as the other local GITW report?


<a name="LocalGameByGame" id="LocalGameByGame"></a>
### Stats Game by Game for current week
```yaml
id: LocalGameByGame
scope: local
access: classroom_leader
```
**Questions:**
 * Is this the same as the local statisticians GITW report?

(James) I'm not sure what this is exactly. Is it any different from the local version?


