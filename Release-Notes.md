
## Release 7.3.2: Rwanda drug valid_in additions (18 January 2026)

1. Change default attachments share to C:\Users\Public\Documents\Attachments
1. Prefer result range from c_Observation_Result_Range in patient results

### Database Changes (Mod Level 234)

1. Added 'rw;' to valid_in for generic and brand-name drugs on Rwanda's register which are already in the database from RxNorm, Kenya or Uganda additions
1. Added brand names for generic formulations already in the database, where the brand on Rwanda's register differed from previous brands.
1. Corrected handling of synonym lookup in v_drug_search to prevent nulls when preferred_term is not populated

Selected commit log messages
<pre>
Release 7.3.2, Mod level 235
Correct bug preventing population of dose_unit and dosage_form columns in c_Package
Replace MessageBox with logged visible message
Widen result_unit and updated_by columns to follow db changes
Search using synonym term if preferred_term is absent
Set is_generic when adding to c_Drug_Definition
Utility functions when incorporating drugs from outside sources
Add optional ordering column
Prefer result range from c_Observation_Result_Range in patient results
Searches should return results for any of term, alternate, or preferred_term from c_Synonym for drug_ingredient
Created new pbl to hold pbdom.pbx, changed path to attachments folder
Change attachments share to C:\Users\Public\Documents\Attachments
</pre>

## Release 7.3.1: Lab test result ranges (9 November 2025)

1. Upgrade Powerbuilder to 2022R3 in order to access the most recent RTF editor which implements tables
1. Implement tables in the lab grid format output code
1. Remove the Who column, but leave a note at the bottom about who performed the test
1. Add unit column to lab format table
1. Fix the Print and Setup button placement on w_encounterpro_report

### Database Changes (Mod Level 234)

1. Add result ranges and associated data for the NZ series of lab tests
1. Widen unit_id, result_unit, age_range_category columns in results_range table
1. Add unit_ids for new units encountered in lab result ranges
1. Widen user id columns throughout, including modified_by etc, to allow Windows domain users and Azure Entra Ids to be used
1. Ensure workplan 0 is present

Selected commit log messages
<pre>
Fix indentation
Import 2022R3 pbdpm.pbx to new pbdom.pbd in client folder
Release 7.3.1, mod level 234
Change to Runtime 22.2.0.3441 2022R3
Upgrade to Powerbuilder 2022R3
Import lab reference tests and related records
Insert default group id
Move to Powerbuilder version 2022R3 and new version of RTF plugin
Add unit column to results grid
Add unit field
Remain compatible with PB 2022R3
Change grid procedure to take advantage of table objects in new RTF plugin version
Move to Powerbuilder version 2022R3 and new version of RTF plugin
Replace CURRENT DATE syntax
Widen result_unit column
Widen unit_id, add detail column
Widen age_range_category
Ensure the workplan 0 is present
Revise the logic to match the comment
Widen user id columns
Add insane IACCEPTMSOLEDBSQLLICENSETERMS=YES
Improve error message
Avoid null pointer exception after logging out
Null pointer can occur when logging out; don't alert the user
Refactor to use f_popup_return
Avoid null pointer exception after logging out
Fix the button placement so the Print and Setup buttons are not partly hidden
Update bug.yml
Copy the artifacts to the Demo build folder after building
</pre>

## Release 7.3.0: Friendly network messages (25 April 2025)

