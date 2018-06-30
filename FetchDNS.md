# FetchDNS

DNS Fetcher. Handles DNS lookups.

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
<td><p>accept-non-dns-resolves</p></td>
<td><p>If a DNS lookup fails, whether or not to fallback to InetAddress resolution, which may use local 'hosts' files or other mechanisms.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="Processor_decide-rules">decide-rules</a></p></td>
<td><p>Sequence of decide rules that determines whether this processor is run for a URI or not.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>digest-algorithm</p></td>
<td><p>Which algorithm (for example MD5 or SHA-1) to use to perform an on-the-fly digest hash of retrieved content-bodies.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>digest-content</p></td>
<td><p>Whether or not to perform an on-the-fly digest hash of retrieved content-bodies.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="Processor_enabled">enabled</a></p></td>
<td><p>Whether or not this Processor is enabled.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>server-cache</p></td>
<td><p>Used to do DNS lookups.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
