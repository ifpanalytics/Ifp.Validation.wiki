# ValidationOutcome Class
 

Abstract base class for Validation outcomes returned by <a href="M_Ifp_Validation_IValidationRule_1_ValidateObject">ValidateObject(T)</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ifp.Validation.ValidationOutcome<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ifp_Validation_ValidationOutcomeWithMessage">Ifp.Validation.ValidationOutcomeWithMessage</a><br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public abstract class ValidationOutcome
```

**VB**<br />
``` VB
Public MustInherit Class ValidationOutcome
```

**C++**<br />
``` C++
public ref class ValidationOutcome abstract
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ValidationOutcome =  class end
```

The ValidationOutcome type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ifp_Validation_ValidationOutcome__ctor">ValidationOutcome</a></td><td>
Initializes a new instance of the ValidationOutcome class</td></tr></table>&nbsp;
<a href="#validationoutcome-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationOutcome_Severity">Severity</a></td><td>
A constant <a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity</a> for the concrete ValidationOutcome.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ifp_Validation_ValidationOutcome_Success">Success</a></td><td>
The static property to indicate a successful passing of a validation rule. Use this value to return success from <a href="M_Ifp_Validation_ValidationRule_1_ValidateObject">ValidateObject(T)</a>.</td></tr></table>&nbsp;
<a href="#validationoutcome-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_Ifp_Validation_ValidationOutcome_Failure">Failure</a></td><td>
Static factory method for predefined ValidationOutcome types. The predefined outcomes are described by the <a href="T_Ifp_Validation_FailureSeverity">FailureSeverity</a> enum.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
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
<a href="#validationoutcome-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Ifp_Validation_ValidationSummaryBuilderExtensions_ToSummary">ToSummary</a></td><td>
Converts a ValidationOutcome to a <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a>.
 (Defined by <a href="T_Ifp_Validation_ValidationSummaryBuilderExtensions">ValidationSummaryBuilderExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Ifp_Validation_ValidationSummaryBuilderExtensions_ToSummaryBuilder">ToSummaryBuilder</a></td><td>
Converts a ValidationOutcome to a <a href="T_Ifp_Validation_ValidationSummaryBuilder">ValidationSummaryBuilder</a>.
 (Defined by <a href="T_Ifp_Validation_ValidationSummaryBuilderExtensions">ValidationSummaryBuilderExtensions</a>.)</td></tr></table>&nbsp;
<a href="#validationoutcome-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />