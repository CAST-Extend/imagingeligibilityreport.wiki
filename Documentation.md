Welcome to the Imaging Eligibility Report wiki!
Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to use Bat File](#Bat)  
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)


## **Introduction**

This report aims to provide insight on the results of the scan and based on them decide whether it is eligible for imaging or no.

<a name="AIPcompatibility"></a>
## CAST AIP compatibility

This extension is tested on 8.3.x

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here :
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP


<a name="Analysis"></a>
### Analysis processing
The extension will work after snapshot level (after all analyzers)


<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in "Execute" tab of CMS in "Reports and Logs" section with  a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?
This extension contains a set of queries which will be run against the Schema of an application and the output will be delivered in the form of Excel Workbook. Result of each schema will be delegated to each sheet.

We are deciding the eligibility on the below 3 checks:

1. Artifact Coverage
2. Empty Transaction Ratio
3. DLMs not reviewed
4. LargeSCC

**Artifact Coverage**
The below actions are covered in the coverage (The query is completely re-written in OST 3.3) 

objects participating in a transaction
parents of objects participating in a transaction
callees of objects participating in a transaction--level1
callees of objects participating in a transaction--level2
parents of callees of objects participating in a transaction--level1
parents of callees of objects participating in a transaction--level2
remaining child objects of the parent of the paticipating object of a transaction
remaining child objects of the parents of callees of objects participating in a transaction--level1
remaining child objects of the parents of callees of objects participating in a transaction--level2
 

This check identifies the total count of artifacts per type for the application and the count of those artifact types associated to transactions. An aggregate percentage of transactions artifacts against total artifacts gives the percentage coverage. 

The technology artifacts taken into consideration and the RAG status parameters are shown below:
RAG Status

RED (0 - 30% coverage)
AMBER (30 to 50% coverage)
GREEN for more than 50% coverage of classes
Compute Value 1: Artifacts Count in Transactions
Compute Value 2: Artifact Count
Technology Artifacts

Progress Program
Cobol Program
C++ Class
VB.NET Class
ColdFusion Fuse Action
VB MDI Form
SHELL Program,
ColdFusion Template
C/C++ File
C# Class
Java Class
VB Module
Power Center Session


Exclusions and Considerations

All external artifacts are excluded from the calculations. (Artifacts with property value set to 1 in CTT_OBJECT_PROPERTY table)
Certain object types which are never expected to be part of transactions and on the reverse there are certain object types which are the key artifact types which can be considered for evaluation of the artifact coverage. This approach gives objective answer for observation and measurement.
 

These limits are maintained in table core_smelltest_threshholds. This table contains the different object types per technology which will be considered for coverage evaluation and range also is maintained which determines the RED,AMBER or GREEN range.
 

For object type "Methods" the calculation is considering the coverage of its parent classes instead, hence if any 1 method of a class is found associated to a transaction, the class is taken as consideration as part of the transaction. That way the granularity is reduced but a more definitive result is obtained.
 

Different object types can have different thresholds to remain in GREEN, reason being one would expect such artifacts to always remain in transaction. Any new object type added to the table or updates in the thresholds is immediately reflected in the results of the views.


**Empty Transaction Ratio**
This ratio is calculated by comparing non-empty transactions with total transaction. The ratio should be as high as possible, however not all entry points contribute to beginning of transaction hence having some empty transactions is normal. Classic example includes some VB 6 (or vb.net) controls created for the purpose of templates and controls inheriting them contribute to transaction entry points. Considering such scenario, it may be fair to say the expected ratio % to be more than 90% however the possibility of 20% empty transactions would not be uncommon. 
Concerned should be raised if the ratio falls below 70% and investigated to validate the cause. The ratio is calculated directly from TCC tables.
RAG Status

RED >=30%
AMBER >=10% and <30% of Empty Transactions
GREEN >0% and <10% of Empty Transactions
Compute Value 1: Count of Empty Transactions
Compute Value 2: Count of All Transactions
Exclusions and Considerations
None

