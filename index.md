## Welcome to my site for Moneydance Extensions and Scripts

_Author: Stuart Beesley - StuWareSoftSystems_

_NOTE: I AM JUST A USER - I HAVE NO COMMERCIAL AFFILIATION WITH MONEYDANCE_

**DISCLAIMER**: ALWAYS BACKUP YOUR DATA BEFORE MAKING ANY CHANGES - I cannot accept any responsibility from the use of my code

New here? See [How to install](#how-to-install) at the bottom of this page.

***

<a id="latestupdates"></a>

### Getting updates

Check Moneydance's Extensions > Manage Extensions menu first for updates.

New versions are released in three steps:
1. Latest - here on this site (unsigned) - always the newest
2. Preview - on Infinite Kind's preview site (signed) - may be a little older
3. Official - in Moneydance: Extensions > Manage Extensions (signed) - may be older still

- <a href="https://github.com/yogi1967/MoneydancePythonScripts/tree/master/dist">All latest zips (unsigned)</a> - includes extensions not explicitly listed on this page

***

### Extensions

#### Toolbox
View Moneydance settings, diagnostics, fix issues, change settings and much more...<br>
NOTE: Toolbox has the ability to update your dataset/settings in Update and Advanced mode(s). In the default Basic mode it's READONLY and VERY useful!<br>
NOTE: Also installs two new Extensions Menu options:
  - Move Investment Transactions: Allows you to move the txns you have selected in the visible Investment Register.
  - Zap md+/ofx/qif (default) memo fields: Will search for and zap memo fields on downloaded txns when memo matches the downloaded data.

<a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/source/toolbox/toolbox_readme.txt">(View the Toolbox HELPFILE)</a><br>
Needs Moneydance 2021.1 (build 3056) or later.
- Latest version (unsigned): <a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/dist/toolbox.zip">download zip</a>
- Preview version (signed by Infinite Kind, may be older): <a href="https://infinitekind.com/app/md/extensions/preview/toolbox.mxt">download</a>
- Official version (signed, may be older): Moneydance menu: Extensions > Manage Extensions (<a href="https://infinitekind.com/app/md/extensions/toolbox.mxt">direct download</a>)

#### Custom Balances (Net Account Balances)
Puts a small 'widget' on the Summary Page (Home Page). Displays the total of selected account balances. Multi-row, display currency, and you can select Accounts/Categories/Securities per row.<br>
<a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/source/net_account_balances/net_account_balances_readme.txt">(View the Custom Balances HELPFILE)</a><br>
Needs Moneydance 2024.1 (build 5100) or later.
- Latest version (unsigned): <a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/dist/net_account_balances.zip">download zip</a>
- Preview version (signed by Infinite Kind, may be older): <a href="https://infinitekind.com/app/md/extensions/preview/net_account_balances.mxt">download</a>
- Official version (signed, may be older): Moneydance menu: Extensions > Manage Extensions (<a href="https://infinitekind.com/app/md/extensions/net_account_balances.mxt">direct download</a>)

#### Context Menu Tools
Adds extra right-click (context menu) options. Pure Kotlin extension - source is on the Infinite Kind open source site (see [Source code](#source-code) below).<br>
Needs Moneydance 2024.4 (build 5253) or later.
  - Show Share Balance; Show Value of Selected Transactions
  - Duplicate Transactions (same date, new date, adjust dates, or one month on)
  - Copy / Paste Splits; Apply Splits Template; Rebalance Splits
  - Update a Reminder's value, or update it from a selected transaction
  - Edit Originating Reminder; Edit Reminder One-off Instances (needs build 5512)
  - Zap/Clean Memo; Edit Date Entered
  - Show Other Side: Select Split; Jump to Date in Register
  - Show Raw Details; Copy Raw Details to Clipboard

- Latest version (unsigned): <a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/dist/contextmenutools.zip">download zip</a>
- Preview version (signed by Infinite Kind, may be older): <a href="https://infinitekind.com/app/md/extensions/preview/contextmenutools.mxt">download</a>
- Official version (signed, may be older): Moneydance menu: Extensions > Manage Extensions (<a href="https://infinitekind.com/app/md/extensions/contextmenutools.mxt">direct download</a>)

#### Extract Data
Extract various data to screen or CSV (also auto-extract mode). Includes:
  - StockGlance2020: Securities/stocks, total by security across investment accounts;
  - Reminders; Account register transactions (attachments optional);
  - Investment transactions (attachments optional); Security Balances; Currency price history; Category Info;
  - Decrypt / extract raw 'Trunk' file; Extract raw data as JSON file; All attachments;

Needs Moneydance 2021.1 (build 3056) or later.
- Latest version (unsigned): <a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/dist/extract_data.zip">download zip</a>
- Preview version (signed by Infinite Kind, may be older): <a href="https://infinitekind.com/app/md/extensions/preview/extract_data.mxt">download</a>
- Official version (signed, may be older): Moneydance menu: Extensions > Manage Extensions (<a href="https://infinitekind.com/app/md/extensions/extract_data.mxt">direct download</a>)

#### List Future Reminders
Lists your future dated reminders to screen, and allows you to select how far forward to look.<br>
Needs Moneydance 2021.1 (build 3056) or later.
- Latest version (unsigned): <a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/dist/list_future_reminders.zip">download zip</a>
- Preview version (signed by Infinite Kind, may be older): <a href="https://infinitekind.com/app/md/extensions/preview/list_future_reminders.mxt">download</a>
- Official version (signed, may be older): Moneydance menu: Extensions > Manage Extensions (<a href="https://infinitekind.com/app/md/extensions/list_future_reminders.mxt">direct download</a>)

#### Security Performance Graph
Graphs selected securities, calculating relative price performance as a percentage. Popup table and other useful info too.<br>
<a href="security_performance_graph.pdf">(View the Security Performance Graph user guide - PDF)</a><br>
Needs Moneydance 2021.1 (build 3069) or later.
- Latest version (unsigned): <a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/dist/security_performance_graph.zip">download zip</a>
- Preview version (signed by Infinite Kind, may be older): <a href="https://infinitekind.com/app/md/extensions/preview/security_performance_graph.mxt">download</a>
- Official version (signed, may be older): Moneydance menu: Extensions > Manage Extensions (<a href="https://infinitekind.com/app/md/extensions/security_performance_graph.mxt">direct download</a>)

***

### Other useful ad-hoc scripts (*.py format only) - Very latest code versions
<a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/dist/useful_scripts.zip"><strong>Useful_Scripts</strong>: A zip collection of ad-hoc scripts that can be run individually. Including:</a>
  - calculate_moneydance_objs_and_datasetsize.py: Analyse your Moneydance dataset, report on objects, internal file size(s), and list other known datasets...
  - extract_all_attachments.py: extract all your attachments out of Moneydance to a folder of your choice
  - orphan_attachments.py: scans your attachments and detects if any are orphaned (and other related errors)
  - demo_account_currency_rates.py: demo script for beginner coders with some simple Moneydance API calls etc
  - demo_calling_import_functions.py: demo script to show how to call deep API importFile() method and bypass UI popups (for headless running)
  - ofx_create_new_usaa_bank_custom_profile.py: script that creates a new custom USAA bank logon profile so that it can connect within Moneydance (also built into Toolbox)
  - ofx_populate_multiple_userids.py: script that allows you to modify a working OFX profile and populate with multiple UserIDs (also built into Toolbox)
  - import_categories.py: script that allows you to import from a CSV file to create new Categories

***

### Links to all developers' extensions hosted by Moneydance at InfiniteKind
- <a href="https://infinitekind.com/app/md/extensions/">Directory of all extensions hosted at InfiniteKind (these appear in the Extensions/Manage Extensions... menu)</a>
- <a href="https://infinitekind.com/app/md/extensions/preview/">Directory of all PREVIEW extensions hosted at InfiniteKind (these are preview versions)</a>

***

### How to install

Click a link above to download a ZIP file. The ZIP file contains the Extension (and Script version where available) for you to choose from....
- Extensions have a file extension of *.mxt
- Scripts have a file extension of *.py

**To install/run Extensions:**

1) Launch Moneydance

2) Double-click the .mxt file (this may not work if you do not have .mxt extensions associated with Moneydance)
  - or drag and drop the .mxt file onto the Moneydance left side bar;
  - or Extensions, Manage Extensions, add from file to install.
  - or Menu>Extensions>add from file>choose \<extension_name\>.mxt file, then click open/install;
  - (**Note: The .mxt file must not be renamed.** Sometimes downloading/unzipping adds a number to the end of the filename - example: it must be named extensionid.mxt NOT extensionid_2.mxt)

3) Accept any warning(s) that the extension is unsigned (this simply means that Moneydance have not signed / verified my extension). Click Install Extension.

