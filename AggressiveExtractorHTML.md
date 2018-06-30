# AggressiveExtractorHTML

Aggressive HTML extractor. Subclasses ExtractorHTML so does all that it
does, except in regard to javascript blocks. Here it first processes as
JS as its parent does, but then it reruns through the JS treating it as
HTML (May cause many false positives). It finishes by applying
heuristics against script code looking for possible URIs.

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
<td><p><a href="ExtractorHTML_extract-javascript">extract-javascript</a></p></td>
<td><p>If true, in-page Javascript is scanned for strings that appear likely to be URIs.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="ExtractorHTML_extract-only-form-gets">extract-only-form-gets</a></p></td>
<td><p>If true, only ACTION URIs with a METHOD of GET (explicit or implied) are extracted.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="ExtractorHTML_ignore-form-action-urls">ignore-form-action-urls</a></p></td>
<td><p>If true, URIs appearing as the ACTION attribute in HTML FORMs are ignored.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="ExtractorHTML_ignore-unexpected-html">ignore-unexpected-html</a></p></td>
<td><p>If true, URIs which end in typical non-HTML extensions (such as .</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="ExtractorHTML_max-attr-name-length">max-attr-name-length</a></p></td>
<td><p>Maximum length in characters of HTML attribute names.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="ExtractorHTML_max-attr-val-length">max-attr-val-length</a></p></td>
<td><p>Maximum length in characters of HTML attribute value.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="ExtractorHTML_max-element-length">max-element-length</a></p></td>
<td><p>Maximum length in characters of HTML tags.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="ExtractorHTML_overly-eager-link-detection">overly-eager-link-detection</a></p></td>
<td><p>If true, strings that look like URIs found in unusual places (such as form VALUE attributes) will be extracted.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="ExtractorHTML_robots-honoring-policy">robots-honoring-policy</a></p></td>
<td><p>The robots honoring policy to use when considering a robots META tag.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="ExtractorHTML_treat-frames-as-embed-links">treat-frames-as-embed-links</a></p></td>
<td><p>If true, FRAME/IFRAME SRC-links are treated as embedded resources (like IMG, 'E' hop-type), otherwise they are treated as navigational links.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="Extractor_uri-error-logger-module">uri-error-logger-module</a></p></td>
<td><p>The logger module used to report URI errors.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