**DLM Reviewed**
This check executes a Postgres query on the local schema that returns the Total DLM's as compute_value2, New DLM's as compute_value1, the Percentage difference between them and its corresponding RAG colour code based on the below thresholds:
GREEN: No Additional DLM's
RED: New DLM's present
Compute Value 1: New DLM's
Compute Value 2: Total DLM's
Exclusions and Considerations
None

Empty Transaction Ratio(local):
set search_path = test_local;

select ''EmptyTxnRatio'' as check_description, cast(tb_all_tr.tr_count as text) as compute_value2, cast(tb_empty_tr.tr_count as text) as compute_value1 , 
cast( ((tb_empty_tr.tr_count * 100)/ nullif(tb_all_tr.tr_count,0)) as text) as percentage_ratio,
case when (((tb_empty_tr.tr_count * 100)/ nullif(tb_all_tr.tr_count,0)) >= 0 and ((tb_empty_tr.tr_count * 100)/ nullif(tb_all_tr.tr_count,0)) < 10) then ''GREEN''
when (((tb_empty_tr.tr_count * 100)/ nullif(tb_all_tr.tr_count,0)) >=10 and ((tb_empty_tr.tr_count * 100)/ nullif(tb_all_tr.tr_count,0)) < 30) then ''AMBER''
else ''RED''
end as rag
from
(select count(cob.object_name) as tr_count
from dss_transaction dtr, cdt_objects cob
where dtr.form_id = cob.object_id
and dtr.cal_mergeroot_id = 0 
and dtr.cal_flags not in ( 8, 10, 126, 128,136, 138, 256, 258 ) 
) tb_all_tr,
(select count(cob.object_name) as tr_count from dss_transaction dtr, cdt_objects cob 
where dtr.form_id = cob.object_id
and dtr.cal_mergeroot_id = 0 
and dtr.cal_flags not in ( 8, 10, 126, 128,136, 138, 256, 258 ) 
and DTR.tf_ex=0 ) tb_empty_tr;



Artifact Coverage(local):
set search_path = test_local;

--percentage Artifact coverage--

select 'Artifact Coverage' as check_description, 
cast(total_count as text) as compute_value2
, cast(covered_count as text) as compute_value1
, cast((covered_count * 100/ case when total_count = 0 then 1 else total_count
end)as text)
||'%' as percentage_ratio
, CASE
when cast((covered_count * 100/
case
when total_count = 0
then 1
else total_count
end)as integer) <= 30
THEN 'RED'
when (
cast((covered_count * 100/
case
when total_count = 0
then 1
else total_count
end)as integer) <= 50
and cast((covered_count * 100/
case
when total_count = 0
then 1
else total_count
end)as integer) > 30
)
THEN 'AMBER'
when cast((covered_count * 100/
case
when total_count = 0
then 1
else total_count
end)as integer) > 50
THEN 'GREEN'
end as rag


