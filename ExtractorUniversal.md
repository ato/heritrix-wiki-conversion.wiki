# ExtractorUniversal

Link extraction on unknown file types. A best effort extractor that
looks at the raw byte code of any file that has not been handled by
another extractor and tries to find URIs. Will only match absolute URIs.

*This module is available in Heritrix 2.0.0 and later.*

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th><p>Setting</p></th>
<th><p>Summary</p></th>
<th><p>Available Since</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><a href="Processor_decide-rules">decide-rules</a></p></td>
<td><p>Sequence of decide rules that determines whether this processor is run for a URI or not.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="Processor_enabled">enabled</a></p></td>
<td><p>Whether or not this Processor is enabled.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>max-depth-bytes</p></td>
<td><p>How deep to look into files for URI strings, in bytes.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>max-url-length</p></td>
<td><p>Max length of URIs in bytes.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="Extractor_uri-error-logger-module">uri-error-logger-module</a></p></td>
<td><p>The logger module used to report URI errors.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
