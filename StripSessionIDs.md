# StripSessionIDs

Strip known session IDs. Use this rule to remove all of a set of known
session IDs. For example, this rule will strip JSESSIONID and its value
from
'http://archive.org/index.html?JSESSIONID=DDDSSE233232333355FFSXXXXDSDSDS'.
The resulting canonicalization returns 'http://archive.org/index.html'.
This rule strips JSESSIONID, ASPSESSIONID, PHPSESSID, and 'sid' session
ids.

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
<td><p>enabled\</p></td>
<td><p>Whether or not this rule is enabled.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
