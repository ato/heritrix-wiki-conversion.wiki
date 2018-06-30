# ExtractorImpliedURI

Implied URI Extractor. Finds URIs implied by other URIs according to
regex/replacement patterns. Should appear after most other extractors.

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
<td><p>build-pattern</p></td>
<td><p>Replacement pattern to build 'implied' URI, using captured groups of trigger expression.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="Processor_decide-rules">decide-rules</a></p></td>
<td><p>Sequence of decide rules that determines whether this processor is run for a URI or not.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="Processor_enabled">enabled</a></p></td>
<td><p>Whether or not this Processor is enabled.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>remove-trigger-uris</p></td>
<td><p>If true, all URIs that match trigger regular expression are removed from the list of extracted URIs.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>trigger-regexp</p></td>
<td><p>Triggering regular expression.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="Extractor_uri-error-logger-module">uri-error-logger-module</a></p></td>
<td><p>The logger module used to report URI errors.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
