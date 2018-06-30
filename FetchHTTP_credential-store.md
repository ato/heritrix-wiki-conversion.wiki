# FetchHTTP credential-store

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
<td><p>credential-store</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p><a href="CredentialStore" class="uri">CredentialStore</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Default Value:</strong></p></td>
<td><p>auto</p></td>
</tr>
<tr class="odd">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>

Module used to store credentials.

This setting is 'auto-wired'; it is expected that there will be one
special [CredentialStore](CredentialStore) module that is marked as
primary in the crawl configuration. By default, Heritrix will use that
primary module as the value for this setting.
