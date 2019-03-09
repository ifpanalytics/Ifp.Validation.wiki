# ValidationOutcomeWithMessage Class
 

A base class for <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> types with an error message.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Ifp_Validation_ValidationOutcome">Ifp.Validation.ValidationOutcome</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Ifp.Validation.ValidationOutcomeWithMessage<br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public abstract class ValidationOutcomeWithMessage : ValidationOutcome
```

**VB**<br />
``` VB
Public MustInherit Class ValidationOutcomeWithMessage
	Inherits ValidationOutcome
```

**C++**<br />
``` C++
public ref class ValidationOutcomeWithMessage abstract : public ValidationOutcome
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ValidationOutcomeWithMessage =  
    class
        inherit ValidationOutcome
    end
```

The ValidationOutcomeWithMessage type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationOutcomeWithMessage__ctor">ValidationOutcomeWithMessage</a></td><td>
Constructor taking the <a href="P_Ifp_Validation_ValidationOutcomeWithMessage_ErrorMessage">ErrorMessage</a>.</td></tr></table>&nbsp;
<a href="#validationoutcomewithmessage-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationOutcomeWithMessage_ErrorMessage">ErrorMessage</a></td><td>
The <a href="P_Ifp_Validation_ValidationOutcomeWithMessage_ErrorMessage">ErrorMessage</a> given by the constructor <a href="M_Ifp_Validation_ValidationOutcomeWithMessage__ctor">ValidationOutcomeWithMessage(String)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationOutcome_Severity">Severity</a></td><td>
A constant <a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity</a> for the concrete <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.
 (Inherited from <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.)</td></tr></table>&nbsp;
<a href="#validationoutcomewithmessage-class">Back to Top</a>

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
<a href="#validationoutcomewithmessage-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Ifp_Validation_ValidationSummaryBuilderExtensions_ToSummary">ToSummary</a></td><td>
Converts a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> to a <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a>.
 (Defined by <a href="T_Ifp_Validation_ValidationSummaryBuilderExtensions">ValidationSummaryBuilderExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Ifp_Validation_ValidationSummaryBuilderExtensions_ToSummaryBuilder">ToSummaryBuilder</a></td><td>
Converts a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> to a <a href="T_Ifp_Validation_ValidationSummaryBuilder">ValidationSummaryBuilder</a>.
 (Defined by <a href="T_Ifp_Validation_ValidationSummaryBuilderExtensions">ValidationSummaryBuilderExtensions</a>.)</td></tr></table>&nbsp;
<a href="#validationoutcomewithmessage-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />