# StripSessionCFIDs

Strip ColdFusion session IDs.  Use this rule to remove sessionids that
look  like the following: CFID=12412453&CFTOKEN=15501799 or 
CFID=3304324&CFTOKEN=57491900&jsessionid=a63098d96360$B0$D9$A using the 
following case-insensitive regex: 
^(.)(?:cfid=\[&\]&cftoken=\[&\](?:jsession=\[^&\])?)(?:&(.\*))?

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
