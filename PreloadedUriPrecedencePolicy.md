# PreloadedUriPrecedencePolicy

UriPrecedencePolicy which assigns URIs a precedence from a value that
was preloaded for them into the uri-history database.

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
<td><p>bdb</p></td>
<td><p>The BdbModule containing the history database.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>default-uri-precedence-policy</p></td>
<td><p>The backup UriPrecedencePolicy to use.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
