# RegexRule

General regex rule. Specify a matching regex and a format string used
outputting result if a match was found. If problem compiling regex or
interpreting format, problem is logged, and this rule does nothing. See
User Manual for example usage.

*This module is available in Heritrix 2.0.0 and later.*

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Setting</p></th>
<th><p>Summary</p></th>
<th><p>Available Since</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>enabled</p></td>
<td><p>Whether or not this rule is enabled.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>format</p></td>
<td><p>The format string to use when a match is found.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>regex</p></td>
<td><p>The regular expression to use to match.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
