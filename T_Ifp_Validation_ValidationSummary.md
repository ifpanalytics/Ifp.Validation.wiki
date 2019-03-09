# ValidationSummary Class
 

A container for one or more <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> objects. The ValidationSummary is usually produced by a <a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T)</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ifp.Validation.ValidationSummary<br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public class ValidationSummary
```

**VB**<br />
``` VB
Public Class ValidationSummary
```

**C++**<br />
``` C++
public ref class ValidationSummary
```

**F#**<br />
``` F#
type ValidationSummary =  class end
```

The ValidationSummary type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSummary__ctor">ValidationSummary()</a></td><td>
Constructs an empty ValidationSummary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSummary__ctor_1">ValidationSummary(ValidationOutcome[])</a></td><td>
Constructs a new ValidationSummary out of other ValidationSummary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSummary__ctor_3">ValidationSummary(IEnumerable(ValidationOutcome))</a></td><td>
Constructs a new ValidationSummary out of other ValidationSummary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSummary__ctor_2">ValidationSummary(ValidationSummary[])</a></td><td>
Constructs a new ValidationSummary out of other ValidationSummary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSummary__ctor_4">ValidationSummary(IEnumerable(ValidationSummary))</a></td><td>
Constructs a new ValidationSummary out of other ValidationSummary.</td></tr></table>&nbsp;
<a href="#validationsummary-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a></td><td>
Return the most severe of all <a href="P_Ifp_Validation_ValidationOutcome_Severity">Severity</a>. The severity is ordered by <a href="P_Ifp_Validation_ValidationSeverity_SeverityAsNumber">SeverityAsNumber</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSummary_ValidationFailures">ValidationFailures</a></td><td>
Returns all <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> objects that are errors (ValidationOutcomes with <a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a>)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSummary_ValidationOutcomes">ValidationOutcomes</a></td><td>
Returns all <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> objects.</td></tr></table>&nbsp;
<a href="#validationsummary-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#validationsummary-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br /><a href="T_Ifp_Validation_ValidationSummaryBuilder">Ifp.Validation.ValidationSummaryBuilder</a><br /><a href="M_Ifp_Validation_ValidationSummaryBuilderExtensions_ToSummary">ValidationSummaryBuilderExtensions.ToSummary(ValidationOutcome)</a><br />