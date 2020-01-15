We extract events from written text using the rule-based event extraction framework Odin (for details, see https://github.com/clulab/processors/wiki/ODIN-(Open-Domain-INformer). Extracted events are stored as Mentions, Scala objects that contain all the essential information about the event, including the text of the mention, the trigger<sup>+</sup> (if present), the arguments, and more. The number of arguments in each mention depends on the type of event extracted. The relations and events currently extracted are summarized in the table below:

<table>
  <tr>
    <th colspan=4>Scala</th>
  </tr>
  <tr>
    <th colspan=4>Mention</th>
  </tr>
  <tr>
    <th>Class</th>
    <th>Trigger<sup>+</sup></th>
    <th>Arguments</th>
    <th>Label</th>
  </tr>
  <tr>
    <td>Relation<br>Event</td>
    <td>TextBound</td>
    <td>Variable<br>Definition</td>
    <td>Definition</td>
  </tr>
  <tr>
    <td>Relation<br>Event</td>
    <td>TextBound</td>
    <td>Variable<br>Unit</td>
    <td>Unit</td>
  </tr>
  <tr>
    <td>Relation<br>Event</td>
    <td>TextBound</td>
    <td>Variable<br>Value</td>
    <td>Parameter Setting</td>
  </tr>
  <tr>
    <td>Relation<br>Event</td>
    <td>TextBound</td>
    <td>Variable<br>ValueMost<br>ValueLeast</td>
    <td>Parameter Setting Interval</td>
  </tr>

</table>
<sup>+</sup> A trigger is a word or a phrase that is used in a rule-based system to identify an event.