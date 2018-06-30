# HTTPContentDigest

Calculate custom - stripped - content digests. A processor for
calculating custom HTTP content digests in place of the default (if any)
computed by the HTTP fetcher processors. This processor enables you to
specify a regular expression called strip-reg-expr. Any segment of a
document (text only, binary files will be skipped) that matches this
regular expression will be rewritten with the blank character (character
32 in the ANSI character set) FOR THE PURPOSE OF THE DIGEST, this has no
effect on the document for subsequent processing or archiving. You can
also specify a maximum length for documents being evaluated by this
processor. Documents exceeding that length will be ignored. To further
discriminate by file type or URL, you should use the override and
refinement options (the processor can be disabled by default and only
enabled as needed in overrides and refinements. It is generally
recommended that this recalculation only be performed when absolutely
needed (because of stripping data that changes automatically each time
the URL is fetched) as this is an expensive operation.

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
<td><p>max-size-bytes</p></td>
<td><p>Maximum file size for - longer files will be ignored.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>strip-reg-expr</p></td>
<td><p>A regular expression that matches those portions of downloaded documents that need to be ignored when calculating the content digest.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
