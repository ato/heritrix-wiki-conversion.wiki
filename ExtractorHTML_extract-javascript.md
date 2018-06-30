# ExtractorHTML extract-javascript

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
<td><p>extract-javascript</p></td>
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

If true, in-page Javascript is scanned for strings that appear likely to
be URIs. This typically finds both valid and invalid URIs, and attempts
to fetch the invalid URIs sometimes generates webmaster concerns over
odd crawler behavior. Default is true.
