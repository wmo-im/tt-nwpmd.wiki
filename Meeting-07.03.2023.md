# Date/Time/Location
Tuesday 7 March 2023, 1200-1400 UTC, MS Teams

# Agenda

* Review of action items [30 min]​

* Discussion on the workflow and the use of GitHub repo [15 min]​

* Discussion/consolidation on topic hierarchy structure for NWP data [1hr]​

* Next meeting and wrap up [15 min]

see ppt of the meeting : [Agenda](https://wmoomm.sharepoint.com/:p:/s/wmocpdb/EeWjymeeZSRBgUAXurdv5yQBMP7q0vgMrjVIcBYDkRA8Xw?e=lHDvYP)

# List of participants

|Name | Agency | Attendance |
|---|---|---|
|Mr Sébastien VILLAUME (Chair)|ECMWF|X
|Mr Thomas COLEMAN|BoM|X
|Mr Masato FUJIMOTO|JMA|X
|Mr Arun KUMAR|NOAA|
|Mr Alexandre LEROUX|MSC|X
|Ms Yuanyuan LIU|CMA|X
|Mr Vijay TALLAPRAGADA|NOAA|
|Mr Radomir ZARIPOV|ROSHYDROMET|X
|Mr Enrico FUCILE|Secretariat|
|Ms Anna MILAN|Secretariat|X
|Mr Hassan HADDOUCH|Secretariat|X
|Mr Yuki HONDA|Secretariat|
|Ms Eunha LIM|Secretariat|X
|Mr Yuheng HE|Secretariat|X
|Ms Sohee PARK|Secretariat|X

# Notes
## 1. Updates to the action items from previous meeting

### Actions related to Core data
  - ET-DATA to clarify how to encode certain data (e.g. probability of temperature anomalies ±1, ±1.5, ±2 standard deviations with respect to a reanalysis climatology) into GRIB2.
    - [Current implementation at ECMWF](https://codes.ecmwf.int/grib/param-db/?id=133095). Sébastien will bring the issue to ET-DATA at its April meeting.
  - ET-OWFS to clarify compliance where a centre does not produce a specified product (e.g. temperature at the height of 1.5 m instead of 2 m).
    - Initial discussion by ET-OWFS will be recommended to SC-ESMP. Sébastien added that ECMWF has archived the 1.5-m temperature produced by the Met Office and advertise it as "2-m temperature".
    - **Action**: TT-NWPMD will need to discuss and decide how those variables are to be advertised in the metadata.
  - WIS to clarify whether data other than “core data” can be cached by Global Cache (e.g. mandatory GDPFS products not yet classified as “core data”) and whether NWP centres can bundle core data and other open data together.
    - To be discussed by ET-W2AT and/or the WIS2 Pilot Phase group.
  - The Secretariat to clarify whether a centre can decide to provide additional data as “core data”.

### Actions related to WIS2 notification messages
  - WIS to clarify the mechanism of notification for a new version of data file (e.g. in case published data files need to be replaced).
    - To be discussed by ET-W2AT
  - TT-WISMD to clarify if one notification message can advertise the availability of multiple files (i.e. the possibility to include multiple links pointing to different files in a single notification message).
    - [GitHub Issue](https://github.com/wmo-im/wis2-notification-message/issues/35), confirmed that it is possible.
  - WIS to clarify if indexing information of each variable (i.e. offset and length in a GRIB2 file) within a big GRIB2 file can be included in the same notification message.
    - It is possible to provide additional properties according to the [WIS2 notification message standard](https://wmo-im.github.io/wis2-notification-message/standard/wis2-notification-message-DRAFT.html#_additional_properties).
    - Anna recommended to consider the use case and create some test files to check.
    - the meeting noted that using 'additional properties' should be 'normalized' in some way to ensure consistency among centres.
    - **Action**: TT-NWPMD to further discuss how to provide index files (e.g. the key value of the notification message, the format of the index files, and mandatory/optional requirement)
  - WIS to clarify if a part of a big file (of specific variable(s) or of some sub-domain(s)) can be extracted using API prepared by Global Service.
    - To be discussed by ET-W2AT and/or the WIS2 Pilot Phase group.

### Actions related to Topic hierarchy
  - Expert Team on WIS2 Architecture and Transition (ET-W2AT) and TT-WISMD to clarify how the overall topic hierarchy versioning will work; and consider the possibility of allowing sub-domains to have their own versioning in Level 9 or beyond of the topic hierarchy.
    - [GitHub Issue](https://github.com/wmo-im/wis2-topic-hierarchy/issues/25)
  - TT-WISMD to clarify if the last topic hierarchy level(s) can be optional.
    - [GitHub Issue](https://github.com/wmo-im/wis2-topic-hierarchy/issues/30)
  - WIS to clarify how subscription to the broker will work; particularly, the possibility on filtering certain kinds of products under a particular topic (e.g. the possibility of only getting notifications on tropical cyclone tracks).
    - To be discussed by ET-W2AT and/or the WIS2 Pilot Phase group.
  - The Secretariat (Anna Milan) to fork the wis2-topic-hierarchy for this team.
    - Suggested developing Level 9+ hierarchy independently (this can be a fork or in the TT-NWPMD repo). When weather sub-categories are ready, submit an issue to the TT-WISMD repo and TT-WISMD will create a branch.
  - WIS and/or WIGOS to consider grouping all items in Level 9 which are related to observations into one single subcategory.
    - To be discussed by the WIS2 Pilot Phase group.
  - Members of TT-NWPMD to test the first draft of topic hierarchy, in consideration of different use cases and typical subscription patterns (e.g. representation of tropical cyclone tracks in the topic hierarchy). TT members to collect feedback from their centres, and report to the TT by the next meeting.
  - TT-NWPMD to further develop and refine the draft topic hierarchy, including (a) the topic hierarchy, (b) description of topic hierarchy items, (c) controlled vocabulary, (d) description of controlled vocabulary items, and (e) references (if any).
  - TT-NWPMD to provide and document the justifications on the decision during the development of the topic hierarchy and controlled vocabulary.
  - TT-NWPMD to develop topic hierarchy for climate.

### Actions related to WCMP2
  - TT-NWPMD to clarify the need on a NWP metadata model or profile, on top of WCMP2.
  - TT-WISMD to consider life cycle management of the metadata records (e.g. consider the scenario when recommended data become core data).
  - TT-WISMD and TT-NWPMD to explore the linkage between metadata codelists and the associated topic hierarchy.
  - TT-NWPMD to further discuss what information is relevant and necessary for discovery and how to group such information in the discovery metadata record(s).
    - If needed, TT-NWPMD to decide how to represent vertical levels in the metadata.
    - If needed, TT-NWPMD to decide how to represent/normalize recurring time (e.g. “interval” and “resolution”) in the metadata.
    - If appropriate, TT-NWPMD to consider the metadata model/profile for NWP data.
    - TT-NWPMD to identify or develop codelists and controlled vocabularies for discovery metadata.
    - TT-NWPMD to discuss and consider forced granularity and how to handle variable granularity for a single dataset.

### Actions related to codelist maintenance
  - TT-WISMD to clarify how to publish codelists on the Codes Registry.
  - TT-WISMD to review the structure of the wis2-topic-hierarchy GitHub page.
    - [GitHub Pull Request](https://github.com/wmo-im/wis2-topic-hierarchy/pull/29)
    - [WIS2 Topic Hierarchy change management](https://github.com/wmo-im/wis2-topic-hierarchy/wiki/Change-Management)

## 2. Discussion on the workflow and the use of GitHub repo

* The Secretariat invited all TT members to register issues on the repositories. TT members are welcome to raise issues and comment on issues on the various WIS2 repositories as well.

* TT members generally opined that the draft topic hierarchy will be organized as nested directory structure in the repo. The directory structure is the name of each level; and the csv file under each directory lists the values (the codelist) that this particular level can take.

* The WIS2 Topics bundle, which lists all possible topics, are available at https://wmo-im.github.io/wis2-topic-hierarchy/

* The Secretariat suggested that centres can test the draft topic hierarchy through the WIS2 pilot phase or even the pre-operational phase, and change the topic hierarchy if needed, then WIS will develop and decide the process on changing/versioning the topic hierarchy.

## 3. Discussion/consolidation on topic hierarchy structure for NWP data

* The meeting noted that Level 8 of the topic hierarchy lists out the 7 earth system disciplines as per Annex 1 of Resolution 1 (Cg-Ext(2021)). NWP/GDPFS outputs, especially outputs from Earth system modelling, could be organized under other domains (e.g. under ocean/analysis-prediction/). 
  - Hassan clarified that the partitioning is to help users discover and subscribe data, and thus the classification is driven by end users but not by the data producers.
  - The meeting recommended WIS to document this principle of partitioning data, and provide proper guidance.

* Sébastien reported that the draft topic hierarchy from the first meeting would be good for ECMWF. Yet it would be nice to add an additional level on the "vertical level type". ECMWF will try an implementation and prepare some example user cases to next meeting, if needed.

* The meeting noted that it is difficult to decide certain technical details with some unknows on the WIS2 specifications (i.e. what will be possible/allowed on WIS2 architecture).

* The meeting opined that the top priority as the next step was to ensure the draft topic hierarchy works for all centres.
  - **Action**: every center to validate the current draft topic hierarchy, including potential additional levels needed.
  - **Action**: register issues on the repository if further discussion/clarification on the draft topic hierarchy are needed.

* **Action**: register issues on the repo for 'descriptions' of (a) levels and (b) controlled vocabularies.

## 4. AOB
* It was mentioned that WIS2box could not handle grib files for the time being. The support for grib files will be added to WIS2box later.

# Next meeting
Monday 17 April 2023, 1200-1400 UTC, MS Teams