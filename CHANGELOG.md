# Change Log

All notable changes to the **CMsoft Import for AVEVA System Platform** extension are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.4.0] - 2026-12-18

- **Whole folders in the Project view**: a folder (toolset, area, folder of the Graphic Toolbox) has **Import Folder**
  and **Export Folder to System Platform** - in its right-click menu and as icons of its row; a section has **Export
  Folder to System Platform** beside **Import Section**. Until now a folder had no menu and no icons at all.
- **Export Folder to System Platform** also in the Explorer menu of a folder below a section folder. It sends every
  file of the folder and its subfolders that belongs to the section, in one operation (one FREE-limited operation,
  one progress notification with Cancel, one question): a parent template before the templates derived from it, an
  area before the objects in it. The pre-check runs first - the question names the files with errors and offers to
  export the others or all; a file System Platform refuses does not stop the rest.
- **An object of the Project view**: **Open Object File** (the object editor for a template or an instance, the
  graphic editor for a symbol) and **Export Object to System Platform** (its file), also as an icon beside
  **Import Object**.

## [1.3.0] - 2026-12-17

- **The graphic editor** (as the WinCC Unified screen editor of TIA Viewer; FREE, no connection): a symbol under
  `AvevaImport/<galaxy>/Graphics` opens with a click in **AVEVA Graphic Editor** (also **Open Graphic Editor** in the
  Explorer menu and the editor title) instead of its XML. Select elements (click, Shift / Ctrl, a frame, Alt for an
  element of a group), move them with the mouse or the arrow keys, resize them with handles, draw rectangles, rounded
  rectangles, ellipses and texts from the toolbox, edit a text in place, copy, paste (also into another symbol),
  duplicate, delete, order, align, distribute and size them; the inspector changes the name, position, size,
  visibility, lock, transparency, fill, line and text of the selection, the description and custom properties of
  the symbol, and lists every element and its animations. Each change is applied to the XML by the extension's .NET
  host and changes only what it is about (new ElementIDs and names, `LastUsedId`); it is a normal edit of the file -
  Ctrl+Z / Ctrl+Y, save, git - and goes to System Platform with Export. The XML text editor and the preview stay one
  click away.
- **The instance table** (as the Process Object View of PCS 7; FREE, no connection): **Show all instances** in the
  object editor, or **Show All Instances** on a template or instance file in the Explorer, lists every instance of the
  template - with *Derived templates* also those of the templates derived from it - in one table: the first column is
  the instance's place in the Explorer, then a column per value (object, attributes, I/O, alarms, history, scripts),
  in groups to show or hide, with a filter under every column header (text, `=exact` with `*` `?`, `!not`, `=`
  empty, `!` not empty, `>5`, `/regex/`), sorting, Fill column, Replace, paste from a spreadsheet. Changed cells and
  new instances (**Add instance**: a copy of the selected row) are marked until **Update** writes them into the
  instance files (one undoable edit) or **Cancel** drops them; **Export changed** sends them to System Platform in one
  GRLoad; **Delete** removes instances from the Galaxy (PRO) and their files. A tagname, the object's own definitions
  and a value locked in a template cannot be changed there. The table is computed by the extension's .NET host.
- **Instances to and from CSV**: **Save CSV** writes the table as it is shown to a CSV for Excel (the list separator
  of Windows); **Load CSV** reads it back - the cells that differ and the rows with new tagnames (a copy of the
  instance in the column *Copy of*, else of the first instance of the template) are staged in the table for Update.
  What Excel does to a CSV is undone: `;` or tab separators, decimal commas, localized TRUE / FALSE (PRAWDA, WAHR, …).
  All or nothing: a value locked in a template, an unknown column with a value, a wrong value or a taken tagname is
  reported with its line and nothing is staged.
- New tools for Copilot, MCP and the CLI bridge: `aveva_instances_to_csv` (the instances of a template, or chosen
  columns and instances, to a CSV) and `aveva_instances_from_csv` (create and change instances in bulk from a CSV
  file or text - `dryRun` first; `exportToGalaxy` exports them in one GRLoad, confirmed in Copilot unless
  `avevaPlatformImport.lmTools.autoConfirmExports` is on).
