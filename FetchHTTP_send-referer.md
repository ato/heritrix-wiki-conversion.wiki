# FetchHTTP send-referer

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Module Name:</strong></p></td>
<td><p><a href="FetchHTTP" class="uri">FetchHTTP</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Setting Name:</strong></p></td>
<td><p>send-referer</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>boolean</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>true</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

Send 'Referer' header with every request. \\n The 'Referer' header
contans the location the crawler came from, the page the current URI was
discovered in. The 'Referer' usually is logged on the remote server and
can be of assistance to webmasters trying to figure how a crawler got to
a particular area on a site.
