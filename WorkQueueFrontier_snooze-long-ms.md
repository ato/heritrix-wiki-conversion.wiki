# WorkQueueFrontier snooze-long-ms

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Module Name:</strong></p></td>
<td><p><a href="WorkQueueFrontier" class="uri">WorkQueueFrontier</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Setting Name:</strong></p></td>
<td><p>snooze-long-ms</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>long</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>300000</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

When a snooze target for a queue is longer than this amount, the queue
will be "long snoozed" instead of "short snoozed". A "long snoozed"
queue may be swapped to disk because it's not needed soon.

This setting is **immutable**. It can only be defined in the global
sheet, and it cannot be changed during an active crawl.
