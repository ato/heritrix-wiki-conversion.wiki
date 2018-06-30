# WriterPoolProcessor suffix

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Module Name:</strong></p></td>
<td><p><a href="WriterPoolProcessor" class="uri">WriterPoolProcessor</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Setting Name:</strong></p></td>
<td><p>suffix</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>string</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>${HOSTNAME}</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

Suffix to tag onto files. If value is '${HOSTNAME}', will use hostname
for suffix. If empty, no suffix will be added.

This setting is **immutable**. It can only be defined in the global
sheet, and it cannot be changed during an active crawl.
