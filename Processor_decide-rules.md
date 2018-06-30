# Processor decide-rules

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Module Name:</strong></p></td>
<td><p><a href="Processor" class="uri">Processor</a></p></td>
</tr>
<tr class="even">
<td><p><strong>Setting Name:</strong></p></td>
<td><p>decide-rules</p></td>
</tr>
<tr class="odd">
<td><p><strong>Setting Type:</strong></p></td>
<td><p>DecideRuleSequence</p></td>
</tr>
<tr class="even">
<td><p><strong>Available Since:</strong></p></td>
<td><p>2.0</p></td>
</tr>
</tbody>
</table>

The decide-rules setting of a [Processor](Processor) determines whether
or not that processor actually runs for a given URI. The decide-rules
are only considered if the [enabled](Processor_enabled) setting
evaluates to true for a given. If the decide-rules evaluate to REJECT
for a given URI, then the processor will not run for that URI. If the
decide-rules evaluate to ACCEPT or to PASS, then the processor will run
for that URI.

By default, decide-rules evaluates to a DecideRuleSequence with an empty
list of [DecideRule](DecideRule) children. In other words, the default
decide-rules will always evaluate to PASS, and so by default Processors
will run for every URI.
