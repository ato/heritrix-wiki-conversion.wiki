# FetchHTTP midfetch-rules

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Module Name:</strong></p></td>
<td><p><a href="FetchHTTP" class="uri">FetchHTTP</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Setting Name:</strong></p></td>
<td><p>midfetch-rules</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>DecideRuleSequence</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>DecideRuleSequence</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

DecideRules applied after receipt of HTTP response headers but before we
start to download the body. If any filter returns FALSE, the fetch is
aborted. Prerequisites such as robots.txt by-pass filtering (i.e. they
cannot be midfetch aborted.
