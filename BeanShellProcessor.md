# BeanShellProcessor

BeanShellProcessor. Runs the BeanShell script source (supplied directly
or via a file path) against the current URI. Source should define a
script method 'process(curi)' which will be passed the current CrawlURI.
The script may also access this BeanShellProcessor via the 'self'
variable and the CrawlController via the 'controller' variable.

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
<td><p>isolate-threads</p></td>
<td><p>Whether each ToeThread should get its own independent script context, or they should share synchronized access to one context.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="even">
<td><p>manager</p></td>
<td><p>The SheetManager used to configure this crawl.</p></td>
<td><p>2.0.0</p></td>
</tr>
<tr class="odd">
<td><p>script-file</p></td>
<td><p>BeanShell script file.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
