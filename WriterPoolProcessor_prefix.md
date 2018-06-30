# WriterPoolProcessor prefix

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
<td><p>prefix</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>string</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>IAH</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

File prefix. The text supplied here will be used as a prefix naming
writer files. For example if the prefix is 'IAH', then file names will
look like IAH-20040808101010-0001-HOSTNAME.arc.gz ...if writing ARCs
(The prefix will be separated from the date by a hyphen).

This setting is **immutable**. It can only be defined in the global
sheet, and it cannot be changed duringan active crawl.
