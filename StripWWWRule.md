# StripWWWRule

Strip any 'www' found. Use this rule to equate
'http://www.archive.org/index.html' and 'http://archive.org/index.html'.
The resulting canonicalization returns 'http://archive.org/index.html'.
It removes any www's found, except on URIs that have no path/query
component ('slash' pages). Operates on http and https schemes only. Use
the more general StripWWWNRule if you want to strip both 'www' and
'www01', 'www02', etc.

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
</tbody>
</table>
