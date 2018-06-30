# BaseQueuePrecedencePolicy

A QueuePrecedencePolicy that sets a uri-queue's precedence to a
configured single value. This value may vary for some queues (as in
override settings sheets) or be changed by an operator mid-crawl
(subject to limits on when such changes are noted in a uri-queues
lifecycle).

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
</tbody>
</table>
