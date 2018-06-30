# BdbFrontier dump-pending-at-close

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Module Name:</strong></p></td>
<td><p><a href="BdbFrontier" class="uri">BdbFrontier</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Setting Name:</strong></p></td>
<td><p>dump-pending-at-close</p></td>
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

If true, dump all URIs waiting in queues to crawl.log when a crawl ends.
May add a significant delay to crawl termination. Dumped lines will have
a zero (0) status. Default is false.

This setting is **immutable**. It can only be defined in the global
sheet, and it cannot be changed during an active crawl.
