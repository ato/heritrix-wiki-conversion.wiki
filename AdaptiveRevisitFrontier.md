# AdaptiveRevisitFrontier

AdaptiveRevisitFrontier. EXPERIMENTAL Frontier that will repeatedly
visit all encountered URIs. Wait time between visits is configurable and
is determined by seperate Processor(s). See WaitEvaluators. See
documentation for ARFrontier limitations.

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
<td><p><a href="AdaptiveRevisitFrontier_bdb">bdb</a></p></td>
<td><p>The bdb module to use for the frontier.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AdaptiveRevisitFrontier_controller">controller</a></p></td>
<td><p>The crawl controller.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AdaptiveRevisitFrontier_delay-factor">delay-factor</a></p></td>
<td><p>How many multiples of last fetch elapsed time to wait before recontacting same server</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AdaptiveRevisitFrontier_dir">dir</a></p></td>
<td><p>The directory used by the frontier.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AdaptiveRevisitFrontier_force-queue-assignment">force-queue-assignment</a></p></td>
<td><p>Queue assignment to force on CrawlURIs.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AdaptiveRevisitFrontier_host-valence">host-valence</a></p></td>
<td><p>Maximum simultaneous requests in process to a host (queue)</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AdaptiveRevisitFrontier_logger-module">logger-module</a></p></td>
<td><p>The logger module used during the crawl.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AdaptiveRevisitFrontier_max-delay-ms">max-delay-ms</a></p></td>
<td><p>Never wait more than this long, regardless of multiple</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AdaptiveRevisitFrontier_max-retries">max-retries</a></p></td>
<td><p>Maximum times to emit a CrawlURI without final disposition</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AdaptiveRevisitFrontier_min-delay-ms">min-delay-ms</a></p></td>
<td><p>Always wait this long after one completion before recontacting same server, regardless of multiple</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AdaptiveRevisitFrontier_preference-embed-hops">preference-embed-hops</a></p></td>
<td><p>Number of hops of embeds (ERX) to bump to front of host queue</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AdaptiveRevisitFrontier_queue-ignore-www">queue-ignore-www</a></p></td>
<td><p>Should the queue assignment ignore www in hostnames, effectively stripping them away.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AdaptiveRevisitFrontier_retry-delay">retry-delay</a></p></td>
<td><p>For retryable problems, seconds to wait before a retry</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AdaptiveRevisitFrontier_seeds">seeds</a></p></td>
<td><p>The seeds module used to prepare the seeds for crawling.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AdaptiveRevisitFrontier_server-cache">server-cache</a></p></td>
<td><p>The server cache used during the crawl.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AdaptiveRevisitFrontier_uri-canonicalization-rules">uri-canonicalization-rules</a></p></td>
<td><p>The canonicalization rules used during the crawl.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AdaptiveRevisitFrontier_uri-uniq-filter">uri-uniq-filter</a></p></td>
<td><p>The UriUniqFilter implementation used to determine if a URI has already been fetched.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
