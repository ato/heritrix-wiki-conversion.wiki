# WriterPoolProcessor pool-max-wait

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
<td><p>pool-max-wait</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>int</p></td>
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

Maximum time to wait on pool element (milliseconds). This setting cannot
be varied over the life of a crawl.

This setting is **immutable**. It can only be defined in the global
sheet, and it cannot be changed duringan active crawl.
