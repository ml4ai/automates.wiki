We extract events from written text using the rule-based event extraction framework Odin (for details, see https://github.com/clulab/processors/wiki/ODIN-(Open-Domain-INformer). Extracted events are stored as Mentions, Scala objects that contain all the essential information about the event, including the text of the mention, the trigger<sup>+</sup> (if present), the arguments, and more. The number of arguments in each mention depends on the type of event extracted. The relations and events currently extracted are summarized in the table below:

<table>

  <tr>
    <th colspan=4>Mentions</th>
  </tr>
  <tr>
    <th>Relation Label</th>
    <th>Arguments</th>
    <th>Example</th>
    
  </tr>
  <tr>
    <td>Definition</td>
    <td>variable<br>definition</td>
    <td><img src="https://github.com/ml4ai/automates/blob/master/documentation/wiki_images/DefinitionExample.png" alt="Definition Image" width="450"/></td>


    
  </tr>
  <tr>
    <td>Unit</td>
    <td>variable<br>unit</td>
     <td><img src="https://github.com/ml4ai/automates/blob/master/documentation/wiki_images/UnitExample.png" alt="Unit Image" width="350"/></td>
  </tr>
  <tr>
    <td>Parameter Setting</td>
    <td>variable<br>value</td>
    <td><img src="https://github.com/ml4ai/automates/blob/master/documentation/wiki_images/ParamSettingExample.png" alt="Parameter Setting Image" width="800"/></td>
  </tr>
  <tr>
    <td>Parameter Setting Interval</td>
    <td>variable<br>valueMost<br>valueLeast</td>
    <td><img src="https://github.com/ml4ai/automates/blob/master/documentation/wiki_images/ParamSettingIntervalExample.png" alt="Parameter Setting Interval Image" width="700"/></td>
  </tr>

  </tr>

</table>
<sup>+</sup> A trigger is a word or a phrase that is used in a rule-based system to identify an event.

