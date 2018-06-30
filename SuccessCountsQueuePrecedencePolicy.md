# SuccessCountsQueuePrecedencePolicy

A QueuePrecedencePolicy that sets a uri-queue's precedence to a
configured base value, then lowers its precedence with each tier of
successful URIs completed. Any number of comma-separated tier sizes may
be provided, with the last value assumed to repeat indefinitely. For
example, with a 'base-precedence' value of 2, and 'increment-counts' of
"100,1000", the queue will have a precedence of 2 until 100 URIs are
successfully fetched, then a precedence of 3 for the next 1000 URIs
successfully fetched, then continue to drop one precedence rank for each
1000 URIs successfully fetched.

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
<td><p><a href="BaseQueuePrecedencePolicy_base-precedence">base-precedence</a></p></td>
<td><p>Integer value precedence to assign; default is 1.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="SuccessCountsQueuePrecedencePolicy_increment-counts">increment-counts</a></p></td>
<td><p>comma-separated list of success-count intervals at which precedence is bumped to the next lower level</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
