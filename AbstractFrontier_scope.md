# AbstractFrontier scope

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
<td><p>scope</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p><a href="DecideRule" class="uri">DecideRule</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p> </p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

The decide rule used to determine whether or not URIs are in the scope
of the crawl. Here in the frontier, it is only applied to bulk URI
imports, not usual discoveries. This value should be shared with the
other Scoper processors for consistency.

This setting is **immutable**. It can only be defined in the global
sheet, and it cannot be changed during an active crawl.
