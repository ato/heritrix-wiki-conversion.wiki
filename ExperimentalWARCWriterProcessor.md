# ExperimentalWARCWriterProcessor

Experimental WARCWriter processor (Version 0.17).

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
<td><p><a href="WriterPoolProcessor_compress">compress</a></p></td>
<td><p>Compress files when writing to disk.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="Processor_decide-rules">decide-rules</a></p></td>
<td><p>Sequence of decide rules that determines whether this processor is run for a URI or not.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="WriterPoolProcessor_directory">directory</a></p></td>
<td><p>The directory that paths are relative to.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="Processor_enabled">enabled</a></p></td>
<td><p>Whether or not this Processor is enabled.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="WriterPoolProcessor_max-size-bytes">max-size-bytes</a></p></td>
<td><p>Max size of each file.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="WriterPoolProcessor_metadata-provider">metadata-provider</a></p></td>
<td><p>The source of metadata for written ARC files.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>path</p></td>
<td><p>Where to save files.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="WriterPoolProcessor_pool-max-active">pool-max-active</a></p></td>
<td><p>Maximum active files in pool.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="WriterPoolProcessor_pool-max-wait">pool-max-wait</a></p></td>
<td><p>Maximum time to wait on pool element (milliseconds).</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="WriterPoolProcessor_prefix">prefix</a></p></td>
<td><p>File prefix.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="WriterPoolProcessor_server-cache">server-cache</a></p></td>
<td><p>The server cache used to resolve IP addresses.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="WriterPoolProcessor_skip-identical-digests">skip-identical-digests</a></p></td>
<td><p>Whether to skip the writing of a record when URI history information is available and indicates the prior fetch had an identical content digest.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="WriterPoolProcessor_suffix">suffix</a></p></td>
<td><p>Suffix to tag onto files.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="WriterPoolProcessor_total-bytes-to-write">total-bytes-to-write</a></p></td>
<td><p>Total file bytes to write to disk.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>write-metadata</p></td>
<td><p>Whether to write 'metadata' type records.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>write-requests</p></td>
<td><p>Whether to write 'request' type records.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>write-revisit-for-identical-digests</p></td>
<td><p>Whether to write 'revisit' type records when a URI's history indicates the previous fetch had an identical content digest.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>write-revisit-for-not-modified</p></td>
<td><p>Whether to write 'revisit' type records when a 304-Not Modified response is received.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
