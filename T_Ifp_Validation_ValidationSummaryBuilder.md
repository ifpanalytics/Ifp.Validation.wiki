# ValidationSummaryBuilder Class
 

A helper class that allows to build a validation summary step by step. The <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> can not be changed after construction. The ValidationSummaryBuilder can be used to collect several <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> or <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> objects and append them to a new <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ifp.Validation.ValidationSummaryBuilder<br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public class ValidationSummaryBuilder
```

**VB**<br />
``` VB
Public Class ValidationSummaryBuilder
```

**C++**<br />
``` C++
public ref class ValidationSummaryBuilder
```

**F#**<br />
``` F#
type ValidationSummaryBuilder =  class end
```

The ValidationSummaryBuilder type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSummaryBuilder__ctor">ValidationSummaryBuilder</a></td><td>
Constructs the ValidationSummaryBuilder.</td></tr></table>&nbsp;
<a href="#validationsummarybuilder-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Ifp_Validation_ValidationSummaryBuilder_ValidationOutcomes">ValidationOutcomes</a></td><td>
The list of <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.</td></tr></table>&nbsp;
<a href="#validationsummarybuilder-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSummaryBuilder_Append_1">Append(ValidationOutcome)</a></td><td>
Appends a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> to the builder.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSummaryBuilder_Append">Append(FailureSeverity, String)</a></td><td>
Appends a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>, that will be build from the parameters.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSummaryBuilder_ToSummary">ToSummary</a></td><td>
Returns the <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> out of the appended <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> objects.</td></tr></table>&nbsp;
<a href="#validationsummarybuilder-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />