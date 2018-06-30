# MirrorWriterProcessor

MirrorWriter processor. A writer that writes each URL to a file on disk
named for a derivative of the URL.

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
<td><p>case-sensitive</p></td>
<td><p>True if the file system is case-sensitive, like UNIX.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>character-map</p></td>
<td><p>This list is grouped in pairs.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>content-type-map</p></td>
<td><p>This list is grouped in pairs.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="Processor_decide-rules">decide-rules</a></p></td>
<td><p>Sequence of decide rules that determines whether this processor is run for a URI or not.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>directory-file</p></td>
<td><p>Implicitly append this to a URI ending with '/'.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>dot-begin</p></td>
<td><p>If a segment starts with '.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>dot-end</p></td>
<td><p>If a directory name ends with '.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="Processor_enabled">enabled</a></p></td>
<td><p>Whether or not this Processor is enabled.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>host-directory</p></td>
<td><p>Create a subdirectory named for the host in the URI.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>host-map</p></td>
<td><p>This list is grouped in pairs.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>max-path-length</p></td>
<td><p>Maximum file system path length.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>max-seg-len</p></td>
<td><p>Maximum file system path segment length.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>path</p></td>
<td><p>Top-level directory for mirror files.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>port-directory</p></td>
<td><p>Create a subdirectory named for the port in the URI.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>suffix-at-end</p></td>
<td><p>If true, the suffix is placed at the end of the path, after the query (if any).</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>too-long-directory</p></td>
<td><p>If all the directories in the URI would exceed, or come close to exceeding, the file system maximum path length, then they are all replaced by this.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>underscore-set</p></td>
<td><p>If a directory name appears (case-insensitive) in this list then an underscore is placed before it.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
