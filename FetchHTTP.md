# FetchHTTP

FetchHTTP is the module that actually contacts remote web servers and
downloads documents.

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
<td><p><a href="FetchHTTP_accept-headers">accept-headers</a></p></td>
<td><p>Accept Headers to include in each request.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="FetchHTTP_cookie-storage">cookie-storage</a></p></td>
<td><p>Mechanism used to store cookies, if any.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_credential-store">credential-store</a></p></td>
<td><p>Module used to store credentials.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="Processor_decide-rules">decide-rules</a></p></td>
<td><p>Sequence of decide rules that determines whether this processor is run for a URI or not.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_default-encoding">default-encoding</a></p></td>
<td><p>The character encoding to use for files that do not have one specified in the HTTP response headers.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="FetchHTTP_digest-algorithm">digest-algorithm</a></p></td>
<td><p>Which algorithm (for example MD5 or SHA-1) to use to perform an on-the-fly digest hash of retrieved content-bodies.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_digest-content">digest-content</a></p></td>
<td><p>Whether or not to perform an on-the-fly digest hash of retrieved content-bodies.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="Processor_enabled">enabled</a></p></td>
<td><p>Whether or not this Processor is enabled.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_fetch-bandwidth">fetch-bandwidth</a></p></td>
<td><p>The maximum KB/sec to use when fetching data from a server.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="FetchHTTP_http-proxy-host">http-proxy-host</a></p></td>
<td><p>Proxy host IP (set only if needed).</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_http-proxy-port">http-proxy-port</a></p></td>
<td><p>Proxy port (set only if needed).</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="FetchHTTP_ignore-cookies">ignore-cookies</a></p></td>
<td><p>Disable cookie handling.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_local-address">local-address</a></p></td>
<td><p>Local IP address or hostname to use when making connections (binding sockets).</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="FetchHTTP_max-length-bytes">max-length-bytes</a></p></td>
<td><p>Maximum length in bytes to fetch.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_midfetch-rules">midfetch-rules</a></p></td>
<td><p>DecideRules applied after receipt of HTTP response headers but before we start to download the body.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="FetchHTTP_send-connection-close">send-connection-close</a></p></td>
<td><p>Send 'Connection: close' header with every request.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_send-if-modified-since">send-if-modified-since</a></p></td>
<td><p>Send 'If-Modified-Since' header, if previous 'Last-Modified' fetch history information is available in URI history.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="FetchHTTP_send-if-none-match">send-if-none-match</a></p></td>
<td><p>Send 'If-None-Match' header, if previous 'Etag' fetch history information is available in URI history.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_send-range">send-range</a></p></td>
<td><p>Send 'Range' header when a limit max-length-bytes on document size.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="FetchHTTP_send-referer">send-referer</a></p></td>
<td><p>Send 'Referer' header with every request.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_server-cache">server-cache</a></p></td>
<td><p>Module used to cache server information, such as DNS results.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="FetchHTTP_sotimeout-ms">sotimeout-ms</a></p></td>
<td><p>If a socket is unresponsive for this number of milliseconds, give up on that connects/read.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_timeout-seconds">timeout-seconds</a></p></td>
<td><p>If the fetch is not completed in this number of seconds, even if it is making progress, give up.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="FetchHTTP_trust-level">trust-level</a></p></td>
<td><p>SSL certificate trust level.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="FetchHTTP_user-agent-provider">user-agent-provider</a></p></td>
<td><p>Provides the user-agent and from header.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
