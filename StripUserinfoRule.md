# StripUserinfoRule

Strip any 'userinfo' found. Use this rule to equate
'http://stack:psswrd@archive.org/index.htm' and
'http://archive.org/index.htm'. The resulting canonicalization returns
'http://archive.org/index.htm'. Removes any userinfo found. Operates on
http/https/ftp/ftps schemes only.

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
