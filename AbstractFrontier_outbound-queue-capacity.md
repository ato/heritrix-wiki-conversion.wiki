# AbstractFrontier outbound-queue-capacity

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Module Name:</strong></p></td>
<td><p><a href="AbstractFrontier" class="uri">AbstractFrontier</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Setting Name:</strong></p></td>
<td><p>outbound-queue-capacity</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>int</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>50</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

Capacity of the outbound queue carrying eligible URIs from the frontier
thread to the worker ToeThreads.

This setting is **immutable**. It can only be defined in the global
sheet, and it cannot be changed during an active crawl.
