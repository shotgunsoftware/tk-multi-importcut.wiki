> [!IMPORTANT]
> **Outdated information**
> As of 2025, we are no longer using this wiki page to store release notes of the components.
> Instead, we now ship our version with Github releases.
>
> Please go to the [release page](https://github.com/shotgunsoftware/tk-multi-importcut/releases) of this repository for up-to-date information.
>
> This page is only kept for historical purposes.

---

Welcome to the release notes for this App. Below you will find an overview of all the changes we did for each release. We try to be as detailed as possible and include all bugs we have fixed, features we have added and things that may have changed. If you have questions about a particular release, don't hesitate to contact our support team!

# v2.5.1
**2025-Feb-6**

Removed Python 2 code.

# v2.5.0
**2024-Mar-26**

Rebranding component for Flow Production Tracking


# v2.4.3
**2023-Nov-21**

Fixes columnSpan for modern PySide2.

# v2.4.2
**2022-Mar-28**

ShotGrid branding updates.

# v2.4.1
**2021-Dec-1**

Replacing shotgunsoftware urls with Autodesk Knowledge Network and ShotGrid Developer Documentation pages.

# v2.4.0
**2021-Jun-4**

Rebranded to ShotGrid.

# v2.3.1
**2020-Oct-14**

Fixes an issue with file paths in Python 3.

# v2.3.0
**2020-Sep-27**

Python 3 compatibility

# v2.2.6
**2017-Oct-02**
Special build for Harwood 3D (or shows which need a Version creation workflow).

Enables missing Version creation.

# v2.2.5
**2017-Jan-23**

Fixed incompatibility w/tk-framework-editorial v2+

*Details:*

Fixed incompatibility w/tk-framework-editorial v2+


# v2.2.4
**2017-Jan-12**

Support drop frame in relative and absolute offset settings. Requires new version of the Editorial framework.

*Details:*

Ensures the offset settings inherit the drop frame setting of the current edit if there is one.


# v2.2.3
**2016-Nov-04**

Removed Japanese unicode EDL example file.

*Details:*

Removed Japanese unicode EDL example file.


# v2.2.2
**2016-Oct-07**

Updated Desktop icon

*Details:*

Updated Desktop icon, both .png and .svg


# v2.2.1pi
**2016-Sep-07**

First release of client JauntVR-specific fork of Import Cut

*Details:*

First release of client JauntVR-specific fork of Import Cut


# v2.2.1
**2016-Aug-17**

UI polish and better error reporting

*Details:*

* Fixed search widgets in the UI which were sometimes misaligned until some text was typed.
* Improved error messages for some EDL parsing errors, in particular, when an EDL file can't be read because of an invalid frame rate, the error message mentions that the frame rate can be changed in Import Cut settings.


# v2.2.0
**2016-Aug-08**

General unicode support

*Details:*

Unicode is now generally supported across the app:
* EDL files can contain unicode characters.
* Shotgun Entity names or values can contain unicode characters.

Please note that uploading to Shotgun files with unicode characters in their file names is not yet supported.

# v2.1.5
**2016-Jul-28**

New features for Siggraph

*Details:*

New features for Siggraph


# v2.1.3
**2016-Jul-20**

Local variable ?sg_batch_data_update? referenced before assigment

*Details:*

Fixed bug with Smart Field batch update (Local variable ?sg_batch_data_update? referenced before assigment)


# v2.1.2
**2016-Jul-11**

No required app restart on settings changes

*Details:*

* A restart is not required anymore when changing settings.
* Only a few settings now require reloading data if really needed.

# v2.1.1
**2016-Jul-11**

Fixed a bug preventing the selected Entity name to be displayed in the summary view

*Details:*

* This is a pre-release for early QA


# v2.0.3
**2016-Jul-11**

Fixed a bug preventing the selected Entity name to be displayed in the summary view

# v2.1.0
**2016-Jul-08**

No required app restart on settings changes

*Details:*

* This is a pre-release for early QA
* A restart is not required anymore when changing settings.
* Only a few settings now require reloading data if really needed.

# v2.0.2
**2016-Jul-08**

Improved submit dialog styling in RV

*Details:*

Improved submit dialog styling in RV


# v2.0.1
**2016-Jul-08**

Submit dialog UI and minor updates

*Details:*

* Restored styling for the submit dialog UI to what it used to be.
* Minor code polish.


# v2.0.0
**2016-Jul-07**

Bug fixes, better smart fields handling, improved UI when launched from RV, and other improvements.

*Details:*

* Omitted Shots are not included in the "Total" summary anymore.
* Cut Revision Number is now incremented Per-Link and Per-Cut. Before it was incremented Per-Link, regardless of the Cut name.
* Fixed a race condition when computing summary totals for heavy EDLs.
* Fixed a bug when computing new values if "Head In" was not set on an Omitted Shot.
* Fixed multiple bugs when modifying the Shot name of an edit entry in the summary view, leading to rogue entries being added to the summary.
* Fixed a bug making "New" Shots incorrectly appear as "New in Cut".
* When using smart fields, Shot Smart Head Duration is now correctly set.
* When not using smart fields, Shot Working Duration is now correctly updated.
* Fixed a bug for Cuts with an empty status preventing the Cut selection screen to be displayed.
* Fixed a crash if no Logs/Shotgun folder was available on the file system.
* "View in Shotgun" now redirects the user to Media Center pages.
* "Archived" Projects are now filtered out in selection screens.
* Improved styling when the app is launched from RV.
* Some minor UI styling updates.
* Fixed some widget misalignments when trying to display long descriptions.
* The app now requires the tk-framework-qtwidgets framework.

# v1.8.2
**2016-Jun-15**

Fix for Version name

*Details:*

* Fixed a regression introduced in v1.8 preventing Version names retrieved from EDL edits to be displayed.
* Fix for long Version names causing cut summary cards to be misaligned.


# v1.8.1
**2016-Jun-10**

Fixes for Shot names editing

*Details:*

* Shot names are not editable if the entry is linked to a Version, either through its CutItem or edit entry.
* When editing shot names, linked Version is correctly updated, which wasn't the case before.
* Added a "Shot name is not editable" tooltip when the shot name is not editable.

# v1.8.0
**2016-Jun-08**

Version Link Top Priority for Shot Matching and EDLs with no notes

*Details:*

* If a Version is retrieved for an edit, and this Version is linked to a Shot, this Shot is used, even if a Shot name is extracted from a locator, a comment, etc... 
* EDLs with no notes at all are now accepted.
* Some minor UI polish

# v1.7.2
**2016-Jun-06**

Fixes and improvements

*Details:*

* The settings dialog is now modal.
* Fixed a bug preventing cut differences UI to be shown.
* Fixed a bug preventing correct values to be computed for repeated Shots.
* Differences with Shot values are now displayed for "New In Cut" entries.
* Changed "Update Shot Fields" text label to "Update Cut Fields on Shots" in import dialog.

# v1.7.1
**2016-Jun-02**

Better Settings validation, visual polish

*Details:*

Better Settings validation, visual polish


# v1.7.0
**2016-May-23**

Polish and fixes for Cuts 2016 release

*Details:*

Polish and fixes for Cuts 2016 release


# v1.6.9
**2016-May-13**

Updates for Cut 2016

*Details:*

Updates for Cut 2016


# v1.6.5
**2016-Apr-27**

Update Shot head in / tail out values on import

*Details:*

Ensure Shot head in / tail out values are updated when importing a cut item



# v1.5.1.pi
Frame rate forced to integer.


# v1.5.0.pi
Ability to specify frame rate from the command line and fixes

**Details**
* This is a release for the Premiere integration done by the Pipeline team
* Added a processor ready signal to get rid of race conditions
* Added explicit frame rate argument to process 60 fps EDL
* Allow to move to an explicit step and not have previous steps achievement scroll back the UI


# v1.4.0.pi
Ability to specify an EDL file and a target SG entity from the command line

**Details**
* This is a release for the Premiere integration done by the Pipeline team
* It is now possible to run : `./tank cut_import_dev_with_args path/to/edl/file/file.edl '{"code" : "109", "id" : 30, "type" : "Sequence"}'`

# v1.3.0
Cut centric shots retrieval

**Details**
* List of shots are now retrieved from the chosen Cut and edit entries, instead of being retrieved from the entity chosen to link the new cut to.
* It is now possible to use entity types which can't be linked (e.g. Phase ) to Shots.

# v1.2.0
Better handling of repeated shots.

**Details**
* Added repeated shots in a cut are now reported as "New in Cut", instead of "New shots" as before.
* Fixed counts reporting and reports so new, omitted, reinstated shots are only counted once, even if there is some repeated shots.
* Only consider a shot as omitted if all the entries for this shot are omitted. 

# v1.1.1
Entity type cards are now sorted by name

# v1.1.0
Screens skipping and small fixes

*Details*
* Various screens are now skipped if it does make sense to ask the user for a selection.
    * When importing at the project level, project selection is skipped, as only the current project can be used.
    * When only one type of entity can be linked to Cuts (e.g. only Sequences), the entity type selection screen is skipped.
* Fixed a bug when retrieving a Project status not set in Shotgun.
* Changed the logic to retrieve link fields on Shots accepting the target entity type : if a sg_<entity type> field exists ( e.g. sg_reel ) and accepts the target entity type, it will be preferred to any other field accepting the target entity type. 
* When Project is a valid target entity type, the current project thumbnail is downloaded and used as icon in the entity types selection screen for the Project card.

# v1.0.2
Display nice names for custom entities

# v1.0.1
Ability to attach a cut to different entity types.

*Details*
* These is a new `cut_link_field` setting, allowing to specify which Cut field should be used to retrieve Cuts linked to a particular entity, default sg_sequence. If the field does not exist, it will be created by the app, and will accept only Sequence. It's up to the user to add other valid entities to this field. 
* The second screen is based on valid entity types associated with the `cut_link_field`.
* The app tries to be smart, and automatically retrieve the right field on Shots accepting the chosen entity type.

# v0.12.1
Fixed default values for `timecode_frame_mapping`

# v0.12.0
New `timecode_frame_mapping` setting

*Details*
* A new `timecode_frame_mapping` setting is now available, allowing to specify a timecode and a corresponding frame, e.g. :
```
    timecode_frame_mapping:
        timecode: "01:00:00:00"
        frame: 1001
```
* If the timecode value is empty ( "" ) or "automatic", the `frame` value is used as a default head in, and the cut in timecode will be mapped to `default head in + default head in duration`.
* If the timecode value is a timecode, the cut in value on first import will be computed with : `timecode cut in - timecode + frame`
* The `default_head_in` value is not used anymore and will be deprecated.
* To get absolute frame numbers computed from timecodes, use the following setting :
```
    timecode_frame_mapping:
        timecode: "00:00:00:00"
        frame: 0
```

# v0.11.0
Ability to not update shots and fix for 2fa.

*Details:*
* There is a new checkbox in submit dialog, allowing to choose to update shots or not. Needed new shots are always created regardless of this checkbox value.
* User choice to update or not shots is saved in user settings on submit and restored for next imports.
* Fixed a problem preventing the app to be used with the new 2fa system.

# v0.10.0
Repeated Shots

*Details:*
* Now repeated shots are properly handled : a single shot / version is used for all edits pointing to the same shot, cut in and out points are relative to the earliest edit.
* Fixed renaming shots so repeated shots are correctly detected and handled.
* Fixed new / omit / reinstated status set on the shot when multiple edits point to the same shot.
* Moved as much styling as possible in the style sheet.

# v0.9.1
**2015-Sep-01**

Fixes for running the app from Shotgun

*Details:*

Fixed logging.handlers import problem
Disabled log_xxxx calls when run from tk-shotgun ( and tk-desktop )


# v0.9.0
Polish and shot name editing.

*Details*

* Adjusted some font sizes and labels alignment.
* Shot name are now not editable if the cut entry is already linked to a Version.
* Some pencil icons are shown on mouse over to highlight if a shot name is editable or not. 
* Tooltip for cut difference cards is now only on thumbnails instead of the whole card.

# v0.8.0
UI polish and styling from external style sheet

# v0.7.0
Added ability to edit shot names

# v0.6.0
Ability to hide non vfx shots

# v0.5.0
New shot matching from comments and no more magic shot matching from versions.

# v0.4.1
Create Cuts needed statuses

# v0.4.0
"Only Repeated" cut differences view radio button changed to a check box

# v0.3.0
Ability to search sequences, fixes and polishes

**Details**

* Added the ability to search for sequences by name in the sequences view.
* Improved next view switching by showing the page only after entities are retrieved from Shotgun.
* Removed "flashes" when hiding / showing subsets of cards in all pages.
* Fixed "Total" selector button weird size in cut summary view.

# v0.2.1
Follow cut order when reporting changes and fixes

# v0.2.0
Ability to compare cut changes to an arbitrary previous cut.

**Details**

* Added a cuts list page, showing previous cuts linked to the chosen sequence.
* Added the ability to search for a particular cut name.
* Added the ability to sort cuts by creation time, name or status.

# v0.1.0
Workaround for a Shotgun API problem

**Details**

* When using two levels of redirection in a find request, if the linked entity used for the first level of redirection is empty, a CRUD error is issued by SG. 
* For example, "sg_version.Version.entity.Shot.code" on a cut item will raise such an error if no version is linked to any of the cut item found by the requests.
* The request is now done in two passes, with an additional pass to reconciliate the data found.

# v0.0.12
Quick bug fix.

**Details**

* Shots which didn't have a version and were omitted in an EDL were causing import crashes.

# v0.0.11
Cut difference cards polish

# v0.0.10
New success screen, better cut diff cards and reverted trimmed / expended logic

**Details**
* There is now a "Jump to Shotgun" on the success screen, closing down the app and opening up the imported cut page in Shotgun.
* The cut changes trimmed / expended logic is reverted and is now based on the media values rather than the handles durations, as it used to be.
* Fixed cut changes values when the head in or tail out is changed on the shot.
* Cut in and cut out values are now perfectly centred on the "cut" cell boundaries.
* Made the head / cut / tail row smaller than the two other cut difference rows.
* Made the cut difference values display slightly bigger.

# v0.0.9
New settings, smart fields, new way to handle head in changes and fixes

**Details**
* Head in changes are now only affecting the head handle duration, and not offsetting everything like it used to do.
* Added `omit_statuses` setting, allowing to specify which statuses should be implied that a Shot is omitted and should be reinstated.
* Added `reinstate_status` setting, used when reinstating Shots.
* Added `use_smart_fields` setting, allowing to use smart or regular cut fields on Shots. 
* Fixed broken url in created note.
* Fixed missing version for omitted shots, and import crashes resulting from it.
* Fixed display order of omitted shots : they are now displayed before the shot taking their cut order.
* Strike through style for omitted shots cut order display.
* Cut order, head in, cut in, cut out and tail out values are now updated on shots.
  * Earliest cut order, earliest cut in, latest cut out are used if a shot is repeated. 

# v0.0.8
Fixed lower / upper case problems with shot and version names.

# v0.0.7
Reports, case insensitive matches and fixes

**Details**
* Fixed a crash when the user can't be found when importing a cut.
* Fixed problems when trying to do case insensitive matchs for shots and versions.
* Some minor UI fixes and improvements.
* Changed summary report layout, following email specs.
* Clicking on the "Email Summary" button now opens up a "mailto:" url, with a prepared body.  

# v0.0.6
Thumbnails, progress bar and UI fixes

**Details**
There is no a basic progress bar which shows up when importing a cut.  
Cut cards can now retrieve thumbnails from versions or shots.  
Default icons are darker.  
Some minor UI fixes

# v0.0.5
Version from clip names and icons.

**Details**

Shotgun version names are now retrieved from clip names.  
Shotgun shots are retrieved from versions, if not available as locators.  
Shotgun Sequence and Shot default thumbnail icons are now used.  

# v0.0.4
Fixed tail duration problems, first iteration on adding a note.

# v0.0.3
Changed sequence selection, capitalized Shotgun fields creation.

# v0.0.2
Second version for very early tests, all basic features should be there.

# v0.0.1
First version for very early tests











