from
(
select
count(distinct cdt.object_id) as total_count
from
cdt_objects cdt
, ctt_object_applications ctt
where
cdt.object_id = ctt.object_id
and ctt.properties <> 1
and cdt.object_type_str in ('Progress Program'
, 'Cobol Program'
, 'C++ Class'
, 'VB.NET Class'
, 'ColdFusion Fuse Action'
, 'VB MDI Form'
, 'SHELL Program'
, 'ColdFusion Template'
, 'C/C++ File'
, 'C# Class'
, 'Java Class'
, 'VB Module'
, 'Session')
)
total
, (
select
count(distinct cdt.object_id) as covered_count
from
cdt_objects cdt
, ctt_object_applications ctt
where
cdt.object_id = ctt.object_id
and ctt.properties <> 1
and ctt.object_id in
(
select
object_id
from
cdt_objects
where
object_id in
(
select distinct
child_id
from
dss_transactiondetails
)
union
select
parent_id
from
ctt_object_parents
where
object_id in
(
select distinct
child_id
from
dss_transactiondetails
)
union
select
called_id
from
ctv_links
where
caller_id in
(
select distinct
child_id
from
dss_transactiondetails
)
union
select
called_id
from
ctv_links
where
caller_id in
(
select distinct
called_id
from
ctv_links
where
caller_id in
(
select distinct
child_id
from
dss_transactiondetails
)
)
union
select
parent_id
from
ctt_object_parents
where
object_id in
(
select distinct
called_id
from
ctv_links
where
caller_id in
(
select distinct
child_id
from
dss_transactiondetails
)
)
union
select
parent_id
from
ctt_object_parents
where
object_id in
(
select distinct
called_id
from
ctv_links
where
caller_id in
(
select distinct
called_id
from
ctv_links
where
caller_id in
(
select distinct
child_id
from
dss_transactiondetails
)
)
)
union
select
object_id
from
ctt_object_parents
where
parent_id in
(
select distinct
parent_id
from
ctt_object_parents
where
object_id in
(
select distinct
child_id
from
dss_transactiondetails
)
)
union
select
object_id
from
ctt_object_parents
where
parent_id in
(
select distinct
parent_id
from
ctt_object_parents
where
object_id in
(
select distinct
called_id
from
ctv_links
where
caller_id in
(
select distinct
child_id
from
dss_transactiondetails
)
)
)
union
select
object_id
from
ctt_object_parents
where
parent_id in
(
select distinct
parent_id
from
ctt_object_parents
where
object_id in
(
select distinct
called_id
from
ctv_links
where
caller_id in
(
select distinct
called_id
from
ctv_links
where
caller_id in
(
select distinct
child_id
from
dss_transactiondetails
)
)
)
)
)
and cdt.object_type_str in ('Progress Program'
,'Cobol Program'
,'C++ Class'
,'VB.NET Class'
,'ColdFusion Fuse Action'
,'VB MDI Form'
,'SHELL Program'
,'ColdFusion Template'
,'C/C++ File'
,'C# Class'
,'Java Class'
,'VB Module'
,'Session')
)
covered;

DLM Reviewed(local):
set search_path = test_local;

select ''DLM Reviewed'' as check_description, cast((select count(*) from acc where prop = 1) as text) as compute_value1, cast((select count(*) from acc where prop in (1,65537)) as text) as compute_value2, cast((select count(*) from acc where prop = 65537) as text) as compute_value3, cast((select count(*) from acc where prop = 32769) as text) as compute_value4, 

cast( (((select count(*) from acc where prop = 1) * 100 + .000000000001)/ ((select count(*) from acc where prop in (1,65537)) + .000000000001)) as text) as percentage_ratio, 
case when (select count(*) from acc where prop = 1) > 0 then ''RED'' else ''GREEN'' end as rag

**LargeSCC**
This check will search for objects which are part of "largescc group" if object found then check will "Fail" otherwise status will be "Pass".
SELECT count(*) FROM fp_largescc

Additionally, Checks are done based on "FP" license applied or not.  

<a name="Bat"></a>
## How to use Bat File
If we forgot to use the extension during analysis/snapshot time, in that situation we can use the bat tool to get the same output.
Points to check before using bat tool.
1. Bat tool will be available in the same extension which has been downloaded from the CASTEXTEND/Extension Downloader with the name of "com.castsoftware.uc.imagingeligibilitytool".
2. In this folder "onboarding.bat" file available. 
3. Right click and open in notepad++.
4. Provide the required details and then execute it.

<a name="KnownIssues"></a>
## Known issues
* none reported. Please report the issues to tooling team

<a name="Limitations"></a>
## Limitations and potential enhancements
add any if known enhancement

<a name="RN"></a>
## Release Notes
* Version 1.0.1 Added Bat tool file 
* Version 1.0.2 Added non fp support and large scc group check 


