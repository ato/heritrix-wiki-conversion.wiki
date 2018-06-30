# ARCWriterProcessor path

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Module Name:</strong></p></td>
<td><p><a href="ARCWriterProcessor" class="uri">ARCWriterProcessor</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Setting Name:</strong></p></td>
<td><p>path</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>list of string</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>[arcs]</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

Where to save files. Supply absolute or relative path. If relative,
files will be written relative to the order.disk-path setting. If more
than one path specified, we'll round-robin dropping files to each. This
setting is safe to change midcrawl (You can remove and add new dirs as
the crawler progresses).

This setting can only be defined/changed in the global sheet.
