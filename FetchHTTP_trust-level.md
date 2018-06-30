# FetchHTTP trust-level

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
<td><p>trust-level</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>string</p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>open</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

SSL certificate trust level. Range is from the default 'open' (trust all
certs including expired, selfsigned, and those for which we do not have
a CA) through 'loose' (trust all valid certificates including
selfsigned), 'normal' (all valid certificates not including selfsigned)
to 'strict' (Cert is valid and DN must match servername).

This setting is **immutable**. It can only be defined in the global
sheet, and it cannot be changed duringan active crawl.
