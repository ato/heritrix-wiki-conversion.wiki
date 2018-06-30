# Processor enabled

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Module Name:</strong></p></td>
<td><p><a href="Processor" class="uri">Processor</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Setting Name:</strong></p></td>
<td><p>enabled</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>boolean</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>true</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

The enabled setting determines whether or not a [Processor](Processor)
will run on a given URI. By default, the enabled setting is always true
for a Processor. However, override sheets can disabled processors by
setting this to false.

If the enabled setting is false for a URI, then the Processor's
[decide-rules](Processor_decide-rules) are never considered.
