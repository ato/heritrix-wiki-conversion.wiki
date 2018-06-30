# ExtractorHTML overly-eager-link-detection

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
<td><p>overly-eager-link-detection</p></td>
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

If true, strings that look like URIs found in unusual places (such as
form VALUE attributes) will be extracted. This typically finds both
valid and invalid URIs, and attempts to fetch the invalid URIs sometimes
generate webmaster concerns over odd crawler behavior. Default is true.
