# ValidationSeverity ClassValidationSeverity is the base class for the description of the <a href="P_Ifp_Validation_ValidationOutcome_Severity">Severity</a> of a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>. The severity describes how fatal the result of a validation is. There are four predefined severity levels, but you can also create your own by inheriting from this class. The predefined severity levels are
&nbsp;<dl><dt><a href="P_Ifp_Validation_ValidationSeverity_Success">Success</a></dt><dd>The validation was successful (e.g. A required field was filled).</dd><dt><a href="P_Ifp_Validation_ValidationSeverity_Information">Information</a></dt><dd>The validation was successful but the user should be informed about problems that were found during the validation (e.g. The birth date you entered indicates that you are under age. You will not be able to use our payed services.)</dd><dt><a href="P_Ifp_Validation_ValidationSeverity_Warning">Warning</a></dt><dd>The validation found a violation that might be a problem. The user should decide whether he wants to continue or cancel the process (e.g. The item you purchased are overweight. Additional shipping charges apply.)</dd><dt><a href="P_Ifp_Validation_ValidationSeverity_Error">Error</a></dt><dd>The validation failed. The error is reported to the user and the process is canceled. (e.g. The email address you entered is invalid.)</dd></dl>

## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ifp.Validation.ValidationSeverity<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ifp_Validation_ValidationSeverity_ErrorSeverity">Ifp.Validation.ValidationSeverity.ErrorSeverity</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ifp_Validation_ValidationSeverity_InformationSeverity">Ifp.Validation.ValidationSeverity.InformationSeverity</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ifp_Validation_ValidationSeverity_SuccessSeverity">Ifp.Validation.ValidationSeverity.SuccessSeverity</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ifp_Validation_ValidationSeverity_WarningSeverity">Ifp.Validation.ValidationSeverity.WarningSeverity</a><br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public abstract class ValidationSeverity : IComparable<ValidationSeverity>
```

**VB**<br />
``` VB
Public MustInherit Class ValidationSeverity
	Implements IComparable(Of ValidationSeverity)
```

**C++**<br />
``` C++
public ref class ValidationSeverity abstract : IComparable<ValidationSeverity^>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ValidationSeverity =  
    class
        interface IComparable<ValidationSeverity>
    end
```

The ValidationSeverity type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ifp_Validation_ValidationSeverity__ctor">ValidationSeverity</a></td><td>
Initializes a new instance of the ValidationSeverity class</td></tr></table>&nbsp;
<a href="#validationseverity-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_AllowsCancel">AllowsCancel</a></td><td>
If `true` the process can be canceled by the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_CausesCancel">CausesCancel</a></td><td>
If `true` the process will be canceled in any case.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ifp_Validation_ValidationSeverity_Error">Error</a></td><td>
One of the default severities. Returns a instance of <a href="T_Ifp_Validation_ValidationSeverity_ErrorSeverity">ValidationSeverity.ErrorSeverity</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ifp_Validation_ValidationSeverity_Information">Information</a></td><td>
One of the default severities. Returns a instance of <a href="T_Ifp_Validation_ValidationSeverity_InformationSeverity">ValidationSeverity.InformationSeverity</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a></td><td>
If `true` the severity will be treated as an error and will be presented to the user. This is true for all severities except <a href="P_Ifp_Validation_ValidationSeverity_Success">Success</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_SeverityAsNumber">SeverityAsNumber</a></td><td>
Returns a number to allow comparison between validation severities. This number is used by the <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> to calculate the <a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a> by looking for the highest severity of all <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ifp_Validation_ValidationSeverity_Success">Success</a></td><td>
One of the default severities. Returns a instance of <a href="T_Ifp_Validation_ValidationSeverity_SuccessSeverity">ValidationSeverity.SuccessSeverity</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ifp_Validation_ValidationSeverity_Warning">Warning</a></td><td>
One of the default severities. Returns a instance of <a href="T_Ifp_Validation_ValidationSeverity_WarningSeverity">ValidationSeverity.WarningSeverity</a>.</td></tr></table>&nbsp;
<a href="#validationseverity-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSeverity_CompareTo">CompareTo</a></td><td>
Implements <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable(T)</a>. Compares two ValidationSeverity objects by delegating to <a href="P_Ifp_Validation_ValidationSeverity_SeverityAsNumber">SeverityAsNumber</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
<a href="#validationseverity-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />