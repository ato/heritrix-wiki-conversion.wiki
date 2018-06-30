# FixupQueryStr

Fixup the question mark that leads off the query string. This rule
returns 'http://www.archive.org/index.html' if passed
'http://www.archive.org/index.html?'. It will also strip '?&' if '?&' is
all that comprises the query string. Also strips extraneous leading '&':
Returns 'http://archive.org/index.html?x=y if passed
'http://archive.org/index.html?&x=y. Will also strip '&' if last thing
in query string. Operates on all schemes. This is a good rule to run
toward the end of canonicalization processing.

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
<td><p>enabled</p></td>
<td><p>Whether or not this rule is enabled.</p></td>
<td><p>2.0.0</p></td>
</tr>
</tbody>
</table>
