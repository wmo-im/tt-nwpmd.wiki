# Date/Time/Location
Monday 17 April 2023, 1200-1400 UTC, MS Teams

# Agenda

* Welcoming new team member

* Updates on action items [30 min]

* Discussion/consolidation on topic hierarchy structure for NWP data [30 min]

* Description of topic hierarchy items and controlled vocabulary [45 min]

* Next meeting and wrap up [15 min]

see ppt of the meeting : [Agenda](https://wmoomm.sharepoint.com/:p:/s/wmocpdb/EeqiR1yAYTxDq_aA67mZpkcB0tvjpChnqNJ9oFdIu02fYg?e=ScGHFp)

# List of participants

|Name | Agency | Attendance |
|---|---|---|
|Mr Sébastien VILLAUME (Chair)|ECMWF|X
|Mr Sebastian BORCHERT|DWD|X
|Mr Thomas COLEMAN|BoM|X
|Mr Masato FUJIMOTO|JMA|X
|Mr Mark HEDLEY|UKMO|X
|Mr Arun KUMAR|NOAA|
|Mr Alexandre LEROUX|MSC|X
|Ms Yuanyuan LIU|CMA|X
|Mr Vijay TALLAPRAGADA|NOAA|
|Mr Radomir ZARIPOV|ROSHYDROMET|X
|Mr Enrico FUCILE|Secretariat|
|Ms Anna MILAN|Secretariat|
|Mr Hassan HADDOUCH|Secretariat|
|Mr Yuki HONDA|Secretariat|X
|Ms Eunha LIM|Secretariat|X
|Mr Yuheng HE|Secretariat|X
|Ms Sohee PARK|Secretariat|X

# Notes
## 1. Welcoming new team member
* The meeting welcomed Mr Sebastian BORCHERT from Deutscher Wetterdienst (DWD), representing WMC Offenbach, to join the task team.

## 2. Updates on action items

### Actions related to Core data

  - The Secretariat to clarify whether a centre can decide to provide additional data as “core data”.
    - Clarification has been sought within the Secretariat that “core data” are those specified in the Technical Regulations (e.g. in the Manual on the GDPFS).

### Actions related to Topic hierarchy

  - Expert Team on WIS2 Architecture and Transition (ET-W2AT) and TT-WISMD to clarify how the overall topic hierarchy versioning will work; and consider the possibility of allowing sub-domains to have their own versioning in Level 9 or beyond of the topic hierarchy.
    - Ongoing discussion in [GitHub Issue](https://github.com/wmo-im/wis2-topic-hierarchy/issues/25)

  - TT-WISMD to clarify if the last topic hierarchy level(s) can be optional.
    - See [GitHub Issue](https://github.com/wmo-im/wis2-topic-hierarchy/issues/30)
	- Quick summary: Anna had a conversation with Chair/Vice-Chair of SC-IMT. It was decided that for now the topic hierarchy shall NOT be extensible for any extra categories that are not defined in the GitHub, because at this time it will establish a baseline approach and simplifies the complexity. This can be revisited after the pilot project is over.
	- The meeting noted the decision and opined that the topic hierarchy of NWP data should not go too deep in subsequent levels; as some centres might have problems on categorizing data files if the levels become very specific.

  - Assignment of topics for multidisciplinary datasets
    - Following our [discussion in the last meeting](https://github.com/wmo-im/tt-nwpmd/wiki/Meeting-07.03.2023#3-discussionconsolidation-on-topic-hierarchy-structure-for-nwp-data), TT-WISMD discussed how multidisciplinary datasets should be registered in the topic hierarchy.
	- See [GitHub Issue](https://github.com/wmo-im/wis2-topic-hierarchy/issues/36)
	- The meeting suggested that it would be more appropriate to allow the datasets be made available, subscribed and notified under several (multiple) hierarchy topics.
	- The meeting would like to seek further clarification from TT-WISMD how the idea of multidisciplinary token/value will work.

### Other action items from previous meetings

* The meeting noted that there existed other actions also seeking clarification or answers from WIS colleagues. The work of this task team strongly depends on those clarifications/answers from other teams looking after WIS2.

* The Secretariat added that the team may get some answers to the outstanding actions after the Expert Team on WIS2 Architecture and Transition (ET-W2AT) met today.
  - **Action**: The Secretariat will update the TT members on the outcomes of the ET-W2AT meeting asap.

* The meeting opined that, depending on the outcomes of the ET-W2AT meeting, interested colleagues from the relevant teams in WIS might be invited to join the next meeting of TT-NWPMD. 


## 3. Discussion/consolidation on topic hierarchy structure for NWP data

* The Secretariat reported that the draft topic hierarchy has been made available on the github repo, organized as nested directory structure. The directory structure is the name of each level; and the csv file under each directory lists the values (the codelist) that this particular level can take.

* The meeting noted that current nested directory structure could not well handle different sub-trees that are dependent on the value of a particular level, had that been the case.

* Some opined that the nested directory structure with the CSVs is sub-optimal in clearly showing the trees and the different portions of the trees if there exist multiple branches. A proposal will be made if a better solution is available.

* Sébastien reported that the current draft topic hierarchy would be fine for ECMWF. ECMWF would work on the notification messages soon. 

* Alexandre reported that discussions had been made within MSC and the team in MSC considered the draft topic hierarchy in good shape. Clear descriptions on the controlled vocabularies would be much needed.

* The meeting discussed whether "none" should be an allowed value for prediction-system (Level 11).
  - One of the options in Level 10 is "analysis", under this option, no other controlled vocabulary item in Level 11 may fit for some cases (e.g. producing an analysis without a forecast). Thus "none" was originally proposed.
  - One suggestion: repeat "analysis" again in Level 11.
  - The meeting opined that "none" does not has any meaningful information and a better word than "none" should be used instead.
  - See [GitHub Issue](https://github.com/wmo-im/tt-nwpmd/issues/1)

* The meeting noted that climate reanalysis would be put under "climate" in Level 8. It will be discussed by the team in a later stage.


## 4. Description of topic hierarchy items and controlled vocabulary

* The Secretariat made an attempt to draft the descriptions of topic hierarchy items and controlled vocabulary.

* The meeting discussed the difference of various different analyses, reanalysis, as well as the T+0 field. Further discussion needed on the controlled vocabulary items for Level 10 and their descriptions.
  - See [GitHub Issue](https://github.com/wmo-im/tt-nwpmd/issues/8)

* The meeting discussed the descriptions of controlled vocabulary items for Level 11, regarding the forecasting range of the prediction system.
  - It was generally opined that the boundary between the different ranges should not be too strict as the boundary may not be clear cut.
  - Data producers should be able to decide which forecasting range of their system best fits.
  - The meeting suggested that the wording "the order of" may be helpful in the descriptions, being indicative rather than prescriptive on the boundary.
  - The name of the topic hierarchy itself should be reconsidered, to include the information of "range", for example, as "prediction-system-range".
  - See [GitHub Issue](https://github.com/wmo-im/tt-nwpmd/issues/5)
  
* The meeting discussed the Level 12 "prediction-mode" and the associated controlled vocabulary.
  - Some TT members opined that "probabilistic" would be more appropriate than "ensemble", as
    - some centres prefer "probabilistic" rather than "ensemble" in describing the data, as the latter is not widely understood or adopted by data consumers.  
    - some centres might terminate the high-resolution deterministic run soon.
  - Some suggested the descriptions of controlled vocabulary items should refer to the datasets rather than the prediction system; as
    - it would be more useful to refer to the datasets, irrespective from which prediction system the datasets are produced.
    - Data coming from machine learning systems can also be accommodated.
  - The meeting recommended to keep "probabilistic".
  - See [GitHub Issue](https://github.com/wmo-im/tt-nwpmd/issues/2)

# Next meeting
Thursday 11 May 2023, 1200-1400 UTC, MS Teams