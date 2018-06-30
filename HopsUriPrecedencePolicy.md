# HopsUriPrecedencePolicy

UriPrecedencePolicy which assigns URIs a precedence equal to the number
of hops in its hops-path-from-seed (either all hops or just navlink
('L') hops.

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
<td><p><a href="BaseUriPrecedencePolicy_base-precedence">base-precedence</a></p></td>
<td><p>constant precedence to assign; default is 1</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>navlinks-only</p></td>
<td><p>whether to count only navlinks ('L'), or all hops</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