4) Once its installed, restart Moneydance.

5) From now on, just click Menu>Extensions and the name of the Extension

**To run Scripts:**

1) Load Moneydance. Menu>Window>Show Moneybot Console

2) Open Script>choose \<scriptname\>.py file

3) Click RUN (and not run snippet)

4) That's it.... Repeat these steps each time.

The minimum version to run as standalone scripts is 2019.4 (build 1904)...<br>
_(if you have installed the extension, but nothing happens when you click the menu, then check your MD version/build)_<br>
_(if you see 'outdated extension:' in Moneydance's console log, then look for an update, or perhaps I have obsoleted the extension)_

***

### Technical notes

Moneydance allows you to run Python scripts and access its functions via their API.

Python is actually Jython 2.7 and accesses the Moneydance Java codebase and data model.

My scripts and extensions are identical(ish). The extension version(s) are simply 'packaged' script version.

As of 2026 I have also started building pure Java/Kotlin extensions (for example Context Menu Tools).

Script Notes: *.pyc files are CPython byte code files generated from the .py script. These are "helpers" to the Jython
interpreter. Within the .mxt file you may also find a *$py.class file. This is a compiled version of the script
for faster launch times. Some of my scripts are large and these "helpers" prevent a "method too large" RuntimeException.
You don't normally need to worry about all this, but if you want to run the .py script manually (e.g. in Moneybot),
then please ensure the .pyc file is placed in the same location as the .py script you are running.

As of Feb 2023 the precompiled versions (*$py.class files) are included with a bootstrap.py loader for faster
load times (avoids initial compile on launch). If the bootstrap fails to load this, then it will just run the script...

***

### For developers

- <a href="https://infinitekind.com/developer"><strong>Moneydance Developer Resources</strong>: Infinite Kind's developer guide</a>
- <a href="https://infinitekind.com/developer-python"><strong>Moneydance Python Developer Resources</strong>: Infinite Kind's guide to Python scripts and extensions</a>
- Custom Balances is also a demo of how to create a true runtime Python extension and a HomePageView (Summary Page) widget.
- There is a mini api inside the Custom Balances extension whereby you can retrieve the results of the calculations by row to use in your own extensions. Contact me for details...
- <a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/launch-moneydance.sh"><strong>Moneydance Mac Launch Shell Script</strong>: A MacOS shell script that launches Moneydance replicating the standard App launch sequence.... But without Apple sandboxing restrictions... You can also therefore change much of the underlying 'environment' and java libraries...</a>
- <a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/launch-moneydance.bat"><strong>Moneydance basic Windows Launch Shell Script</strong>: A basic Windows batch file that launches Moneydance - update with the relevant bits you need from the more complete Mac sh version...</a>
- <a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/launch-moneydance.scpt"><strong>Moneydance Mac Apple Script Launch Script</strong>: A basic Applescript to launch Moneydance...</a>

#### Experimental / advanced:
It's possible to load Moneydance components externally. This would not be supported by IK and you do so at your own risk.

As of MD2021.2(3088) you can set an environment variable 'md_passphrase=' or 'md_passphrase_\<lowercase\_filename\>' and this will bypass the popup 'Enter your password' prompt.
This means that the headless methods, to access MD data externally will work much more seamlessly. There are examples below on how to do this (with 'environment_passphrase' in filename):

Method 1: Using Jython (for true Java integration) (with a launch script to set up the JVM properly) - See folder contents:
-  <a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/external-access-jython"><strong>external-access-jython</strong>: Folder containing Jython launch script, and Jython examples accessing Moneydance externally....</a>

Method 2: Using Python and JPype (sets up the JVM as part of the script) - See folder contents:
-  <a href="https://github.com/yogi1967/MoneydancePythonScripts/raw/master/external-access-python-jpype"><strong>external-access-python-jpype</strong>: Folder containing Python script using JPype to access Moneydance externally....</a>

***

### Source code
You can freely read / review all my code.

<a href="https://github.com/yogi1967/MoneydancePythonScripts"><strong>Author's code site</strong>: github.com/yogi1967/MoneydancePythonScripts</a>
<BR><BR>
**URL to clone my repo:** `https://github.com/yogi1967/MoneydancePythonScripts.git`
<BR><BR>
<a href="https://github.com/TheInfiniteKind/moneydance_open"><strong>GitHub link for moneydance_open</strong>: github.com/TheInfiniteKind/moneydance_open</a>
<BR><BR>
**URL to clone IK/Moneydance open source repo:** `https://github.com/TheInfiniteKind/moneydance_open.git`
<BR><BR>

***
_If you like my tools you can donate to support my work via PayPal (completely optional)_<BR>
<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&amp;hosted_button_id=M2NQXMRTWUKBQ" rel="nofollow"><img src="https://www.paypalobjects.com/en_GB/i/btn/btn_donate_LG.gif" alt="Donate" style="max-width: 100%;"></a>
<BR>

_Or perhaps just buy me a "beer" (also via PayPal)_<BR>
<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&amp;hosted_button_id=G2MBHPGLQJXLU" rel="nofollow"><img src="https://pics.paypal.com/00/s/Mzc0NDYyNzQtMGZlYS00NzNjLWI2MGItNjRmZDcyMGViNTY0/file.PNG" alt="Donate" style="max-width: 100%;"></a>

_<b>If you would like me to code a Moneydance extension, report, script, or fix for you, (for a fee) then contact me: written_drizzle_0v @ icloud.com (no spaces)</b>_<BR>

_(site last updated 13th November 2026)_