- A script locked in a parent template (`MxLockedInMe` in an ancestor) is read only in the object editor of a derived
  template or an instance - marked *locked*, with **Open in the template**; the QuickScript editor opens it read only
  and refuses to save it. Changing it there would leave the instances with a script their template does not match.

## [1.2.0] - 2026-12-16

- The What's New tab shows what version 1.1 brought - the user manual in VS Code, the S7-GRAPH sequence popup, the
  graphic preview drawn by the .NET host, the messages at the line of the script; it still showed the first version.
  No other changes since 1.1.0.

## [1.1.0] - 2026-12-16

- The graphic preview is drawn by the extension's .NET host: the XML reader, the symbol model, the Symbol Wizard, the
  SVG and the lookup of embedded symbols moved out of the VS Code extension host, which stays responsive while a large
  symbol is read (the largest default symbol, 9 MB, takes about a second). The drawings are the same - compared on
  3,000 symbols of two Galaxies. The preview stays FREE and needs no connection to System Platform; it is drawn while
  an import or export runs.
- **The user manual in VS Code**: **Open User Manual** opens the complete manual of the extension - installation,
  setting up System Platform, every view and command with screenshots, a worked example, Copilot / MCP / CLI, license,
  troubleshooting - in VS Code's Markdown preview, also without an internet connection; **Search User Manual** finds a
  section by its title. The **CMsoft** status bar item lists it under *Manuals* (**Help: CMsoft Manuals…**), the
  walkthrough *Get started with CMsoft Import for AVEVA System Platform* leads through the first steps, the empty
  Project view and the What's New tab link to it, and the message of a failed connection has **Open Help** (the
  troubleshooting section on connecting).
- Fixed: the port and token of the local servers in `.aveva/mcp.json` could reach Git - the folder `.aveva/` now
  gets its own `.gitignore` the moment the extension writes a file into it (before, only Prepare Workspace, a PRO
  command, kept it out of Git); a `.gitignore` already there without a `*` line gets one. The extension removes its
  `.gitignore` with the folder when it leaves no other file.
- Fixed: `lmTools.autoConfirmExports` let Copilot also deploy, undeploy and delete Galaxy objects without asking - it
  now skips only the confirmation of `aveva_export_file`, as its description says; deploy, undeploy and delete always ask.
- Fixed: the FREE limit of an import counted the base templates of System Platform (`$UserDefined`, `$Area`, …) that
  the import does not write, so **Import Section** of Templates was refused in FREE for any real Galaxy. They are no
  longer counted, the progress counts only what is written, and no empty toolset folder is left for them.
- A template export that changes an unlocked script text warns: the objects derived from the template may keep the
  text they have (an instance imported from a GRDump has its own copy) - lock the script in the template and export it
  again, or change the objects. The warning shows at once and in PROBLEMS, on the row of the script.
- Compile messages of a script stand at the script: in a template on the row of its text, in an instance on its row,
  with a link to the template that defines the script (before, every message of an object stood at Ln 1 of its file).
- The pre-check checks a file again when it changes on the disk while closed (a copy, Git, another program) and drops
  the findings of a deleted file - before, they stayed until the file was opened.
- The QuickScript editor shows the pre-check's findings while you type (a missing `ENDIF`, an open bracket or text), at
  the line of the script - before, only after Save and at the line of the CSV field.
- Removed **Open Project File...** from the Connection view: a Galaxy is not opened from a file, the command always
  failed.
- **Export File to System Platform** is offered in the Explorer only on files of the import folder.
- `@aveva` no longer claims to edit files - it has no tool for that: it shows the change or points to Copilot's agent
  mode, then exports and compiles.
- The PowerShell function of the README reads the answer of the CLI as UTF-8 (letters outside ASCII were garbled) and
  restores the console encoding.
- The log no longer reports "Bridge: Failed to disconnect: write after end" when VS Code closes, nor "Prepare Workspace
  failed: Canceled" when the files were written.
- License panel: the FREE vs PRO table lists the S7-GRAPH sequence popup (PRO); **Show Welcome & Pricing** opens with
  a welcome introduction; a license whose key lapsed only because the computer was offline longer than the license
  allows shows **CHECK NEEDED** (connect and refresh) instead of "Subscription expired - renew it" - also in the
  License row and the CMsoft status bar item (hub revision 4).
