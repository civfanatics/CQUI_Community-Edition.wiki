This is from a post by chaorace, in this issue thread: https://github.com/civfanatics/CQUI_Community-Edition/issues/116

The file replacement mechanism and the lua include statement are different units with their own quirks.

**File replacement** insists on an exact filename match. On Windows, casing differences are tolerated because it is case agnostic. Unix-like systems do not tolerate this, so filenames for replacements must match the casing of the base game files exactly, or else the mod breaks on those platforms.

Worth mentioning: All files on the Aspyr port (for Linux/OSX) are lowercased. Since only the Aspyr port is case sensitive, we adhere to the all lowercase format for the actual, real file names whenever file replacement is utilized.

<table>
<tr>
  <td>Replacement File Name</td>
  <th>Windows</th>
  <th>Linux/OSX</th>
</tr>
<tr>
  <th>NotificationPanel.lua</th>
  <td>OK</td>
  <th>FAILS</th>
</tr>
<tr>
  <th>notificationpanel.lua</th>
  <td>OK</td>
  <td>OK</td>
</tr>
</table>

**The Lua include statement** is implemented differently on Windows vs. the Aspyr port, when it comes to the new "wildcard" functionality. Wildcard includes look like this:

```
include("PrefixOfSomeKind_")
```

The \_ at the end denotes that this particular include statement should try to import any number of files, so long as the given prefix matches up. It would match script names like "PrefixOfSomeKind_Foo" and "PrefixOfSomeKind_Bar", but _not_ like "AnUnrelatedPrefix_Foo".

On the Aspyr port, include matches are case-insensitive, so both "PrefixOfSomeKind_Foo" and "prefixofsomekind_foo" would be imported by the above include statement.

The rub here is that, on the Windows version (the original), the include statement is actually programmed differently. It demands an exact match, **including casing**. This means that include statements like "prefixofsomekind_foo" will _not_ be imported on Windows, given the above include statement example, while "PrefixOfSomeKind_Foo" _will_ be be imported.

<table>
<tr>
  <td>Import Statement</td>
  <td>Actual File Name</td>
  <th>Windows</th>
  <th>Linux/OSX</th>
</tr>
<tr>
  <td>import("NotificationPanel_")</td>
  <th>NotificationPanel_CQUI.lua</th>
  <td>OK</td>
  <td>OK</td>
</tr>
<tr>
  <td>import("notificationpanel_")</td>
  <th>notificationpanel_CQUI.lua</th>
  <td>OK</td>
  <td>OK</td>
</tr>
<tr>
  <td>import("NotificationPanel_")</td>
  <th>notificationpanel_CQUI.lua</th>
  <th>FAILS</th>
  <td>OK</td>
</tr>
</table>


**To recap how this relates to filename convention:**

The casing inconsistency in the include statement means that unexpected Linux bugs can arise if a mod file gets accidentally picked up by a previously unconsidered wildcard include from the base game files, since those developing on the Windows platform will not experience the same issue.

Since the vanilla files use the same UpperCase pattern for all include statements, across all versions, we can avoid this inconsistency by utilizing UpperCase filenames whenever possible, since that will keep filenames fully aligned with the casing convention utilized by the vanilla game files.

However, because of how the file replacements work (where Linux requires them to be full lowercase), we must make an exception for files that replace base game files and always make those completely lowercase.

<table>
<tr>
  <th></th>
  <th>ExampleFile.lua</th>
  <th>examplefile.lua</th>
</tr>
<tr>
  <th>Replacing Game Files</th>
  <th>AVOID ALWAYS</th>
  <td>OK</td>
</tr>
<tr>
  <th>All Other Script Files</th>
  <td>OK</td>
  <th>AVOID ALWAYS</th>
</tr>
</table>