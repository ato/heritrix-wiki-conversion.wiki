# FetchHTTP sotimeout-ms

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
<td><p>sotimeout-ms</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>int</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>20000</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

If a socket is unresponsive for this number of milliseconds, give up on
that connects/read. (This does not necessarily give up on the fetch
immediately; connects are subject to retries and reads will be retried
until timeout-seconds have elapsed. Set to zero for no socket timeout.
(This is not recommended: a socket operation could hang indefinitely.)
