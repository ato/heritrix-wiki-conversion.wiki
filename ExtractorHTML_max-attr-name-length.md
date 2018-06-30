# ExtractorHTML max-attr-name-length

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Module Name:</strong></p></td>
<td><p><a href="ExtractorHTML" class="uri">ExtractorHTML</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Setting Name:</strong></p></td>
<td><p>max-attr-name-length</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>int</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>1024</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

Maximum length in characters of HTML attribute names. No extraction will
be attempted against HTML attributes with names that exceed this length.
This setting prevents out-of-memory conditions when malformed or
malicious HTML pages are encountered.

This setting is **immutable**. It can only be defined in the global
sheet, and it cannot be changed during an active crawl.
