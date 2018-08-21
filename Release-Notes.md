
## Release 7.0.2.1: ICD10 bug fix (planned)

## Release 7.0.2.0: i18n 21 Aug 2018

The main thrust of this release was hiding the Americanisms, for example SSN and Zip code, in the new patient entry/edit screens. At the same time flexibility was incorporated to allow these screens to be configured for various situations regarding ID documents and locality designations.

In addition, behind the scenes the beginnings of RXNORM incorporation are occurring.

### Database Changes

1. A new table c_List_Item was added and populated. This contains the added lists for Countries, Id Document types, and Locality types.

1. A new table p_Patient_List_Item was added to record the country, id document type and number, and locality entries for each patient. The address_1 column in p_Patient was also widened to 80 characters.

1. A default was added to the o_Service table to automatically populate the id column with the default newid().

1. New tables c_Drug_Brand, c_Drug_Brand_Ingredient, c_Drug_Generic, and c_Drug_Generic_Ingredient were added to record the RXNORM names and concept identifiers for each drug in the RXNORM prescribable database. These will be used to match with drugs currently in c_Drug_Definition. 

1. New tables c_Drug_Interaction and c_Drug_Interaction_Class were added to record the drugs involved in interactions as prescribed by the U.S. Office of the National Coordinator for Health Information Technology (ONC). These reflect the high priority and non-interruptive tables from https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3422823/ and  https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3628052/ . They are not yet operational within the application.

1. The ICD10-2019 table was imported, which is effective October 2018. Resultant changes to the application data will occur in a subsequent release.


### Application Changes



## Release 7.0.1.0: ICD10  3 Aug 2018

We started from existing EncounterPro-OS version 6.1.1, which seemed to be the last complete production release.

The source for the Powerbuilder application from Assembla was marked at 6.2.6; this source was downloaded but not applied to the trunk. It is available for reference in a separate ws_objects folder.

### Database Changes

The 6.2.2 release was associated with Mod Level 201.3. We have avoided Mod Level 201, and assume a start from Mod Level 200.3 which was associated with 6.1.1. A combined installer is available which allows installation of a new database at this level:
<code> https://sourceforge.net/projects/encounterpro-os/files/Combined%20Installer/6.1.1/ </code>

When you install 7.0.1.0, it is therefore assumed you are starting at Mod Level 200. A new Mod Level 201 is supplied with the installer, which is basically empty. The existing Mod Level 201 has been retained in source for reference. The new Mod Level 201 needs to be applied (this will occur on application startup). Then after Mod Level 201 is applied, the next application startup will require Mod Level 202. Mod Level 202 is the database level compatible with 7.0.1.0.

Here is a summary of the changes.

1. A new icd10_code column was added to the c_Assessment_Definition table.

1. Map existing assessments to their ICD10 equivalents using the original_icd_9_code column (or icd_9_code if that was null) and the ICD9 GEM. This mapped 11,197 records. There were 936 records which could not be mapped. 278 of those were not mapped because both icd_9 columns were null, and the rest were not mappable using the GEM.  
Of the ones that were mapped, there are multiple assessments mapping to a given icd10_code. I think this is to be expected given the differences between ICD9 and ICD10.

1. On these mapped records, if there was no existing long_description (which was true of most of them), long_description was populated with the ICD10 description.

1. Next, records were added from the ICD10 table which were not mapped to existing assessments. These have assessment ids beginning with "ICD", and there were 64,240 of them. Description and long_description are the same when the ICD10 description is less than 80 characters long. In cases where it is longer, then the description is truncated and "..." added at the end. There were 29,186 truncations.

1. The assessment_types of the added records were set to SICK unless particular terms were found in the description, or unless it was within the OB sections of ICD10. Here is the logic.  
`           CASE WHEN icd10_code like 'O%' or icd10_code like 'P%' THEN 'OB'`  
 		`WHEN descr like '%allergy%' THEN 'ALLERGY' `  
 		`WHEN descr like '%Family History%' THEN 'FAMILY'`  
 		`WHEN descr like '%History%' THEN 'PROBLEM'`  
 		`ELSE 'SICK' END`

1. Risk levels and acuteness for the added assessments were set according to the appearance of certain letter sequences within the description text.

1. Two new columns in the c_Assessment_Category table  
    1. icd10_start varchar(3)   
    1. icd10_end  varchar(3)   
These were populated with the corresponding ICD10 groups.

1. In other tables, columns named "icd_9_code" or similar were renamed like "icd10_code". 

1. Procedures, functions, and triggers referring to "icd_9_code" or similar were modified to refer to "icd10_code". 

### Application Changes

The other major changes (apart from ICD10) for this release, in a few words, were:  
* Upgraded to Powerbuilder 2017 R3, building on Windows 10 64-bit
* Fixed the broken internal links within the HTML Help
* Remove u_richtextedit_base object (substituted u_richtextedit)
* Improvements to logging
* Added utility to build Mod Level mdlvl files from source
* Added capability to install bulk upload files in user attachments share

Here are selected messages from the commit log (reverse chronological order).

<pre>
Reset log message source references
Prevent error from hidden drugs tab when saving assessment
Move setRedraw's to be at top level only, to reduce flicker
Protect against possibility of NULL chlidren
Use sort_sequence from found record, not to-find record
PB2107 object rewriting eliminated binary udo
Rather than closing the dialog when the user might not be looking, just BEEP to get her attention.
Un-check the Create On Demand checkbox, which ends up causing crashes later because tabs have not been selected yet.
Remove default Acute from acuteness column and make it nullable
Add fake 201 mod so we can skip it and get to 202
Add upgrade scripts application used to construct mdlvl files.
Complete other application fixes which had been previously made (not having to do with assessments).
Remove UPDATE because trigger was self-mutating, resulting in datawindow error that row had been updated between retrieve and update
Move w_svc_config_database to svc_configuration.pbl, and rearrange a bit
Fix the rest of the warnings, remove unused Windows API
mod level script improvements for c_assessment_definition
Eliminate SetCursor causing crash, drop some old unused objects, fix some warnings and make buildable
Install wsclient and pbdom PBX for PB 2017, Check for Edit Assessment permission, remove custom  image viewer
Update build scripts, add Upgrade Scripts app, start on DML changes
Deployment improvments, logging improvements, rich text edit correction, project reset
Remove empty PBLs
Add Interfaces
Add Help files
Application changes ICD9 -> ICD10
Database changes ICD9 -> ICD10
Mod preparation for ICD10 change
Move Assembla source files (ahead of 6.1.1) into 6.2.6 folder for reference. We are starting at 6.1.1.
Commit migrated PBLs
Migrated 6.1.1 PBLs to PB 2017 R2
Initial upload of 6.1.1 PBLs
Workspace and PBR from PBL Reference 6.1.1
Initial upload from Assembla
Update README.md
Initial commit
</pre>