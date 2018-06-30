# AbstractFrontier manager

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Module Name:</strong></p></td>
<td><p><a href="AbstractFrontier" class="uri">AbstractFrontier</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Setting Name:</strong></p></td>
<td><p>manager</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>SheetManager</p></td>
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

The sheet manager used to configure this BdbFrontier. It will also be
used to look up context-specific settings for discovered URIs.

This setting is 'auto-wired'; it is expected that there will be one
special SheetManager module that is marked as primary in the crawl
configuration. By default, Heritrix will use that primary module as the
value for this setting.
