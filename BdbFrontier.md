# BdbFrontier

A Frontier using BerkeleyDB Java Edition databases for persistence to
disk.

For more information on budgets, see [Frontier queue
budgets](Frontier_queue_budgets).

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
<td><p><a href="WorkQueueFrontier_balance-replenish-amount">balance-replenish-amount</a></p></td>
<td><p>amount to replenish budget on each activation (duty cycle)</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="BdbFrontier_bdb">bdb</a></p></td>
<td><p>The bdb module to use for the frontier.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_controller">controller</a></p></td>
<td><p>The crawl controller using this Frontier.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="WorkQueueFrontier_cost-policy">cost-policy</a></p></td>
<td><p>cost assignment policy to use.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_delay-factor">delay-factor</a></p></td>
<td><p>How many multiples of last fetch elapsed time to wait before recontacting same server.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="BdbFrontier_dump-pending-at-close">dump-pending-at-close</a></p></td>
<td><p>If true, dump all URIs waiting in queues to crawl.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="WorkQueueFrontier_error-penalty-amount">error-penalty-amount</a></p></td>
<td><p>whether to hold queues INACTIVE until needed for throughput</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AbstractFrontier_force-queue-assignment">force-queue-assignment</a></p></td>
<td><p>queue assignment to force onto CrawlURIs; intended to be overridden</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="WorkQueueFrontier_hold-queues">hold-queues</a></p></td>
<td><p>whether to hold queues INACTIVE until needed for throughput</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AbstractFrontier_inbound-queue-multiple">inbound-queue-multiple</a></p></td>
<td><p>Capacity of the inbound queue carrying updates to the frontier thread from other threads, as a multiple of the outbound queue capacity.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_logger-module">logger-module</a></p></td>
<td><p>The logger module of the crawl; used to log various error conditions.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AbstractFrontier_manager">manager</a></p></td>
<td><p>The sheet manager used to configure this BdbFrontier.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_max-delay-ms">max-delay-ms</a></p></td>
<td><p>never wait more than this long, regardless of multiple</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AbstractFrontier_max-per-host-bandwidth-usage-kb-sec">max-per-host-bandwidth-usage-kb-sec</a></p></td>
<td><p>maximum per-host bandwidth usage</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_max-retries">max-retries</a></p></td>
<td><p>maximum times to emit a CrawlURI without final disposition</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AbstractFrontier_min-delay-ms">min-delay-ms</a></p></td>
<td><p>always wait this long after one completion before recontacting same server, regardless of multiple</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_outbound-queue-capacity">outbound-queue-capacity</a></p></td>
<td><p>Capacity of the outbound queue carrying eligible URIs from the frontier thread to the worker ToeThreads.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="WorkQueueFrontier_precedence-floor">precedence-floor</a></p></td>
<td><p>URI queues with a precedence value equal or greater than this number will not be consulted for URIs to crawl</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_preference-embed-hops">preference-embed-hops</a></p></td>
<td><p>number of hops of embeds (ERX) to bump to front of host queue</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AbstractFrontier_queue-assignment-policy">queue-assignment-policy</a></p></td>
<td><p>The queue assignment policy to use.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="WorkQueueFrontier_queue-precedence-policy">queue-precedence-policy</a></p></td>
<td><p>queue precedence policy to use (assigns integer precedence values to URI queues; lower numbers are of higher precedence)</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="WorkQueueFrontier_queue-total-budget">queue-total-budget</a></p></td>
<td><p>total expenditure to allow a queue before 'retiring' it</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_recovery-dir">recovery-dir</a></p></td>
<td><p>The directory that the ignored seeds report and the recovery log will live in.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AbstractFrontier_recovery-log-enabled">recovery-log-enabled</a></p></td>
<td><p>Recover log on or off attribute.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_retry-delay-seconds">retry-delay-seconds</a></p></td>
<td><p>for retryable problems, seconds to wait before a retry</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AbstractFrontier_rules">rules</a></p></td>
<td><p>The list of canonicalization rules to apply to URIs before making decisions about them.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_scope">scope</a></p></td>
<td><p>The decide rule used to determine whether or not URIs are in the scope of the crawl.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AbstractFrontier_scratch-dir">scratch-dir</a></p></td>
<td><p>The directory where temporary files will be written.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_seeds">seeds</a></p></td>
<td><p>The seeds module used to prepare the seeds for crawling.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AbstractFrontier_server-cache">server-cache</a></p></td>
<td><p>The server cache to use for the frontier.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="WorkQueueFrontier_snooze-long-ms">snooze-long-ms</a></p></td>
<td><p>When a snooze target for a queue is longer than this amount, the queue will be &quot;long snoozed&quot; instead of &quot;short snoozed&quot;.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="AbstractFrontier_source-tag-seeds">source-tag-seeds</a></p></td>
<td><p>Whether to tag seeds with their own URI as a heritable 'source' String, which will be carried-forward to all URIs discovered on paths originating from that seed.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="AbstractFrontier_total-bandwidth-usage-kb-sec">total-bandwidth-usage-kb-sec</a></p></td>
<td><p>maximum overall bandwidth usage</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p><a href="WorkQueueFrontier_uri-precedence-policy">uri-precedence-policy</a></p></td>
<td><p>URI precedence assignment policy to use (assigns integer precedence values to individual URIs; lower numbers are higher precedence)</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p><a href="WorkQueueFrontier_uri-uniq-filter">uri-uniq-filter</a></p></td>
<td><p>The UriUniqFilter to use.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