1. Add update of modified_by when merging patients (#68), correct error during merge (#88)
1. Change message text to Bold and background to mint, to make the message more readable
1. Substitute a friendlier message for all network errors
1. Fix the non-working Color button in the Role definition dialog
1. Add the MSOLEDB installer to the regular installation
1. Introduce a delay function when connecting to the demo, to make it more likely to use the free server

### Database Changes (Mod Level 233)

1. Correct syntax error causing new observations unable to be added (#92)
1. Check for preset value rather than NULL if nullable column or value is involved (#91)

Selected commit log messages
<pre>
Refactor with f_popup_return
Remove unused locals
Change text to Bold and background to mint, to make the message more readable
Display friendlier message for all network errors
Fix the Color button as indicated by the log error ":Error accessing external object property color at line 1 in clicked event of object st_color of w_role_definition"
Mistakenly added declaration into parameter list in Release 7.2.8, causing this procedure to be non functional
Check for preset value rather than NULL if nullable column or value is involved (#91)
Add update of modified_by when merging (#68), correct error during merge (#88)
Revert to cpr as default
Correct copyright date
Correct source folder for demo installer. Remove any existing EncounterPro.ini for the demo (does not require an ini file).
Add the MSOLEDB installer to the regular installation (was already included in the demo).
Add logging of attempts to connect and 10-second delay between attempts for demo server
Remove SOAP client and dependent EPIE objects; if needed to re-implement, will use RESTful web service / Azure
Add loop to attempt free demo server for 3 minutes before failing to demo1
</pre>

## Release 7.2.9.0: Regression cleanup (22 March 2025)

1. Wrong type assigned for global (#86)
1. Fix patient name regression from 7.2.6 (#90)
1. Prevent errors and freeze from script config window (#89)

### Database Changes (Mod Level 232)

1. Revert fn_immunization_next_dose_date (#85)
1. Add debug logging for #87

Selected commit log messages
<pre>
Release 7.2.9.0, Mod level 232
Add debug logging for #87
Revert fn_immunization_next_dose_date (#85)
Add MSOLEDBSQ in installer
Add patient_documents (#90)
Null protection on exit
Use f_popup_return
Provide object reference
Add local and shortcut return (#89)
Add timeout to allow connection and warmup time, use demo link for is_demo app
Use splash window again, to allow for time to connect to primary Azure serverand warm it up
Improve popup_return error message
Wrong type assigned for global (#86)
Fix patient name regression from 7.2.6 (#90)
Prevent errors and freeze from script config window (#89)
Move retrieve to open, the day and patient won't change for refresh
</pre>

## Release 7.2.8.0: Unbreak Get Patient (20 January 2025)

1. Fix regression which caused disability of Get Patient button (#82)
1. Fix regression which caused no such workplan messages in utilities and configuration pages (#83)
1. Also look for install package in C:\Users\Public\Documents\Attachments

### Database Changes (Mod Level 231)

1. Regression fix was to ensure non-nullable columns are used for null checks in lieu of @@rowcount

Selected commit log messages
<pre>
Release 7.2.8.0, mod level 231
Ensure non-nullable columns are used when checking target variables for NULL in lieu of @@rowcount
Reduce log noise
Installer needs to be admin level to create attachments share
</pre>

## Release 7.2.7.0: Drat that flicker (11 January 2025)

1. Prevent disappearance of office page during refresh update (#78)
1. Prevent error in selectionchanging event when first starting app
1. Better determination of is_demo_version


### Database Changes (Mod Level 230)

1. Revise objects using @@ROWCOUNT after SELECT, because this doesn't work as the code expected. @@ROWCOUNT is not changed after a SELECT which does not populate any variables.
1. Remove unused and superceded functions and procedures, and remove some to Extended or Uncommitted folder
1. Stop trigger recursion errors on p_patient
1. Correct refactoring error from Feb 2024 causing approved_by, ordered_by, ordered_for, completed_by user type attributes to be missed (would have returned the userid value instead from 7.2.1.7 thru 7.2.6.0)
1. Refactor fn_age_range_compare as inline tvf, avoiding unnecessary querying of age_range table. Also needed because the @@ROWCOUNT function doesn't = 1 for a valid id, unless the row is already in the cache; causing a NULL return


Selected commit log messages
<pre>
Release 7.2.7.0, mod level 230
Ensure fn_ calls use dbo.prefix
Revert use of CURRENT_DATE, only available in Azure. But use getdate() in lieu of get_client_datetime for efficiency when truncating to DAY anyway.
More efficient method for date truncate https://kendralittle.com/2011/01/06/daterounding/
Retrieve working jmj_log_performance procedure from Extended folder
Prevent disappearance of office page during refresh update (#78)
Prevent error in selectionchanging event when first starting app
Make main menu visible for developers
Retrieve working jmj_log_performance procedure from Extended folder
Use CURRENT_DATE to optimize
No need to copy to separate demo app folder, control with installer setup instead
Revise objects using @@ROWCOUNT after SELECT, because this doesn't work as the code expected. @@ROWCOUNT is not changed after a SELECT which does not populate any variables.
Remove unused and superceded functions and procedures, and remove some to Extended or  Uncommitted folder
Hard code Uganda time to see if it improves efficiency
Remove some unused db procedure calls, be sure the cprsystem password is the new one for the demo database, even in dev env
Stop trigger recursion errors on p_patient
Inline fn_patient_object_document_status for efficiency
Correct refactoring error from Feb 2024 causing approved_by, ordered_by, ordered_for, completed_by user type attributes to be missed (would have returned the userid value instead from 7.2.1.7 thru 7.2.6.0)
Refactor fn_age_range_compare as inline tvf, avoiding query of age_range table. Also needed because the @@ROWCOUNT function doesn't = 1 for a valid id, unless the row is already in the cache; causing a NULL return
Improvements to demo scripts
Better determination of is_demo_version
Remove commented replaced code
Move attachments, utilities and help files to Public\Documents. Release 229 7.2.6.0
Improvements to demo scripts
More db fixups with second run of demo creation
</pre>

## Release 7.2.6.0: Double the demo (14 December 2024)

1. For the demo installation, hard code connection parameters to connect to the "free" server, then connect to the non-free public one if that fails (probably due to it being auto paused).
1. Add gnv_app.is_demo_version variable
1. Update the demo hint because Dr. Pat Pedia has been marked inactive in the demo database.
1. In this release, Utilities has been moved from a separate installer to copying the DLLs into C:\Users\Public\Documents\Utilities.

### Database Changes (Mod Level 229)

1. Replace [text] datatypes with [nvarchar](max). Created the demo with UTF8 charset, and that does not support text datatypes.
1. Found the source for table creation was very much out of date when forced to create the database from scratch for the "free" server.

Selected commit log messages
<pre>
Release 7.2.6.0, Mod level 229
Public demo installer setup fixes
Functions should always be created with the schema reference
Missing sort_sequence column name
Add missing permissions
Set/Use gnv_app.is_demo_version
Update the demo hint
ASK is not an option for the demo
When connecting to free server, switch to non-free one if it doesn't respond
Synchronize source with actual tables. Move tables not supported in current GreenOlive to Extended folder. Refactor most permission grants to be on one line.
Replace [text] with [nvarchar](max) due to "Column or parameter has type 'text' and collation 'Latin1_General_100_CI_AS_KS_SC_UTF8'. The legacy LOB types do not support UTF-8 or UTF-16 encodings. Use types varchar(max), nvarchar(max) or a collation which does not have the _SC or _UTF8 flags."
Patient Alias already being inserted from tr_p_patient_insert, no need for update
</pre>

## Release 7.2.5.0: It's all about the drugs, man (1 November 2024)

1.Pull transaction logic up when saving display script (#77)
1. Only consult menu cache if not in config mode (#60)
1. Add playback_log to record messages that would otherwise have been rolled back
1. Refinements to self upgrading logic after testing (#51)

### Database Changes (Mod Level 228)

1. Set generic ingredient names to lower case, except where upper case is needed for proper names and acronyms
1. Updated Tall Man list per new Australian standards, and applied to generic and brand names
1. Added rollbacks where missing in sp_local_copy_display_script procedure (#77)
1. In yet-to-be implemented c_Drug_Pack, added pack_ prefix to column names
1. Corrected several drug spellings and relationships (#75)
1. Added preferred_term column to c_Synonym and populated it to prefer the INN
1. Referring to Australia's name modernizaton project, added many new synonyms

Selected commit log messages
<pre>
Release 7.2.5.0, Mod level 228
Don't reuse temp table name in same batch
Rethink tallman functions for efficiency and correctness.
Add pack_ prefix to c_Drug_Pack columns
When looking for brand name synonyms, use new brand_name synonym type
Add rollbacks in local copy procedure
Pull transaction logic up when saving display script (#77)
Only consult menu cache if not in config mode (#60)
Add playback_log to record messages that would otherwise have been rolled back
Refinements to self upgrading logic after testing (#51)
</pre>

## Release 7.2.4.0: Improved script editor (8 September 2024)

1. Add the background picture for the splash screen in the resource file
1. Enhanced the script config treeview to include descriptive information, add visible newlines when debugging
1. Sized the script config window so the script can be seen at the same time
1. Suppress the observation_description when printing comments, and remove an excess newline before the comment title (#70, #71)
1. Create f_popup_return to standardise popup return handling and give more info when nulls encountered

### Database Changes (Mod Level 227)

1. Refactored varchar(4000) to nvarchar(max) in procedure declarations
1. Trim observation result values when saving them to avoid extra newlines within the data
1. Optimize caching of office_status to reduce network traffic

Selected commit log messages
<pre>
Release 7.2.4, Mod level 227
cast to varbinary
Expand all children when command is selected by Ctrl-E from the script window
Refresh the treeview after editing a node so it doesn't get lost
Try to be more precise about the end of the footprint
Update timezone and trim result values
Use add_cr internally, leaving blank_lines for the user
Suppress the observation_description when printing comments, and remove an excess newline before the comment title
Check for null param_object, add "this." for clarity
Make the window smaller so the script can be seen to the right. Add shortcut n key for Next key when debugging command by command.
Add more descriptive text to the node description
scroll_down() to see the bottom of scripts during debugging
Add show_newlines to make newlines visible during debugging, and replace non-working clear() with replacetext("")
Replace varchar(4000) with nvarchar(max)
Trim result values when saving them
Replace text data types with varchar(max) in functions and procedures (was done earlier in columns)
Old method signature does not exist
begin transaction earlier
Rename close function to close_me, to avoid confusion with close event
To avoid null references, substitute f_popup_return for popup_return = Message.PowerObjectParm.
Prevent null reference
Reduce severity to avoid repeated user messages
make occurrence visible in log
Rename close function to close_me, to avoid confusion with close event
Reduce severity to avoid repeated user messages
Return if picture has 0 height or width, prevent divide by zero
Different name to distinguish button_pressed vs button_was_pressed function
Use HALT CLOSE to stop app after connection error or unexpected null reference
Re-import missing prescription reports
Revise caching of office_status to use c_Table_Update
Update bug.yml
Remove stray parenthesis causing syntax error
</pre>

## Release 7.2.3.0: Just look at my Display Script (17 August 2024)

1. Replace IsNull to avoid silent truncation (#40)
1. Add caching of office status to improve performance
1. Changed default comment title from T (Title) to N (No title) (#70)
1. Change button titles in prior meds window (#65)
1. Removed hard coded blank line in standard progress note as it seemed to be part of the extra-line problem (#71)
1. Revise appearance of display script editor and fixed some keyboard shortcuts (#67)
1. Populate created user, populate modified_by when merging (#68)
1. Refactor to use nvo_imagemanipulation, to hopefully fix jpg attachments (#69)

### Database Changes (Mod Level 226)

1. Replace IsNull to avoid silent truncation (#40)
1. Populate created user, populate modified_by when merging (#68)

Selected commit log messages
<pre>
Add caching of office_status to prevent frequent database queries unless needed
New dataobject and structure to support caching office status
Add recommended index
Add missing images to resource file, remove incorrect files from previous builds
Replace IsNull with CASE whenever there is a possibility the first argument is shorter length than the second, to avoid silent truncation (#40)
Revise help file to accurately describe display style
Use null for display style rather than bogus one (no pipes)
Tentatively removed all observation descriptions, but then used if(true) to keep it in for now. Changed default comment title from T (Title) to N (No title) (#70)
Change button titles (#65)
Add global variables for display script debugging
removed blank_line as it seemed to be part of the extra-line problem (#71)
shortcut return if nothing changes
Added id numbers to step descriptions, used different icon for disabling, fixed some keyboard shortcuts (#67)
changed appearance
Add display_script_id column
Change to 7500 character check  for conservatism
Revise help file to accurately describe display style
Replace IsNull with CASE whenever there is a possibility the first argument is shorter length than the second, to avoid silent truncation (#40)
Remove return -1 when it's just download failure. That should allow it to continue with the present version.
Prevent null reference on istr_menu
Populate created user, populate modified_by when merging (#68)
Refactor to use nvo_imagemanipulation, to fix jpg attachments (#69)
Cannot write installation log to Public\Desktop, instead go to Public\Downloads
Fix references to GreenOlive EHR including document paths
Remove o_log updating from upgrade_database
Fix incomplete refactoring refresh method
Rebuild 225 installer (new compile date, same release number)
Fix client link to add Github tag mod level
</pre>

## Release 7.2.2.0: Appointments and Attachments (13 June 2024)

1. Change Encounter to Appointment in titles, labels, user messages, log messages (#59)
1. Incorporate folder list into soap page, eliminate Lab results folder (#56)
1. Use external manifest hacked per Appeon instructions to improve Windows font dpi handling on high res monitors (#61)
1. Add will_display_results_or_progress to avoid printing treatment headers when there are no results or progress for the treatment (#58)
1. Add preferences for progress note titles and text. (#57)
1. Change display_progress Standard  format from grid using tabs to bold progress_type and blue text below hard left (#57)
1. Change Encounter to Appointment in titles, labels, user messages, log messages (#59)

### Database Changes (Mod Level 225)

1. Add preferences for format of clinician notes (#57)
1. Fix SQL errors in Patient Canceled display scripts (#40)
1. Replace getdate() with get_client_datetime() (#55)
1. Add stored procedure source for caching recent observations

Selected commit log messages
<pre>
Release 7.2.2.0, Mod level 225
Fix headers on function scripts
Change Encounter to Appointment in titles, labels, user messages, log messages (#59)
Safer version of get_client_datetime
Add preferences for format of clinician notes (#57)
Fix SQL errors in Patient Canceled display scripts (#40)
Incorporate folder list into soap page, fix various UI quirks, rework w_svc_external_objects.do_source into several subroutines, eliminate Lab results folder (#56)
Use external manifest hacked per Appeon instructions to improve Windows font dpi handling
WIP: New attachments page (#56)
Change to external manifest to fix Windows font dpi issues on high res monitors
Move location.pbl to the expected place in the pbl order
Add will_display_results_or_progress to avoid printing treatment headers when there are no results or progress for the treatment. Add preferences for progress note titles and text. (#57, #58)
Correct text obscuring window title in w_pop_yes_no_alert
Change display_progress Standard  format from grid using tabs to bold progress_type and blue text below hard left (#57)
Change Encounter to Appointment in titles, labels, user messages, log messages (#59)
Because the getdate replacement is used in defaults, it can't be changed unless the defaults are dropped first
Change Encounter to Appointment in titles, labels, user messages, log messages
Change font from Tahoma to SegoeUI
Remove original setting of client_link: too soon
Add client_link_start gnv_app instance var to make client_link structure obvious
Replace getdate() with get_client_datetime() (#55)
Add stored procedure source for caching recent observations
Move li_attribute_count determination into the if statement so it isn't needlessly executed
Cache recent observations up front, and use cache to check service secure_flag
</pre>

## Release 7.2.1.9: Prior Meds and auto client upgrade (3 May 2024)

1. Arrange for the client to be self updating in the future (#51)
1. Change system_user to original_login for Azure (#52)
1. Prevent error from appearing after adding an observation (#50)
1. Remove license checking code left over from EncounterPro commercial (#49)
1. Add Prior Meds service and treatment_type, and invoke it from the small Meds area instead of Current Meds. 
1. Move help files to installation folder. 
1. Installation folder is now Public\Documents\GreenOlive_EHR
1. Install as ordinary user, not admin
1. Cache preferences in the client, eliminating constant checking for preferences in database.
1. Disable 1997 U.S. standards checking (visit levels passed) as not applicable for Africa
1. Set encryption when connecting to Azure and change cprsystem password to meet Azure password criteria
1. Add build script for Azure demo 


### Database Changes (Mod Level 224)

1. Add client_link to c_Database_Status to enable automatic upgrades
1. Refactoring meant to improve performance
1. Remove references to external databases for compatibility with Azure Single Database
1. Correct failure to open chart due to out-of-memory, seen when making db compatibility 150


Selected commit log messages
<pre>
Cannot update o_log in release because an o_log record is pending commit
Corrections to scripts for release (Add IF EXISTS etc)
Remove print statements in input
Two buttons, one to include strength (formulation) or not
Remove prior treatment if it is clicked, no questions asked
Depending on whether strength should be included, open either formulation dialog or dosage form list
Pass include_strength through to control when formulation select is offered
w_do_vitals Meds list should also be prior meds, not current
Replace exists property (keyword) with ib_exists
Install as ordinary user, move help files to installation directory
Move Help files to installation folder
Add recommended indexes to help performance
Change chart top center meds area from current meds to prior meds
Change Contraindication "Prescribe" to "Prescribe/Record" in case a prior med causes a contraindication warning
Force medications to be available for prior meds
Change CURRENT MEDICATIONS subtitle to PRESCRIBED MEDICATIONS
Offer to add duration and formulation when picking prior medication
Show only Prior Med treatments on Prior Medications service
Change "Current Medications" to "Prescribed Medications"
Check the database first, then the computer
Eliminate needless calls to fn_specific_preference for room sorting
Extract fn_document_wpi_for_object
Substitute original_login for system_user
c_Preference flags are not used or returned by this procedure. The universal_flag preference isn't applicable to EncounterPro OS
Refactor to use more-efficient fn_document_wpi_for_object
Fix permissions for cprsystem
Because universal_flag is inoperative (no Epro_Updates), and the results are the same for either 'N' or 'C', simplify the logic
Refactor fn_user_in_room, hoping to improve performance for this function which is executed every 5 seconds
Move u_component_treatment_medication with other treatment components
Change status like to status =
Remove Join hints to improve performance
Disable this function (meeting US 1997 standards for billing) as not applicable to our use case.
Comment out references to original encounterpro servers
Remove check of msdb database which doesn't exist in Azure
Add cprsystem permission
Refactor subquery to CTE, cleanup
Correct failure to open chart due to out-of-memory, seen when making db compatibility 150
Add prior treatment, and move commented code for past_treatment from w_trt_pick_drugs
Add Prior Meds service and window.
Move past_treatment code to u_component_treatment.define_treatment_xx
Save retrieve argument, which then updated the version from 5 to 19
Set encryption when connecting to Azure, correct legacy password
Reload office preferences after setting new preference
To make the database connection less chatty, cache the preferences at startup and refer to the cache rather than querying the database each time
Remove past_treatment when opening w_trt_pick_drugs (Moved to u_component_treatment.define_treatment_xx)
Reduce importance of check encounter context error
Prevent null reference error
Correct window name in message
Add permissions to cprsystem
Simplified utilities EPVersion
Run the installer with the stock Run command, to allow us to quit when it is launched. Then it will be able to overwrite the client.
Also check running filename for "Demo" to determine whether to add the help icon
Automated client upgrades
Add client_link for automating client upgrades
Detect running filename, and make windows user_profile directory available
Change location of help file to the program directory
Don't insert a treatment type if it already exists for the observation (#50)
Change cprsystem password to keep Azure happy
Flag display_script_id = 0
</pre>

## Release 7.2.1.8: To the cloud and beyond (23 March 2024)

1. Use DLL importer to replace OLE connection to Utilities (#6, #32)
1. Add RecheckRows to DBPARM to prevent error seen: rows changed between retrieve and update (#48)
1. Create a setup script for the Azure demo, and make the build scripts build a demo version on every release.

### Database Changes (Mod Level 223)

1. Drop encrypted procedures from the database (they were for the previous commercial version)

Selected commit log messages
<pre>
Create a setup script for the Azure demo, and make the build scripts build a demo version on every release.
Add help button for Demo user
Use DLL importer to replace OLE connection to Utilities (#6, #32)
Remove incorrect fix for row changed between retrieve and update problem (#48)
Add RecheckRows to DBPARM to prevent error seen: rows changed between retrieve and update (#48)
Refactor to avoid out of memory condition when going to compatibility level 150
</pre>


## Release 7.2.1.7: Search my birthday (10 March 2024)

1. Allow users to use dd/mm/yyyy when searching for patient DOB (#44)
1. Fix adding attachments (#47)
1. Stop application freeze when using compatibility 150 (#46)
1. Suppress error message when workplan not found (#43)

### Database Changes (Mod Level 222)

1. Refactor fn_attribute_description to avoid driving the optimizer out of memory with so many table references, by hiding them within individual called functions. Allows compatibility 150 (SQL Server 2019) to work.
1. Replace unquoted user_id column references with [user_id]; I have seen this particular reserved word column name break queries. (Procedures, functions, and triggers).

Selected commit log messages
<pre>
 Release 7.2.1.7 installer
 Need SET statements due to computed column in c_Drug_Generic
 Remove source items referring to a jmjtech server. This does not exist in the open source version.
 Editmask unsuitable for ddmmyyyy, change to sle (#44)
 Release 7.2.1.7, mod level 222
 Add Uganda Melatonin effectivity, email 17/12/2023
 Correct error in copy SELECT
 RETURN after picked scriptl which uses CloseWithReturn (#47)
 Set search mask to [shortdate] for patient criteria (#44)
 Rename files for consistency
 Be sure to copy attributes also
 Refactor to avoid out of memory condition when going to compatibility level 150
 Replace unquoted user_id with [user_id]
 Cannot insert to o_Preferences if preference_id is null (protect em_type from being null)
 Move check for ##identity up to be more reliable
 Suppress error message when workplan not found (#43)
 Add reminder to change project version number
 Add commit after alter tables so upgrade script can continue
 Remove ZMAX updates
</pre>


## Release 7.2.1.6: Moving ahead (13 January 2024)

1. Rebranded internal user-visible references "EncounterPro" and "EncounterPro_OS" to "GreenOliveEHR" except for the software license. The product name is now an application variable, making it easier to target to different products if needed.
1. Avoid long sequence of error messages when connection is interrupted (#39)
1. Add Edit Patient Details privilege (#37)
1. When first opening the chart, be sure to display the default tab (#34)
1. Lower the logging noise level (#43)
1. Avoid unknown room type error message (#42)
1. Added a link to the training video on the Prescription Drug page

### Database Changes (Mod Level 221)

1. Replaced all [text] and [image] column types with [nvarchar(max)] and [binary] to be compatible with SQL Server 2019 and future releases.
1. Revised over 100 procedures, triggers, and views to convert joins to ANSI syntax and be compatible with SQL Server 2019 and future releases.
1. Removed unused stored procedures which reference tables we don't have in our database e.g. u_todo*.

Selected commit log messages
<pre>
Release 7.2.1.6, Mod level 221
Add reminder to change project version number
Add commit after alter tables so upgrade script can continue
Remove ZMAX updates
Clean up some unused leftover drug records
Add Convenience procedure
Drop unused procedures
Update text and image columns to nvarchar(max) and varbinary(max)
Create archive folder
Add source for existing tables (most were proposed in 2019 based on formulations research)
Comment reference to procedures which use tables not in our database
Use ANSI syntax; remove unused procedures
Remove unused stored proc
Remove unused function referencing unused stored proc
Remove functions referencing table not found in our db p_Encounter_Log
Add existing stored proc (removed unused p_Objective_Location)
u_Todo tables are not in our database
Add training video link
Ignore right-click in dw_selected
Add product name to installer
Icon should not include path
Remove old misplaced project file
Add f_unrecoverable to exit from fatal connection error and avoid long sequence of error messages (#39)
Change EncounterPro to gnv_app.product_name
Pull ini file and logging system initialization down from app.open
Lower the logging noise level (#43)
Rely on ancestor to implement dberror, don't override with similar code
Change EncounterPro to gnv_app.product_name, push ini file and logging system initialization down into common_thread.initialize, remove unused locals
Change EncounterPro to gnv_app.product_name
Avoid using return in open event, might cause "Cannot assign object of type str_popup to variable of type str_popup_return"
Remove hardcoded determination of room OK/Dirty icons, instead use database room_type bitmap values (#42)
Avoid logging an error if handle is invalid
When first opening the chart, be sure to display the default tab (#34)
No current_display_encounter is expected for new clients (#43)
Avoid error when message object has disappeared (#43)
Remove unused locals
Loading users is now done in u_component_security
Add Edit Patient Details privilege (#37)
License was missing from builds
Make the window bigger, to allow the license text to be displayed readably.
Avoid null references / incorrect type from PIN window
</pre>

## Release 7.2.1.5: Unbreak attachments (7 October 2023)

1. Protected all Utilities calls with utilities_ok(), which also does lazy initialization now.
1. Corrected attachments bug, by working around longstanding Powerbuilder bug which we hit when replacing Utilities calls with Powerbuilder calls.
1. Replaced all file encoding (BinHex and Base64) Utilities calls with Powerbuilder functions.

### Database Changes (Mod Level 220)

1. Re-update c_Database tables after correcting duplicate name bug.

Selected commit log messages
<pre>
Release 7.2.1.5, Mod level 220
Utilities 1.0.6
Don't add the name again
IsNull apparently doesn't work with ole object
FileRead only works with local blobs
Implemented lazy initialization (utilities_ok) for EncounterPro utilities. Where it was being used to load the upgrade file, a conventional file read is used instead. Replaced the places where it was doing encoding conversions with HexEncode and Base64Encode powerbuilder commands.
Add warnings for mismatched phone prefix and issuing country (#22)
</pre>


## Release 7.2.1.4: Some useful RTF, please (21 September 2023)

1. NameCap preference when formatting names (#8,#9)
1. Add RTF toolbar, popup menu, default view mode to Normal (#15)
1. Fix incorrect function when choosing from treatment menu (#31)
1. Dispense amount should be set if we are editing an existing script (#29)
1. Revert to object for toggling sex (#27,#28)
1. First part of changes to allow attaching videos

### Database Changes (Mod Level 219)

1. Add missing tables in source: p_patient_list_item, Kenya_Drugs, c_Synonym, c_Drug_Tall_Man, c_Drug_Pack, c_Drug_Formulation
1. Update the c_Database_* tables
1. Recompile some corrupted (unused) procedures

Selected commit log messages
<pre>
DML changes for 7.2.1.4
DDL changes for 7.2.1.4
Correct the grant
Add grant
Allow creation of p_Attachment record for large files. Later, add code to upload the file to media server and record attachment_path.
Check for exists before opening file
Check NameCap preference when formatting names (#9)
Add vertical scroll bar (#9)
Set default view mode to Normal (#15)
Add NameCap preference check, and use uppercase for degree except PhD (#9)
Add NameCap preference check, make degree uppercase except PhD (#9)
Add NameCap preference (#9)
Switch to TXText v28 to maintain text color (#15)
Ensure view mode is Normal when scripting, add S display_script_id and C display_command_id when displaying "Error executing sql" (#15)
Enable the vertical scroll bar, popup menu, and toolbar (for access to zoom, primarily). Re-enable the added space at end of line for Input fields. Don't set paper height, width, or right margin. (#15)
Dispense amount should be set if we are editing an existing script (#29)
Add preference for RTF popup menu (#15)
Fix incorrect function when choosing from treatment menu (#31)
Check for NameCap preference when looking to wordcap the name (#8)
p_patient_list_item
Kenya_Drugs
c_Synonym
c_Drug_Tall_Man
c_Drug_Pack
c_Drug_Formulation
Left join is more accurate
Fix varchar type tracking for consistency in c_Database_Column
Use ingredients when populating c_Drug_Definition
Remove = null syntax
Add missing permission
Use yyyy-mm-dd date format for database
Remove unneeded table
Revert to object for toggling sex
c_Actor_Address country must be nullable
Change 'NULL' to NULL
Take the pbls out of the git index
</pre>

## Release 7.2.1.3: Road to recovery (12 August 2023)

1. EncounterPro Utilities 1.0.5.0, issue #6
1. Office contact information, issue #14
1. Change all medication ordering to use formulations (Add meds, edit prescription), issue #20
1. Fix datawindow does not have update capability, issue #21
1. Format phone numbers, issue #22
1. Speed up rendering of RTF area by improving efficiency
1. Update copyright and app icon
1. Add phone prefix area for patient editing
1. Rejigger attachments window spacing, apply encounter filtering
1. Instrument display script performance

### Database Changes (Mod Level 218)

1. Added basic support for export/import scripting
1. Removed guid from o_log, added progress_seconds
1. Update Uganda drugs, starting with Pantop-D
1. Fill in missing dose_units
1. Re-apply wordcap, issues #8,#9
1. Add Lab Results folder
1. Rework pretty name, pretty address, pretty phone to avoid Americanisms

Selected commit log messages
<pre>
Widen country column
Because o_Log is used in the upgrade process, we need to close out the transaction now and begin a new one
Handle null zip, state, address2
Don't show visible error for no formulation selected
InputFieldNames must be invisible
Make building upgrade script non-path specific
Release 7.2.1.3
Make building upgrade script non-path specific
schema creation procs to support configuration export / import
Release 7.2.1.3, mod level 218
Avoid encryption in MSOLEDBSQL
Update copyright, add 2797 runtime
DML-218 data updates
Release 1.0.5.0 Utilities
Add logid and password setting (7.2.1.2)
Bump Utilities version
Move trigger to Triggers folder
Improve handling of NULL inputs
Fix for a bug I ran across in fn_epro_object_properties. Fill in the return_data_type column and make it non-nullable.
Set varchar columns larger to avoid possibility of truncation errors during logging
Remove TX 15 support objects
Re-compile procedures which were found to be corrupted in original database
Create sp_supply_missing_dose_unit procedure to fill in missing dose units when new drugs are added.
Substitute IsNull for Coalesce
Set background back to white
Commit log in a transaction, if no other trans pending in server
Select the specified formulation in set_drug, and improve error handling
Update data source with ANSI joins
Use drug_id, not vaccine_id from c_vaccine.
Refactored to use treatment object
Added some bits from w_drug_admin_edit and w_svc_drug_treatment_edit which are being bypassed. Refactored f_choose_formulation to use treatment object. Ensured a package is selected when opening the window, and formulation form_rxcui is available. Some help may be needed in the future if more than one package is available per formulation.
Bypass w_drug_admin_edit, refactor f_choose_formulation to use treatment object.
Comment out drug administration for now, just log if package not found
Bypass w_svc_drug_treatment_edit, add f_choose_formulation when necessary. Now using only w_drug_treatment.
Remove excess code
Call order_treatment which calls new_treatment within, instead of just new_treatment (same as in f_order_treatment_list)
In order to get w_drug_treatment open (w_drug_admin_edit is now defunct) Include the query when logging this error
Remove initial commas on dbparm
Make add_field a bit more performant
Set tabs on bottom
Reposition command buttons so they don't overlap with tab row
Re-import old v15 TX text control for potential use going to TX text control v28
Update logo/picture and copyright
Update copyright, and revert to default rich text editor
Add Country_Phone_Prefix as a single value list item
Change COALESCE to IsNull, prevents MSOLEDBSQL Command is not prepared error
Add a small left margin to be sure it's visible on the screen
Removed if (allow_editing), we were already within that section to detect this click
Add encounter_id column for filtering
Clarify with this. decorator
Record missing drug ids
Set headerfooter false to make the rte area large
Missing the incrementer
Fix field visibility and validation logic in the Patient data editing window (#23)
Fix visibility of SSN/State/Zip vs. ID Document/Country (#14)
adodb IS used in u_component_property, eg Patient WGT/HGT
Set the DisplayLogLevel to 4 so errors are displayed to the users
Make the document display 2/3 and the list 1/3
Add filtering for encounter_id
Add some small sleep to help with ADODB connection
Fix missing UPDATE capability (# 21)
fix logging change this to po_null, runtime error)
w_svc_drug_treatment_edit no longer in use, issue #20 22/7/2023
Juggle the order of the routines for comparability to w_drug_treatment
Improve null resistance
Allow graceful cancel when Finished button clicked during RTF generation
Add country
sp_update_observation sets last_updated on c_Observation_Tree, so need to re-retrieve (noticed bug in Ciru's o_log)
Add country
Improved error handling
Remove the id and caused_by_id columns from the o_log table. Add progress_seconds decimal column to aid in performance monitoring.
Clean up the Load Schema file function, and return more info about problems
Add log_db_with_seconds to support performance investigations
Instrument the display_script functions to get an idea how long each one takes. Hide the control while it's populating, and update a wait_window with the progress.
Update actor address for country
Fix the tree's background color
Refactor, DRY
Fix retrieve I broke in C.A.R.E. tab
</pre>

## Release 7.2.1.2: Full speed ahead (18 July 2023)

Note, this installer was rebuilt August 2, 2023. There was an error updating the database, which required a new .mdlvl file. At the same time, I removed the TextMaker installer after I found out it needed a product key applied when first running it. If we decide to use TextMaker later, we'll need to install it and apply product keys separately.

1. Issue #8, #9: Wordcap for existing names.
1. Hide Dose Based on widgets (#11)
1. UG branded drug formulation(s) not showing in application (#12)
1. Fix view mode for report RTF window (#15)

### Database Changes (Mod Level 217)

1.  Ensure rxcui, drug_id and name is unique in both c_Drug_Brand and c_Drug_Generic
1.  Add PKs on c_Drug_Generic and c_Drug_Brand
1.  Add mutually_exclusive_items column to c_Workplan_Step

Selected commit log messages
<pre>
1.  Release 7.2.1.2, Mod 217
1.  Need to drop column and constraint before setting generic_name not null
1.  common_name can only be 80 chars
1.  Comment portion of trigger involved in recursive updates causing stack overflow
1.  Ensure drug_id is unique in both c_Drug_Brand and c_Drug_Generic
1.  Add PKs on c_Drug_Generic and c_Drug_Brand
1.  Add mutually_exclusive_items to c_Workplan_Step, not present in our database but is in the app
1.  Recover procedures which had syntax errors
1.  UG branded drug formulation(s) not showing in application (#12) Title case user and patient names (#8, #9), Sync configuration data for Livingston
1.  Hide Dose Based on widgets (#11)
1.  Ignore the db preference for temp_path, and replace c:\temp with userfolder TEMP lookup. This will avoid permissions problems writing to C:
1.  Replace c:\temp with temp_path
1.  Give a little bit of margin around the RTF
1.  Remove egregious transaction
1.  Move view mode setting to post_open, and when Refreshing set to Normal mode before refresh (avoids Japanese looking characters)
1.  Clear the header also (prevent duplication of header on Refresh)
1.  Create epro tempdir if not exists
1.  Add column in table script which was added in Mod 212 to production
1.  Remove installed_local_key column which was added in the 6.1.1 design but excluded in releases and from further development in the open source version (because the change wasn't complete).
1.  Remove dashboard_datawindow_config_object_id column which was added in the 6.1.1 design but excluded in releases and from further development in the open source version (because the change wasn't complete).
1.  Remove [authority_id] and [authority_category] columns which were added in the 6.1.1 design but excluded in releases and from further development in the open source version (because the change wasn't complete).
1.  PBL catchup
1.  Create SECURITY.md
1.  Create PULL_REQUEST_TEMPLATE.md
</pre>

## Release 7.2.1.1: We're in business (8 July 2023)

1. Issue #8: Wordcap for first name, middle name, last name, and address 1 in the new patient entry screen.
1. Issue #9: Wordcap for first name, middle name, last name, and degree and suffix in the new user entry screen.
1. Enable the specific result buttons in the observation attribute editor
1. Change default driver to MSOLEDBSQL 
1. Upgrade to Powerbuilder runtime 2797

### Database Changes (Mod Level 216)

1. Fix up fn_wordcap, fn_strength, and sp_add_epro_drug.
1. Clean up ambiguous synonyms, and re-run TallMan scripts.
1. Disabled the fn_pretty_phone function for now

Selected commit log messages
<pre>
Release 7.2.1.1, Mod level 216, Powerbuilder runtime 2797
Add green-olive-avi-02.ico
Update synonyms and tallman
Disable pretty_phone, exclude generic name NULL, fix fn_strength and fn_wordcap functions
Fix fn_wordcap to prevent null result
Exclude null generic name
Change en_us to en-US
default to MSOLEDBSQL driver
Fix image paths to use PBR file
wordcap for name fields (#9)
wordcap for first, middle, last name and address1 (#8)
Restore object which had been thought unused
Add common_thread.utilities_ok() check
Move EncounterPro folder to C:\
Move PB runtime to 19.2.0.2797, Add blob test to open event
Add obj bin in VS folders
Add urgency and impact textareas
Update new_feature.yml
Delete bug_report.md
Create bug.yml
Create new_feature.yml
Create config.yml
Update README.md
Add covenant badge
Create CODE_OF_CONDUCT.md
Create Contributing.md
Fix README.md links
Spruce up README.md
</pre>

## Release 7.2.1.0: Uganda drugs (25 April 2023)

1. Add optional display of messages if log level decreased in ini file

### Database Changes (Mod Level 215)

1. Add the Uganda drugs which were processed and reviewed last year into EncounterPro, and Uganda_Drugs reference table

Selected commit log messages
<pre>
Release 7.2.1.0 Mod 215, Reviewed Uganda drugs
Allow entry if brand_form_rxcui specified
Increase window height and message height
Display dbconnect input parameters
Add ability to display log messages at ini file log level
Add Uganda interfaces folder
Moved Uganda_drugs to 215
</pre>

## Release 7.2.0.0: Playing catch-up (2 April 2023)

1. Added checks to prevent crashing if utilities isn't properly loaded
1. Rebuilt utilities with improved installer, latest release 1.0.4
1. Make SQL Server authentication the preferred connection mode, to support small LANs without domain authentication
1. Improve the menu system to better support keyboard shortcuts

### Database Changes (Mod Level 214)
Unfortunately this comes without the reviewed Uganda Drugs. I'll be looking to get that ready soon for the next release.
1. New functions to provide standardized formatting for dosage forms and units within formulations
1. Work done on sp_add_epro_drug to standardize the addition process for drug imports
1. Added c_Drug_Source_Formulation table to take the place of c_Drug_Brand_Related and c_Drug_Generic_Related, combining references for all other sources besides RXNORM
1. Added Uganda_Drugs table with reviewed column to track status of Uganda additions
1. Add synonyms for dosage forms
1. Standardize many formulations wording of dosage forms and units designations
1. Remove duplicates in c_Package_Administration_Method
1. Update c_Vaccine to use drug_id rather than vaccine_id as the key
1. Allow only one record in o_Office

Selected commit log messages
<pre>
Temporarily drop insert trigger
Comment print statements to avoid disrupting DDL execution during upgrade
Widen code columns
Add c_Drug_Source_Formulation and Uganda_Drugs.txt
Disintegrating Oral Strip, remove function using cross apply
Avoid errors trying to add null generic name
Use lower case for milli / micro m
Changed function signature
Rebuild CSharpGACTool
Rebuild utilities
Work to improve EncounterPro_OS Utilities installer
New tables to support Uganda drugs
Increase column width
Add vw_dose_unit in source
Table scripts for mod 214
New and changed procedures for mod 214
New functions to support f_sql_property. ODBC Driver 17 does not support SQLSA / SQLDA "syntax error WHERE CURRENT" So, implement two substitutes, one for a NUMBER data type and one for STRING. These are the only two return_data_type in c_property currently for "SQL" property_type
Use new fn_std_dosage_form and vw_dose_unit to add missing packages
New ingredient, dispense_unit, dosage_form, dose_unit functions for Mod 214 to support migration of Uganda drugs
Increase parameter width
test-crash target is only for development
Add utilities_ok() to protect Epro Utilities calls
Add SQL Server authentication and make it preferred
Force native client because ODBC 17 doesn't work with SELECTBLOB
Accommodate ODBC Driver 17 without the need for a DSN
Reflect the conversion to use ODBC Driver 17
For ODBC Driver 17, it does not play well with SQLSA. Substitute 3 new stored procs to return 1 value (string, number, or datetime). If blob / text is needed, will implement later.
Previous reference to sp_primary_service_check removed, there is no longer an o_Patients table
Changes to accommodate ODBC Driver 17 for SQL Server
Work on Kenya drugs
Work on TallMan
In order to make keyboard shortcuts available, create a hidden menu
Extract select_image, remove pb_up and pb_down, Correct Reports to Results, add picture and attachment_details, base logic on attachments visibility
Remove failed_once, failed_mappings, clarify rendering logic
Replace vaccine_id with vaccine_drug_id
Make pb_up and pb_down visible
Remove rendered_file, failed_once, and failed_mappings columns (render every time)
Ciru prefers that the context description override the file name tag
u_component_service_immunization is now hopefully unused, replaced procedure selection with vaccine selection
In order to make keyboard shortcuts available, create a hidden menu. Rename menu to istr_menu.
Protect from divide by 0
Add enforcement for only one record in o_Office, remove old Interfaces files
Tweak button placement
Standardise file naming
Eliminate join on drug_id = vaccine_id (use c_Vaccine table instead)
Prevent additional admin methods getting added if one already there
Added post when calling close() to prevent consistent crash
Make upgrade progress messages log-only
</pre>

## Release 7.1.0.0: Green Olive EHR (31 December 2021)

1. Use Green Olive EHR branding, including changing the background color throughout the app
1. Fix the login / main page sequencing to avoid showing the previously selected client when opening before login. Make the login window smaller and include artwork.
1. Add u_soap_page_results object for the Chart with encounter list at left, menu at right and lab results in the middle.
1. Fix the occasional bug after abrupt stop that the next connection is unsuccessful
1. Default "menu_id" as token1 when Menu is chosen in param class editing

### Database Changes (Mod Level 213)

1. Add Linux script for processing the Uganda drug list into a reasonable data document
1. Improve sp_add_epro_drug, avoiding creation of duplicates in c_Drug_Generic and c_Drug_Formulation
1. Remove previously created duplicates in c_Drug_Generic and c_Drug_Formulation
1. Add unique indexes to prevent duplicates in future
1. Add Livingstone drug list, with reference to Uganda drug list
1. Update valid_in to add UG wherever KE is present
1. Handle other countries besides Kenya in fn_next_country_id

Selected commit log messages
<pre>
Make it re-entrant
Release 7.1.0.0,  Mod 213
DDL changes mod 213
Improvements supporting rxnorm upgrades
New icons for GreenOlive EHR
SET QUOTED_IDENTIFIER ON
Improve readability
Remove rxnorm stuff, correct logic for creating generic record (avoid duplicates)
Correct copied brand -> generic, make the messages appear
Table for Uganda drug reference
Add unique name indexes
Upgrade DML scripts
Make the new country_id function handle more than just Kenya
Script when combined with Excel process, allows import of Uganda drug list for processing
Update column width for rxcui to 20
Update rxcui length to 20
Retroactive correction, applied in 213
Fix frozen encounter menu
Substitute main_window for w_main
Check for data update failure
Add menu_id when menu is chosen
Remove first_time check
Separate out crash_cleanup so it only happens in open event
Protect from null current_user
Change w_main to main_window
Center to w_logon rather than main_window
Param Class substitute for description
Check IsValid also
Reference the main window through main_window variable rather than w_main class reference
Move initialize_objects, first logon, and splash screen from post_open into the app open event
Remove URL from logo
Add retry in case connection structure just needed cleaning
Use fixed window size for w_about
Use variable rather than window_type in IsValid and IsNull checks for main window; resequence w_splash, w_logon, and w_main opening
Fix file encoding
Revert the change to use COLOR_BACKGROUND global. PB rewrites the hard colded value when an object is edited. Instead global-replace with the numeric value.
Use olive green background
Try results derived from observations instead
New SOAP page for results
Change COLOR_BACKGROUND = rgb(165,188,109) for green olive
Do the login in front of the splash screen instead of in front of w_main
Redesign for green olive logo
Always check the objects
Set the background for this object used outside of w_window_base
Set background color separately because not inherited from window_base
Move default UPDATE to DDL script
Remove extra valid_in UPDATE
</pre>

## Release 7.0.3.8: Vaccines (12 September 2021)

1. Introduce Kenya vaccines, activated by the o_Office country code setting
1. Upgrade to PB 2019 R3 build 2703, new runtime. New RuntimeInstaller.msi not yet implemented, still relying on workaround of copying DLLs to previous folder
1. Re-enable EPro utilities install at 1.0.2.0 (rebuilt in Visual Studio)
1. Use latest pbdom document tree as PBD, eliminate previously installed problematic PBX code
1. Add f_choose_vaccine similar to f_choose_formulation, but use the single column approach
1. Call f_choose_vaccine from vaccine specification and recording windows, adding uo_drug_package button to call it

### Database Changes (Mod Level 212)

1. Add valid_in column to c_Immunization_Dose_Schedule, remove from unused c_Immunization_Schedule
1. Re-create c_Vaccine table substituting drug_id column for unused procedure_id. c_Procedure references vaccine_id, which is now an actual vaccine_id not a drug_id, and the drug_id column in c_Vaccine points to the drug_id in use. This allows more than one vaccine to be designated for the same drug (e.g., different age groups). The triggers linking to c_Drug_Definition were discontinued.
1. Add last_updated column to c_Vaccine_Disease to ease re-entrancy
1. Removed workaround bypass for 'Vaccine' drug_type in v_drug_search. Now vaccines need to obey the regular valid_in rules for drugs
1. Create separate procedures sp_add_rxnorm_drug and sp_remove_rxnorm_drug to facilitate rxnorm updates
1. Drop several unused procedures which have non-working syntax per migration report
1. Check c_Immunization_Dose_Schedule.is_valid in jmj_immunization_rules and fn_immunization_next_dose_date
1. Use CLUSTERED COLUMNSTORE INDEX for RXNORM tables to speed lookups

1. Remove 'Vaccine' drug_type from non-vaccines where it was applied incorrectly
1. Eliminate double-spaces from drug descriptions
1. Remove Kenya drugs which duplicate RXNORM ones
1. Add new Diseases 'Smallpox and Monkeypox','Anthrax','Herpes Zoster (Shingles)' and maintain linkages to disease groups
1. Correct some inappropriately truncated generic names in c_Drug_Definition and Kenya_Drugs.
1. Populate drug_id in c_Vaccine, and update relationships in c_Vaccine_Disease
1. Add modern drug makers and vaccine makers and remove obsolete ones
1. Update c_Procedure descriptions per spreadsheet, add new procedures tying to new vaccines
1. Add age ranges per spreadsheet and standardise descriptions
1. Add Kenya records in c_Immunization_Dose_Schedule per spreadsheet
1. Update top 20 entries with wandering common and generic names
1. Add RXNORM 2019/20/21 influenza vaccines, remove the earlier versions

Selected commit log messages
<pre>
Add go after every script
Release 7.0.3.8, re-enable EPro utilities install
Move common initialize and database upgrade to app open event (before w_main open)
Delay setting db mod level until after success upgrading, record upgrade steps in log
Move database upgrade to app open event (before w_open)
Move upgrade up to before w_main open to avoid suppressed errors in initialization
Release 7.0.3.8, add Utilities back in after virus hopefully removed
Use PBRuntime_FILENAME
Use CLUSTERED COLUMNSTORE INDEX, make indexing separate
Influenza new and removed
Substitute newer pbdom, simplify usage
Runtime version upgrade
Workspace change with new version
Release 7.0.3.8
Use f_choose_vaccine to get the formulation
Add drug_id for vaccines
Correct the comment
Add drug_id for vaccine selection
Extract f_choose_vaccine
Add uo_drug_package to allow nurse selection of vaccine formulation if needed
DDL changes Vaccines 7.0.3.8 Mod 212
Fix bug retroactive
Data changes Vaccines 7.0.3.8 Mod 212
Correct drug variations retroactively
Remove stray selects, add GOs
Add new columns in formulations table, update to account for non-removable Kenya drugs
Remove commented lines which were extracted to f_choose_formulation
Retroactively remove double spaces
Remove triggers which automatically maintain relation to c_Drug_Definition; a drug_id foreign key is added, and the vaccine description and status will now be independent of drug_definition
Remove previously superceded objects
Upgrade to PB build 2703
Add soap and pbdom clients to install
Upgrade to PB 2019 R3, new runtime
Upgrade to 2019 R3, add pb.ini and encounter.ini
</pre>

## Release 7.0.3.7: Kenya drugs cleanup, Kenya vaccines (21 March 2021)

1. Fix: Configuration menu title doesn't respond when clicking on some windows
1. Fix: Vaccines procedures not shown on list
1. Remove references within the application to the administer_method field in the packages table (now use c_Package_Administration_Method one-to-many, but GUI references not replaced)
1. Add Export Log button on F3 screen
1. Add Hover text for Selected items (without wrapping) and drug list (with wrapping) in the drug selection window for evaluation, maybe limit hover to only the long ones?
1. Upgrade to Powerbuilder 2019 R3 release

### Database Changes (Mod Level 211)

1. Correct erroneous removal of formulations in Mod 210 
1. Update package administer_methods, remove incorrect Subcutaneous methods for injectables
1. Add generic_form_rxcui column to c_Drug_Formulation and populate it initially
1. Update valid_in by referencing Kenya_Drugs
1. Add Kenya vaccines
1. Update tallman spellings referencing https://www.hqsc.govt.nz/our-programmes/medication-safety/publications-and-resources/publication/1281/
1. Add valid_in column for Immunizations and initially populate with us;ke;

Selected commit log messages
<pre>
 Upgrade to PB 2019 R3, new runtime
 Upgrade to 2019 R3, add pb.ini and encounter.ini
 Add soap and pbdom pbds in library list to work around 2019 R3 PBX problems
 Update to 7.0.3.7
 add copy in my own attachments folder for debugging
 Add generic_form_rxcui placeholders in script
 Rename temp tables to avoid conflicts during single install transaction
 Rename file
 Check for column exists
 Add generic_form_rxcui column for generic list matching
 Upgraded to PB 2019 R3
 Add tooltip to description
 Add tooltip
 Add export log button
 Widen and wrap description
 administer_method is no longer part of the package
 Add export function for system log
 Missing brands
 Show vaccines not in c_Drug_Generic
 Don't lose case sensitivity for tallman table
 Tall man spelling table
 Widen column, add primary key
 need for country specific immunizations
 Add generic_form_rxcui column for generic list matching
 Allow vaccines to work
 Correct logic brand vs generic
 Look for related_generic_formulation
 Insert drug_ids into c_Drug_Definition not brand_name_rxcui
 Retroactive: avoid infinite loop when a term matches two spellings
 Correct Mod 210 erroneous removal of formulations
 Update administer_methods
 Remove incorrect Subcut methods
 Add generic_form_rxcui column and populate
 Update valid_in by referencing Kenya_Drugs
 Add Kenya vaccines
 Reset package dose units 
 Uncomment menu configuration code which was commented during the reorganization
 Rename to get the execution order right
 Can't use the same temp table name again in the single upgrade session
 Remove second dexketoprofen, caused duplicate insertion error
</pre>

## Release 7.0.3.6: Kenya drugs relations, drugs data cleanup (4 January 2021)

1. Set the route (administer method) when opening the treatment window, if there is only one in the list for the package

### Database Changes (Mod Level 210)

1. Remove RXN_Available_strength column from c_Drug_Formulation, add valid_in to c_Drug_Brand and c_Drug_Generic
1. Add generic_only and date_added columns to Kenya_Drugs
1. Add c_Drug_Brand_Related and c_Drug_Generic_Related tables to document relationship between country drug lists and EncounterPro
1. Add sp_add_epro_drug and sp_remove_epro_drug procedures to better automate drug imports
1. change dose-units for 'Insulin' drug formulations to 'UNITS'
1. update drug synonyms (removed duplicate which caused error in script run)
1. Update u_top_20 table with patient and pharmacy medication instructions to be displayed by default when user selects the special instructions box
1. Update common_name in c_drug_definition where NULL
1. Revised_Alphabetized generic_names 11_12_2020.xlsx
1. Copy of Kenya_RXNORM_Mismatches (002)_Updated 10_30_2020_Corrected.xlsx
1. 11_16_2020 KenyaRetentionDrugsDeletions.csv
1. 11_17_2020 KenyaRetentionDrugsUpdateEdited.xlsx (11_17_2020 KenyaRetentionDrugsAdditions.csv)
1. 11_20_2020_Insulin Package Definitions.docx
1. 11_26_2020 dose_unit_assignment_corrections accompanying document.docx
1. Feedback2_Brand_Ingredients_2020_09_27_Dev.xlsx
1. Check all brands have associated generic
1. Remove generic formulations introduced from Kenya retention drugs that were entered as brand drug formulations.
1. Add missing formulations which were available in the RXNORM full database (obsolete, suppressed) and used in Kenya.
1. Remove 'Inj-xxx' dosage_forms
1. Remove duplicate administer methods (e.g. Aranesp)
1. Standardise generic drug names to RXNORM format (eliminate most salts, correct ingredient order, etc)


## Release 7.0.3.5: Kenya drugs, app fixes (17 Oct 2020)

1. Replaced all Kenya drugs, referencing 09_18_2020 KenyaRetentionDrugsUpdate (imported into new Kenya_Drugs staging table)
1. Added injectable routes per 08_14_2020_Injectables Present and Not Present in KE_Formulary
1. Sort formulations by strength primarily rather than by alpha primarily

Commit Log:
<pre>
 Remove reference to dosage_form etc
 Syntax for drop column, wrong column name in check
 Update tallman in generic_name
 Add bulk insert for Kenya_Drugs
 Release 7.0.3.5, Mod 209
 Correct administer_method to route
 DML changes for Mod 209 version 7.0.3.5
 DDL changes Mod 209 for 7.0.3.5
 Add route
 Datawindow for routes
 Add ability to select route
 Make administration_method optional in join with package
 Object to allow selection of route in w_drug_treatment
 Add route to treatment
 Add route to description, make administration_method optional in join
 Check for valid_in according to c_Office
 Drug Packs
 Systematize Kenya Drug replacement from imported spreadsheet
 Parsing functions for formulations
 New method to populate route list
 Don't show drugs in list, even shortlists, which are not valid in the country the office is located in.
 Add option to show overlaid generic and brand lists rather than dual lists
 Add object to allow route selection popup
 do not set dispense amount ahead of dose being selected
 don't display max dose message, max doses to be reviewed later; highlight missing fields in yellow
 override text to blank if amount is 0
 The package description now includes the drug name (from the formulation description) so don't prepend the drug name
 Sort by strength, then alpha
 Revise to use v_drug_search
 Also return ingredient, and ONLY return generic formulations matching brand formulations if brand was picked
 Also return ingredient
 New view for sp_drug_search
 Provide a default so the screen can exit
 Avoid duplicate unit UNIT
</pre>

### Database Changes (Mod Level 209)

1. Added route column in p_Treatment_Item
1. Added Kenya_Drugs table and populated from spreadsheet
1. Updated c_Drug_Generic, c_Drug_Brand, c_Drug_Definition for Kenya drug changes


## Release 7.0.3.4: Drug formulation search (21 Jun 2020)

1. Replaced all packages with new packages which are parallel to formulations. The removed packages, and their related drug definitions, are in parallel archive tables for reference. Revamp of drug treatment screen to accommodate formulation-centric data flow. Drug_administrations are no longer referenced; the structures and code remain in place. Refined the formulation selection window to show only generics related to the brands chosen rather than all generics.

Commit Log:
<pre>
 Widen columns to accommodate longer IDs
 New units and conversions
 Subcut not SQ, and Strip not Film
 Cover both inhalant and inhalation, fix injecton RXNORM typo
 Add chewables
 Split out specific rxcui updates and admin methods; add new admin methods
 Widen to accommodate longer descriptions
 Partial update for 2020-06 RXNORM download. Excludes new drugs, only fixing descriptions and adding dosage forms.
 Changes for Revising Dosage Forms spread sheet
 Setup.nsi wasn't in source, add GenericFormulations, AddDosageForm, AddKenyaDrugs migration files
 Upgraded PB version (still 2017)
 Add form_rxcui column / field
 Decrease severity of error, don't want force quit
 Remove unused pretty_fraction instance variable and local
 Add form_rxcui to treatment
 Always choose drug formulation, hide any drug_administration choices
 Add titles, pass generic default to stored procedures
 Rework and revise layout to select formulations instead of drug_administrations. Add Dailymed link.
 Decrease severity of error, don't want full stop
 Substitute display_mask for pretty_fraction, add form_rxcui, add selectformulation method
 Substitute display_mask for pretty_fraction
 Require a formulation to proceed
 Add form_rxcui
 Encapsulate formulation choosing
 Add COVID-19 diagnosis
 Inconsistent RXN_Available_Strength
 Archive drug_definitions (non RXNORM non Kenya)
 Refresh RXNORM drug tables with newly migrated version including new columns
 Replace U with UNIT and CC with ML
 Reassign legacy drug_ids where new ones were created, but legacy ones should have been matched instead (due to spelling differences)
 If no generic picked, then only the generic formulationss matching the available formulations for the brand that was picked
 New functions from 202 to 208
 Utility function for parsing
 Function used in migration to extract dosage form
 Procedures added since 202
 Add form_rxcui column
 Add c_Drug_Addition to track drugs added besides RXNORM ones
 Add archive tables
 Add rxcui columns, widen rxcui to 20 chars and widen brand_name
 Even after rebuilding, there is some kind of virus in Utilities. Leaving it out of the installer, I don't really think it's needed anyway.
 Add rxcui column to Dosage_Form table
</pre>

### Database Changes (Mod Level 208)

1. Limited update for RXNORM content. Only updated existing drug names and formulation descriptions which changed from our baseline two years ago to June 2020. Noted there are 313 new brand names, 4978 new ingredients, and 3796 new formulations, but planning to add these in a future release. Of note: "Inhalant" is changed in most places to "Inhalation", and many of the plant/substance extracts are now labeled "allergenic".
1. Added archive tables c_Drug_Definition_Archive, c_Drug_Package_Archive, c_Package_Archive to hold data being superseded for future reference.
1. Widened several id columns to accommodate longer id names.
1. Replaced legacy packages with formulation-derived packages, populated dose_unit and administer_method columns according to spread sheets.

## Release 7.0.3.3: Drug formulation search (8 Feb 2020)

This is an interim release, the next release will address known issues defining a treatment once a formulation has been selected.

1. Added a new formulation-based selection capability to the application. When a Prescription Drug treatment is being selected, this comes into play with the New Treatment button. The clinician still searches for and selects the drug from within c_Drug_Definition as before, whether by Common List, text or category search etc. Once a drug has been selected, the new code checks to see if that drug is covered within c_Drug_Generic or c_Drug_Brand. Initially these two tables contain only RXNORM drugs, but work is progressing to add non-RXNORM drugs as well. If the drug_id is listed there, a list of formulations is presented, with generic formulations listed on the left and brand formulations listed on the right. These formulations correspond in this release only to RXNORM "prescribable set" SCDs and SBDs. The user selects either a generic or brand formulation, and also an administration frequency. Subsequently the code attempts to locate an existing c_Drug_Administration corresponding to the selected formulation and frequency. If one is found, that administration is selected and the code continues as before. If not, a c_Drug_Administration edit window is opened to allow the user to confirm the formulation and frequency for a new c_Drug_Administration record, and then the code continues as before.
1. The existing support for c_Package / c_Drug_Package is still in place. This is not to be confused with c_Drug_Pack and c_Drug_Pack_Formulation, which document RXNORM packs (combinations of formulations together in specific quantities, for example a monthly cycle of contraceptive).
1. Created source "interfaces" folder for scripts related to importing information from ICD10, ICD-WHO, RXNORM, and other future data import interfaces. These are used during the development stage to create data which will later be imported from the attachments folder during Mod Level changes.
1. Added "country" to address fields throughout. In particular, the country field in c_Office will be assumed to be a two-letter country code (these are listed in c_List_Item) and this country code will be compared to the list of countries in the "valid_in" column of c_Drug_Formulation and c_Drug_Pack to determine if particular formulations should be displayed in a particular country. Initially, this column is set to 'us;ke;' indicating all RXNORM drugs are valid in both U.S. and Kenya. Refinement will occur in subsequent releases.
1. Fixed bug preventing proper operation of Minimize button
1. Fixed selection of enum type preferences, e.g. New Assessment Sort
1. Added Tree type assessment search

### Database Changes (Mod Level 207)

1. Reworked the RXNORM interface to support SCD/SBD-centric thinking. Our data now reflects only those drugs which exist in a drug formulation in the prescribable RXNORM set. For combination drugs, the idea of "ingredient" changed from identifying the separate chemicals being combined to identifying the specific combinations. The generic ingredient combinations are the MIN term type in RXNORM, so our idea of ingredient now stops at MIN for combination drugs. We do not attempt to track the ingredients of MINs separately (that is still available from RXNORM of course). This change introduces the c_Drug_Formulation, c_Drug_Pack, and c_Drug_Pack_Formulation tables, and repopulates the c_Drug_Brand, c_Drug_Generic, and c_Drug_Generic_Ingredient tables. c_Drug_Brand_Ingredient became a view. The drugs which had previously been added to c_Drug_Definition corresponding to generic chemicals, but not available in any prescribable formulation, have been removed.
1. Provided consistent TallMan drug spellings per both "FDA and ISMP Lists of Look-Alike Drug Names with Recommended Tall Man Letters" and specific points from "ISMP Guidelines for Safe Electronic Communication of Medication Information". The tall man spellings are contained in c_Drug_Tall_Man, and the database functions fn_needs_tallman, fn_tallman, fn_strength, and fn_strength_sort were added to implement the recommendations. This adds some tall man synonyms which are missing from RXNORM. Note that c_Drug_Tall_Man uses a case-sensitive character set SQL_Latin1_General_CP1_CS (see fn_tallman for example SQL query handling).
1. Added is_generic column to c_Drug_Definition. The existing strategy of assuming the drug was generic if the common_name matched the generic_name became unwieldy with the introduction of Tall Man and the need for different character sets.
1. Added c_Synonym table and initially populated with "drug_ingredient" terms which, if used in a terminology search, should be substitutable for one another. Search code does not yet check this table, and it is anticipated many more synonyms will need to be identified.
1. Added c_EPC and c_Drug_EPC tables to provide reference information on the FDA Established Pharmacologic Class. Pharmacologic classes have been used as the basis for existing treatment groups in EncounterPro, for example "beta-2 adrenergic agonist". There is currently no application usage of these tables.
1. Data to support Tree assessment search 
1. Added 4 R69-R99 assessment categories

## Release 7.0.3.2: Rejigger Assessments pick (3 June 2019)

1. Move Search by Description and ICD Code to bottom of assessments pick window
1. Redo assessment search by list to work within the same page, and respect specialty / assessment type
1. Withhold Prescription Drugs button if not user.certified (Can prescribe)
1. Refactor RTF scripting to use lineCount instead of getText().count, save 60% on performance
1. Disable I'll Be Back and Finished on the RTF window until the script is finished, to avoid crashing
1. Clear menu caches at user logon to avoid next user getting previous one's menus
1. Change Tab Order and reduce size of Prefix box in patient data window

### Database Changes (Mod Level 206)

1. Add common assessments by specialty from http://icdcodelookup.com (thanks!)
1. Add other assessments with same icd code as existing common assessments, to the list
1. Update the shortlist assessment descriptions to match the up-to-date assessment descriptions (where they differ)
1. Added RPERI assessments wherever we have OBP and no matching RPERI, and vice versa
1. Updated some assessment category descriptions and added some; Synced assessments with new ones via icd_code

## Release 7.0.3.1: Bug fixes (12 May 2019)

1. Re-import dynamically instantiated u_param and u_component objects
1. Reference original ICD10-CM description for billing (255 char)
1. Add assessment search by list for evaluation 

### Database Changes (Mod Level 205)

1. Correct sp_assessment_search to show all ALLERGY assessments
1. Reference original ICD10-CM description for billing (255 char)
1. Increase log message width to 1000
1. Correct ICD2019 mismatch in c_Assessment_Definition
1. Revisions from 2019-04-27 New assessments Revisions.ods
1. Remove char(160) (&nbsp;) characters copy/pasted from web page into Excel, from assessment ICD codes and descriptions
1. Set 'Assessments ICD' in c_Database_System to 'ICD10-CM' (was 'Rwanda')

## Release 7.0.3: Reorganization of libraries, correction of ICD data (23 Mar 2019)

Internal reorganization for future maintainability and workability with PB 2017

### Database Changes (Mod Level 204)

1. Added fda_generic_available and available_strengths columns to c_drug_definition

1. Added the following tables (not yet populated) conforming to the SNOMED-CT inclusive information model proposed in 2015.
* p_Propensity
* p_Adverse_Reaction
* c_Adverse_Reaction_Drug_Class
* c_Adverse_Reaction_Drug
* p_Adverse_Sensitivity_Test
* c_Allergen
* c_Allergen_Drug_Class
* c_Allergen_Drug

1. Update for ICD10-2009 changes. Large amount of editing on assessments according to ICD10 diagnoses.

1. Other minor fixes, selected log messages follow.

<pre>
Improve installer workflow re: mod level files
Re-entrancy, and target Kenya rather than Rwanda
Need Dx in the source column for new assessments
Remove premature c_Assessment_Construction
Move pre-construction doc
Completed ICD changes for now
Push the completed reorganized PBLs to the server
Eliminate write-once-read-never globals
Refactor some globals into app instance vars
Smoother shutdown from context window
Add u_msscript to w_main to substitute for removed w_image_objects
Move events referencing dependent objects to w_observation_base
Move unused objects to unused.pbl #1
Add RxNav link on drug properties page
Call refresh() in initialize() for user edit window (failing to initialize)
Modify for compatibility of non-MDY datetime format strings when saving to SQL Server
</pre>

## Release 7.0.2.1: i18n (7 Sept 2018)

The main thrust of this release was hiding the Americanisms, for example SSN and Zip code, in the new patient entry/edit screens. At the same time flexibility was incorporated to allow these screens to be configured for various situations, including use within the U.S., regarding ID documents and locality designations.

In addition, behind the scenes the beginnings of RXNORM incorporation are occurring.

### Database Changes (Mod Level 203)

1. A new table c_List_Item was added and populated. This contains the added lists for Countries, Id Document types, and Locality types.

1. A new table p_Patient_List_Item was added to record the country, id document type and number, and locality entries for each patient. The address_1 column in p_Patient was also widened to 80 characters.

1. A default was added to the o_Service table to automatically populate the id column with the default newid().

1. New tables c_Drug_Brand, c_Drug_Brand_Ingredient, c_Drug_Generic, and c_Drug_Generic_Ingredient were added to record the RXNORM names and concept identifiers for each drug in the RXNORM prescribable database. These will be used to match with drugs currently in c_Drug_Definition. In this release, the c_Drug_Definition generic names were updated to match the RXNORM names, making use of the Tall Man synonyms where available. More than 3,400 brand name drugs and more than 7,600 generic drugs were added into c_Drug_Definition (those which did not match existing brand or generic names). These can be identified by their drug_id, which starts with "RXNB" or "RXNG". RXNORM also contains information on U.S. controlled substance drugs, so the controlled substance flag in c_Drug_Definition was updated for the current Class II and Class III drugs.

1. New tables c_Drug_Interaction and c_Drug_Interaction_Class were added to record the drugs involved in interactions as prescribed by the U.S. Office of the National Coordinator for Health Information Technology (ONC). These reflect the high priority and non-interruptive tables from https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3422823/ and  https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3628052/ . They are not yet operational within the application.

1. Assessment categories were changed to reflect the major divisions within the ICD10 Z series. These categories were assigned within the c_Assessment_Definition table by referencing the first three digits of the associated ICD10 code. Assessment types were reassigned as necessary to reflect the categories.

1. The ICD10-2019 table was imported, which is effective October 2018. Resultant changes to the application data will occur in a subsequent release.


### Application Changes

1. The existing html Help files were compiled into a Windows chm Help file. Application help buttons were redirected to open this file rather than the defunct website.

1. Configuration lines were added under "Content - Tables and Picklists" for Countries, ID document types, and Locality types. A new screen is used to select the items from these lists which are to be active within the application. 

1. The New Patient and Patient Data screens were revised to reflect the Country, ID document type, and Locality type configurations. Validation was added to make several of the fields mandatory for the entry person. The permissions to edit name, birthdate and sex (after the initial new patient entry) are now restricted to the super user to prevent entry personnel re-using existing patient records instead of creating new ones.

1. The Patient search widget was revised to accommodate the new document types within the search criteria.


Here are selected messages from the commit log (reverse chronological order).

<pre>
Upload PBL with wsclient 170 PBX
Add help file (CHM) index
New version & mod level
Make it re-entrant, remove excess AANEW categories
Correct using Suppress = 'N' / 'O'
Rerun Drug table initialization with suppress = 'N'
Re-add PBDOM 170 version, avoid initialization error in w_main when upgrade has succeeded
Add project for upgradescript utility
Upload XML PBL containing PBDOM170.pbx objects
Version change for release 7.0.2.0 Mod level 203
Fix Load Schema so it can report the filename in the message
Schema changes for Mod Level 203
DML changes for Mod Level 203
Now setting is_single_ingredient to 0 not null
Procedure needed for RxNorm initial table population
Convenience procedure for checking assessment usage
Remove dbmaint and server from the workspace, not currently active projects
Make list_item_id optional, not currently used in application
Limit of 6 localities when creating new ones, too.
Import ICD10-2019 codes table
Restrict editing of name, birthdate, and sex in this window to Super User.
Eliminate list_item_id; list_item must be unique so can serve as the key
Correct previous release with missing permission
Revise search to support internationalized id document searching
New table to support internationalized id documents and localities
Remove unused id column from c_Patient_Progress for efficiency
Use new standardized method sp_get_char_key for new key generation
Add parameters for international id document search support
Rearrange window and add fields to support international usage, retaining USA usage by specifying the gnv_app.locale variable.
Move the null check into modify_property, extract common function for use with both w_edit_patient and w_patient_data
New glue functions for w_patient_data list_elements
Use sort_sequence to determine the order list items are displayed, limit selection to 6 for Locality, use list_element rather than list_element_id
Refactoring, remove duplicate f_set_screen, support global removal
Separate concerns by extracting login screen action to f_login, this is now only to set the room to the viewed_room
Eliminate shutting down and secure_computer globals (substitute local lookups)
Add nodes to content tree to edit localities, countries, and id documents
Working version of list selectors for countries, localities, and id documents
Substitute f_logon and specific applicable code for f_set_screen
Revise versioning and copyright
Replace a couple of globals with passed parameters, fix up logout/close behaviour
Fix up the version referencing, remove hard quits from f_check_version, update help handling to use new chm file
Several fixes to remove embedded Microsoft urn's which aren't available, and make the help folder be the index.html rather than blank.
Rename Undecided and AA- Undecided to xArchived
Rework Help source files to remove references to version 5 and older v2-v4 documentation
Fixed top level Help ... one misplaced file and one duplicate.
Display offline chm file rather than defunct website
Add installation of chm Help file
Compiled HTML help into chm file
Improve generation of char keys with sp_get_char_key. Fix u_tab_manager refreshing prior to initialization. Move string length monitoring from other event to modified. Remove unused old window w_insurance_types_edit.
Eliminate old unused functions for generating keys
Remove old unused incorrect w_report_definition
Add line number updater utility
Correct the line numbers in log messages
Remove unused duplicate of w_edit_patient
</pre>

## Release 7.0.1.0: ICD10  (3 Aug 2018)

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