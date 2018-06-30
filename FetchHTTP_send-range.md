# FetchHTTP send-range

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
<td><p>send-range</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>boolean</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>false</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

Send 'Range' header when a limit max-length-bytes on document size. \\n
Be polite to the HTTP servers and send the 'Range' header, stating that
you are only interested in the first n bytes. Only pertinent if
max-length-bytes &gt; 0. Sending the 'Range' header results in a '206
Partial Content' status response, which is better than just cutting the
response mid-download. On rare occasion, sending 'Range' will generate
'416 Request Range Not Satisfiable' response.