- License row of the Connection view: **Refresh License Status** as an inline button, and a menu with Manage License,
  Save License Key and Deactivate (a license) or Activate License Key and Show Welcome & Pricing (no license); the
  tooltip of a blocked license says that the click opens the license panel, where **Contact CMsoft** is.
- Privacy policy 1.1: names the activation token and its fields, the last check-in that **Deactivate on this computer**
  sends, the identifier of the VS Code window (a one-way hash of its session id), the address of **Buy online**; it no
  longer lists the version of System Platform, which is not sent.
- The notification of a backup (**Back Up as .aaPKG**) names its button **Reveal in File Explorer**: it opens Windows
  Explorer - **Reveal in Explorer** of an import shows the file in the Explorer view of VS Code.
- Messages speak of Galaxies and sections, as the views do: "Several Galaxies are on the Galaxy Repository node -
  select one" (was "Several projects are open"), "Section '…' not found." (was "Device"), "No Galaxy is open." (was
  "No Galaxy selected.").
- **Generate S7-GRAPH Sequence Popup for AVEVA System Platform** (PRO; the name says the target, a WinCC variant is planned): right-click the XML export of an S7-GRAPH block (the Explorer offers
  it only on GRAPH exports), pick its instance DB(s), the DI object and scan group, the area - the extension writes the
  Galaxy object that shows the sequence online: a template (step states X / LA / VA, transitions TT, the sequencer
  outputs, the commands and the script that sends them as pulses), one instance per instance DB with its I/O
  references, the OPC UA device items, and the Graphic Toolbox symbols the template links - the chart that draws the
  sequence as CMsoft Viewer for TiaPortal does (steps, transitions, simultaneous and alternative branches, jumps, the
  end), the viewer's Sequence control panel, and a tile that opens them. Commands go to the variables wired
  at the block's call (found in SCL, SIMATIC SD and LAD / FBD exports). The agent instructions describe how a screen
  opens the sequence.
  - The chart opens in a window of its own (a title bar to move and close it, modeless - several sequences at once)
    at 1:1 with the viewer's fonts, on the active step, with the Sequence control panel beside it. A chart larger than
    its window gets scroll bars (drag the thumb or hold an arrow), *Active step* scrolls back to the active step,
    *Full screen* / *Window* switch between the window and the whole screen (the panel then sits at its right edge),
    and closing the chart closes its panel. Ctrl + mouse wheel stays WindowViewer's own zoom, which magnifies the
    picture.
  - A click on a step or a transition opens its view online in a window that stays in front of the sequence, as
    CMsoft Viewer for TiaPortal shows it: the step's
    state and time, its interlock network with TRUE / FALSE at every operand (from `CRIT_LOC`), its supervision
    network and its action table; the transition's condition network with TRUE / FALSE (from `CRIT`). FBD networks
    are drawn as boxes, LAD networks as contacts in series and parallel. The views are symbols of the template
    (`<FB>_Views/$<FB>.View_S<n>.xml`), exported after it; the template reads the step times (`Sts_S<n>_T`) and the
    criteria words (`Sts_S<n>_CritLoc`, `Sts_T<n>_Crit`), with their device items.
- Pre-check: two graphic elements of one name in a symbol or in one group are an error (`graphic.elementName`) -
  System Platform imports them, WindowViewer loads only the first.
- Export of a Graphic Toolbox graphic that is checked out: the message says so and what frees it (check it in or undo
  the check-out in the IDE) instead of GraphicAccess's "Symbol has been checked out"; an import after which the graphic
  stays checked out (GraphicAccess did not check it in, the deploy would use the version before) is a warning.
- Copilot / agent instructions written by Prepare Workspace (engineering pattern): a classic InTouch application
  (managed `$InTouchViewApp`, frame windows, `ShowGraphic` into a frame, windows from XML command files), a Galaxy
  built from a TIA Portal project exported by TIA Import (what maps to what, a generator instead of hand edits),
  Siemens S7-1200 / S7-1500 through OI.SIDIRECT or through OPC UA with OI.GATEWAY (item syntax, the topic names of
  OPC UA groups, device items imported in the SMC), symbol animations that the OMI / web conversion refuses, alarm summaries from the area
  counters, and what to check when every login to the Galaxy Repository waits.
