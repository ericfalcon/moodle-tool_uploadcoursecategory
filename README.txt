moodle-tool_uploadcoursecategory
================================

A Moodle admin tool for uploading course categories from a CSV file,
in much the same way that admin/tool/uploaduser works for users.
It can add, update, rename and delete categories, and lets you
override or complete the file with default values.

Maintained fork
===============

This is the maintained continuation of the original plugin by
Piers Harding (https://github.com/piersharding/moodle-tool_uploadcoursecategory).
The original repository was archived by its owner on 18 March 2026 and
is now read-only. This fork adds support for Moodle 5.x and IOMAD;
please report issues and send pull requests here.

Supported versions: Moodle and IOMAD 4.0 to 5.3
(tested on IOMAD 5.1 and Moodle 5.3).

Releases: https://github.com/ericfalcon/moodle-tool_uploadcoursecategory/releases
Issues:   https://github.com/ericfalcon/moodle-tool_uploadcoursecategory/issues

Installation
============

From the Moodle web interface (recommended):
1. Download tool_uploadcoursecategory_<version>.zip from the releases page.
2. Go to Site administration > Plugins > Install plugins.
3. Upload the ZIP file, then follow the steps to upgrade the database.

Manually:
Unzip the release file. It contains a directory called uploadcoursecategory.
Move it into place:
- Moodle 5.1 and later: <Moodle dirroot>/public/admin/tool/uploadcoursecategory
- Moodle 4.x and 5.0:   <Moodle dirroot>/admin/tool/uploadcoursecategory
Then log in as admin to run the upgrade.

With git (Moodle 5.1 and later; use admin/tool for 4.x and 5.0):
cd <Moodle dirroot>/public/admin/tool
git clone https://github.com/ericfalcon/moodle-tool_uploadcoursecategory.git uploadcoursecategory

Be careful about leaving the .git directory in your live environment.

The tool is then available under Site administration > Courses >
Upload course categories.

Releases are built by GitHub Actions: changing $plugin->version and
$plugin->release in version.php on master (with release notes in
release-notes/v<release>.md) publishes a new release with its ZIP.

CSV File format
===============

Possible column names are:
'name', 'description', 'idnumber', 'theme', 'visible',
deleted,     // 1 means delete course
oldname      // for renaming

An example file for additions is:
name,idnumber,description
EveryThing,EveryThing,EveryThing
EveryThing/Board_of_Trustees,Board_of_Trustees,Board_of_Trustees
EveryThing /Teachers,Teachers,Teachers
EveryThing/Teachers/TeachingStaff,TeachingStaff,TeachingStaff
EveryThing/Teachers/NonTeachingStaff,NonTeachingStaff,NonTeachingStaff

Example delete is:
name,deleted
EveryThing,1

Be extremely careful with deletion - it deletes everything including any courses under the categories!!!!

Category names
==============
For category you must supply the category name as it is in Moodle and this
field is case sensitive.  If Sub Categories are involved then the full
category hierarchy needs to be specified as a '/' delimited string eg:
'Miscellaneous / Sub Cat / Sub Sub Cat'.



This was originally inspired by a need for a complementary function for
uploading courses (as for users) for the NZ MLE tools for Identity and
Access Management (synchronising users with the School SMS).


Copyright (C) Piers Harding 2012 and beyond, All rights reserved

moodle-tool_uploadcoursecategory free software; you can redistribute it and/or
modify it under the terms of the GNU Lesser General Public
License as published by the Free Software Foundation; either
version 2 of the License, or (at your option) any later version.

This library is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU
Lesser General Public License for more details.
