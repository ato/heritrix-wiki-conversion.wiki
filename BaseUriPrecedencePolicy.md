# BaseUriPrecedencePolicy

A UriPrecedencePolicy which sets a URI's precedence to a configured
single value. This value may vary for some URIs (as in override settings
sheets) or be changed by an operator mid-crawl (but a URI is only
assigned a precedence at its initial frontier enqueuing).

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
</tbody>
</table>