- Agent instructions, verified on a running Galaxy: building the InTouch application in WindowMaker step by step
  (the wizard option that would overwrite the Galaxy's graphics, embedding an instance symbol in a frame window,
  WindowViewer start-up and full screen, where the deployed application runs from), the S7 OPC UA server's
  monitored-item limit (*Demand Read*) and its user name requirement, how the SMC reads and rewrites the OI server
  file, and the TIA Portal V21.1 export (instance data blocks without start values, YAML screens). Verified with a
  live S7-1500: its OPC UA server counts array elements from 0 whatever the declared lower bound, a DI object is
  deployed again after its OI server restarts, navigation acts on mouse up (a screen change on mouse down passed the
  release to whatever was under the mouse in the new screen - it opened faceplates and pressed the Ack-All of the
  Situational Awareness alarm list), and WindowViewer is restarted to show changed frame graphics.
- Agent instructions for pop-ups in WindowViewer: texts as `TextBox` elements (a `Text` element gets the extent
  measured at run time and widened a faceplate pop-up with an empty white field), pop-ups in a window with a title
  bar next to the click and modeless - the operator moves them and opens several (the pattern of the reference
  Galaxy; a pop-up without a title bar could not be moved), the transparency of a colour table, and the PLC's network diagnostics as one object per device
  with contained modules, read by polling.
- Agent instructions: a frame window fits the extent of its content (one element beyond the border left a white
  strip beside the screen), an alarm list filtered to one object (the Alarm Client with its query bound to a custom
  property), and what frees the Galaxy Repository when a client killed during a graphic import keeps every login
  waiting.
- Agent instructions for commands, measured in WindowViewer with a PLC: buttons write constants with the pushbutton
  animation (as the reference Galaxy does), one button per state instead of a toggle - a mouse-down script of a
  screen in an InTouch content frame ran twice per click and a toggle undid itself; a command the PLC clears goes
  through the object's script, which first clears a command the Galaxy still shows (a write of an unchanged value
  does not reach the PLC, so the same command worked only once).
- Fixed: exporting a symbol with a binding or a script on an embedded client control (an Alarm Client filtered to the
  object of a faceplate, a trend, an SQL grid) ended the .NET host with a stack overflow ("AvevaPlatformBridge.exe
  exited during 'ImportFile'"). System Platform's QuickScript compiler did not find the control's assembly in its
  `Framework\Bin\*.dll\` folder and its assembly resolver called itself without end; the host now gives the compiler
  the location of every client control's assembly before GraphicAccess starts.
- Agent instructions for the look of a Galaxy, measured while a generated Galaxy was rebuilt to the engineering
  pattern: state colours as element styles of the Galaxy Style Library (the format the IDE imports - its own export,
  slot names kept, no comments; a renamed slot, an older format or a comment left every color out without a
  message -, flashing as a style, the `ElementStyle` animation XML, the import in the IDE), template
  symbols linked from Graphic Toolbox masters (a template import links a master that is already in the toolbox; a
  symbol the template owns is not converted and GRAccess deletes linked symbols only), the order of an embedded
  symbol's animations and custom properties, and the alarm message: a text or a String attribute of the same object,
  without placeholders. GalaxyLab (`tools/vm`) lists, adds and deletes an object's linked symbols.
- Symbols of objects: a graphic file named `$Template.Symbol.xml` or `Instance.Symbol.xml` is imported as a symbol
  of that template or instance (the *Graphics* tab of the object in the IDE), not into the Graphic Toolbox. GraphicAccess
  leaves the object checked out after such an import - the symbol then lives only in the checked-out version, which a
  deploy does not see: the object is checked in after the import (an object that was checked out to you before stays
  checked out, with a message), and a failed import undoes the check-out it made. An object checked out by another
  user is not touched; a symbol that exists is overwritten only with overwrite on.
- Graphic import: when System Platform answers only "Schema validation of xml file failed", the message names the
  lines and the values its schema refuses (the file is checked against `aaGraphics.xsd` of the installation), for
  example `Alignment="MiddleCenter"` (the schema calls the middle `Centers`) or a font size that is not a whole number.
- Deploy: "changes still pending" and the tree's "deployed, changes pending" count only changes a deploy sends.
  A changed symbol (also one a template passes on to its instances) raised the version of every object concerned, a
  deploy skips those objects, and the message listed nearly the whole Galaxy after a successful deploy. The symbols
  reach an OMI ViewApp when it is published again (deploying the platform does it).
- Pre-check: a template whose declaration names only its direct parent (as every export of the Galaxy does) is
  followed to its base template, so a `$UserDefined` derivative two levels down is no longer reported as a template
  System Platform skips.
- Pre-check of the Galaxy files (FREE, no connection needed): what System Platform would refuse, or load into a
  broken object, is in the Problems panel (source *AVEVA pre-check*) while a template, instance, graphic or OI server
  configuration is edited - values that moved into other columns (a comma or a quote out of quotes; GRDump rows end
  with one empty value as GRAccess writes them), quotes not closed, invalid, too long or duplicate names, values of
  the wrong type, unknown triggers and periods, QuickScript blocks without their end (IF/ENDIF, FOR/NEXT,
  WHILE/ENDWHILE, TRY/ENDTRY), brackets, texts and comments not closed (template rows, GRDump columns, the action,
  predefined, named and event scripts of a graphic), XML that is not well-formed the way System Platform's reader
  sees it (an element name beginning with a digit made one graphic of a large Galaxy fail to load), DTDs and duplicate
  device groups in an `.AAcfg`, templates System Platform skips (not derived from `$UserDefined` or `$Area`).
  The inheritance of System Platform is checked with the templates of the workspace: the parent of a template and the
  template of an instance are there (or base templates), the declared chain is the parent's, an `<inherited>`
  attribute is defined by a parent and keeps its data type, a value locked in a parent is not changed, and every value
  an instance of a `$UserDefined` derivative sets is an attribute of its chain or of the object itself (its own UDAs
  and scripts) - a UDA renamed or deleted in a template shows up on the instances that still set it.
  **Check Files Before Export** (Explorer, a section of the Project view, the Command Palette) checks a folder, a
  section or the whole import folder; `aveva_check_files` does it for Copilot and MCP clients. An export stops at a
  file with errors before System Platform or the FREE limits see it (**Show Problems** / **Export Anyway**;
  `aveva_export_file` answers `PRECHECK_FAILED` with the errors) - `avevaPlatformImport.precheck.beforeExport`
  (`block`, `warn`, `off`) and `avevaPlatformImport.precheck.enabled`. Every rule was run over two real Galaxies
  (7 336 and 974 files, 20 s): the files a working Galaxy exported give no error, and faults put into them are found.
- Object editor (FREE, no connection needed): **Open Object Editor** shows a template (`Templates/.../$Name.csv`,
  the template text) or an instance (`Instances/.../<Tagname>.csv`, the Galaxy Dump) in the tabs of the Object Editor
  of the IDE - *Object Information*, *Attributes* (data type, value, writeability, security, description, engineering
  units with their locks, and the I/O, history, alarm and log change settings of each attribute), *Scripts* (trigger
  type, expression, period and the Declarations / Execute / OnScan / OffScan / Startup / Shutdown texts), *Graphics*
  (the symbols of the template, the linked Graphic Toolbox symbol opens in its preview) and the *Object Wizard*: a
  list with a filter on the left, the details on the right, the parent templates, the template of an instance, its
  area and container one click away; an instance lists the scripts and symbols of its templates too (read only, with
  a link to the template). A changed value is written into its own field of the CSV only - the quoting,
  the columns and the rest of the file stay as System Platform wrote them (checked on 5 830 files of a large Galaxy);
  Ctrl+Z undoes it, the text editor beside it shows it.
- Script editing: **Edit Object Script...** (or *Open in QuickScript editor* in the object editor) opens a script
  text of a template or an instance as a QuickScript document with its highlighting; Save writes it back into its
  field of the CSV (line breaks as `\r\n` or `\n`, as the field had them, quotes doubled) and saves the file. The
  script tab of the object editor edits the text in place too.
- Graphic preview: a right click on an element opens what it shows - the symbols it embeds, the object a symbol
  belongs to, its template and the Graphic Toolbox symbol the template links, the objects its animations and custom
  properties refer to (in the object editor) - and goes to its line in the XML or copies its name and references.
- An engineering pattern for the AI assistant: **Prepare Workspace** adds
  `.github/instructions/aveva-platform-import-engineering.instructions.md` - how to program System Platform so that
  a Galaxy stays maintainable at thousands of objects: the plant model (areas, engines, platforms), the template
  hierarchy, attributes named by role with their extensions and security classification, I/O mapped as PLC words
  and unpacked in the engine, short scripts (command pulse, status unpacking, alarm acknowledge to the PLC, I/O
  references from one base reference), alarm priority bands, history deadbands and scales, graphics (template
  symbols, embedded symbols, Symbol Wizard, element styles) and naming. Taken from a large production Galaxy analysed
  with the extension; a project that has its own conventions keeps them.
- Graphic preview (FREE, no connection needed): **Open Graphic Preview** draws an Industrial Graphic from its XML
  (`AvevaImport/<galaxy>/Graphics/.../<symbol>.xml`) as the Graphic Editor shows it - shapes, paths, texts with
  their format strings, buttons, images, gradients, patterns and textures, transforms, and the embedded symbols
  from the Graphics folder of the workspace - a symbol of an object (`<tagname>.Icon`) with the Graphic Toolbox
  symbol its template links, found through the instance and its templates in the workspace (on a large Galaxy about
  half of the object symbols on its screens; a symbol the template owns without a link has no file to draw). It
  follows the edits before they are saved. Point at an element to see
  its name, type and animations, click it to go to its line in the XML, double-click an embedded symbol to open its
  preview. The Symbol Wizard's options can be changed on the page, and elements with Visible = False drawn, faded
  or left out. In the editor title, the Explorer menu, the Command Palette and *Reopen Editor With...*.
- Compile of a large section no longer stops VS Code's extension host: one area of a large Galaxy reported
  491 121 warnings, and the answer with all of them (tens of megabytes) and the Problems panel built from it made the
  extension host stop answering - it was restarted and the connection lost. The same text of one object is now listed
  once with its count, at most 50 messages per object and 2 000 per compile (errors first), with a line that says what
  was left out; the error and warning counts stay exact. A compile with errors names them in its result
  (`2 error(s), … warning(s)`) instead of "unknown error" in the log.
- Progress and Cancel, as in TIA Import: an import, export, compile, deploy, delete or backup shows the
  percentage, the object at hand and the time left in a notification with a **Cancel** button, in the status bar
  and as a row of the Connection view with a stop button (**Cancel Operation** in the Command Palette) - also
  when Copilot, an MCP client or the CLI started it. Cancel stops it before its next object (the Galaxy: the next
  template batch, GRDump batch or graphic); what it did so far stays, and the result says how far it came. MCP
  clients get `notifications/progress` for a call with a progress token - at least every 20 seconds, as in
  TIA Import, also while one batch takes minutes - so a client that resets its timeout on progress waits for
  an import of hours; they cancel the operation with `notifications/cancelled`; Copilot's
  Stop cancels it too. Found on a Galaxy of 1 500 graphics and 5 700 instances, where an import of the
  graphics took 45 minutes and an MCP client gave up after 30 without a word.
- An interrupted import of a section continues where it stopped. The log names who stopped it - the user,
  or the MCP client whose call timed out ("Request timed out") - how far it came and the object it stopped
  before; the add-on remembers that object per Galaxy and section, also after a restart. **Import Section**
  then offers *Continue from ...* or a new import of every object, and the cancel notification has a
  **Continue** button. Agents call `aveva_import_device` again with `continue: true` (or `continueFrom`
  with an object), and `aveva_list_devices` shows an interrupted import. A section is imported in the order
  of its tree (folder or area, then name), so a continue imports none of the objects twice.
- An export of a template that System Platform does not load completely is an error, no longer "Updated":
  `ImportTemplateFromText` answers success while it reports "Import error : [Line: 88] ..." or "Skipping
  because of a previously reported condition" for the template. The Problems entry sits on the line System
  Platform names, and the error names the condition - for a template derived from `$ViewApp`: "Object $ViewApp
  has unsupported codebase ... Only derivatives of $UserDefined and $Area may be imported by default"; the
  other messages System Platform gave go to the log. Found on a large Galaxy, with templates exported back
  unchanged.
- Log in to a Galaxy with security as in TIA Import: when the login fails, the add-on asks for the user and the
  password (kept in the VS Code secret storage) and connects again; **Log In to Galaxy...** and the user row of
  the Connection view log in with another user. The error of a failed login says what to do.
- AVEVA base templates (`$UserDefined`, `$Area`, `$WinPlatform`, ...) are no longer imported as empty files:
  System Platform does not export them to text - they are listed as not imported, with the reason.
- Delete from Galaxy (PRO): a template, instance or graphic, from the tree and `aveva_delete_item`. Never
  forced - a deployed or checked-out object, a template other objects derive from and an object that hosts or
  contains others are refused with what to do first.
- Back Up as .aaPKG (PRO): one object or a whole section as the IDE's *Export → Object(s)* package, by default
  in `AvevaImport/<Galaxy>/Backups/`; `aveva_backup_package`.
- Syntax highlighting: template text (`Templates/**/*.csv`) with the QuickScripts of its script rows, Galaxy
  Dump CSV (`Instances/**/*.csv`), and the QuickScript language itself.
- Demo mode connects to *DemoGalaxy*, a simulated Galaxy in the four sections (templates with QuickScripts,
  a platform, an engine, areas and instances, symbols, an OI server configuration) - the same file formats
  and the same rules for import, export, compile, deploy and delete as a real Galaxy.
- Icons in the CMsoft family: the cloud with *cm Import* on the colour of the AVEVA logo, and the
  cloud with the letter A in the activity bar.
- License documents (EULA, Terms of Sale, Privacy Policy, Security Policy) and the third-party
  notices of the bundled packages.
- First version, created with the CMsoft `cmsoft-addon-create` skill
  (TIA Import architecture): connection and project views, import / export /
  compile, Copilot Language Model tools, `@aveva` chat participant,
  MCP server, CLI bridge, CMsoft licensing (FREE / PRO, trial, subscription),
  obfuscated .NET host.
- FREE plan: import and export up to 10 objects per operation, 15 minutes
  between operations (the limits of CMsoft Import for TiaPortal, enforced by the
  .NET host); PRO and the free trial have no limits. Compile after an export
  (Always / Ask) is PRO, as in TIA Import - FREE compiles with Compile Section.
- The Problems panel lists what an import or export could not transfer, as in
  TIA Import: an object the system did not import (the read-only document
  *Import from System Platform.log* tells the whole message) until it is imported
  again, a file the system refused on its first line; `aveva_get_problems` returns them.
- AVEVA System Platform adapter (GRAccess, GraphicAccess, Galaxy SQL): four sections —
  Templates (template text), Instances (GRDump CSV, one instance per file, by area), Graphics
  (Industrial Graphics XML) and Communication (OI server `.AAcfg` configurations) — import,
  export, compile (validation).
- Deploy / Undeploy (PRO): an instance, area, engine or platform with everything it hosts,
  from the Instances tree, `aveva_deploy` (MCP / Copilot) and the API. In FREE the license
  dialog comes first, before any question.
- The Communication section shows whether each OI server is active (DAS agent of the SMC); an
  exported `.AAcfg` says which server to deactivate and activate in the SMC.
- Graphics lists only symbols: client controls and widgets (which GraphicAccess cannot export)
  are left out.
- The CLI bridge runs only with PRO; in FREE the Connection view says "on (requires PRO)".
- Import Object, Import Section and Compile Section are in the context menus of the Project view too.
- The tool descriptions for Copilot and MCP agents speak of Galaxies, sections and the file formats.
- Prepare Workspace: the Python example of the CLI bridge lists the sections and the instances
  (it called `list_items` without a section).
