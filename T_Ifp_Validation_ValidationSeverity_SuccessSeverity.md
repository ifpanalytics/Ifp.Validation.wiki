# ValidationSeverity.SuccessSeverity Class
 

A default severity. The ValidationSeverity.SuccessSeverity indicates that an object conforms to a validation rule.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Ifp_Validation_ValidationSeverity">Ifp.Validation.ValidationSeverity</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Ifp.Validation.ValidationSeverity.SuccessSeverity<br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public sealed class SuccessSeverity : ValidationSeverity
```

**VB**<br />
``` VB
Public NotInheritable Class SuccessSeverity
	Inherits ValidationSeverity
```

**C++**<br />
``` C++
public ref class SuccessSeverity sealed : public ValidationSeverity
```

**F#**<br />
``` F#
[<SealedAttribute>]
type SuccessSeverity =  
    class
        inherit ValidationSeverity
    end
```

The ValidationSeverity.SuccessSeverity type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSeverity_SuccessSeverity__ctor">ValidationSeverity.SuccessSeverity</a></td><td>
Initializes a new instance of the ValidationSeverity.SuccessSeverity class</td></tr></table>&nbsp;
<a href="#validationseverity.successseverity-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_SuccessSeverity_AllowsCancel">AllowsCancel</a></td><td>
Returns `false`. Should be ignored because <a href="P_Ifp_Validation_ValidationSeverity_SuccessSeverity_IsAnError">IsAnError</a> is `false`.
 (Overrides <a href="P_Ifp_Validation_ValidationSeverity_AllowsCancel">ValidationSeverity.AllowsCancel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_SuccessSeverity_CausesCancel">CausesCancel</a></td><td>
Returns `false`. Should be ignored because <a href="P_Ifp_Validation_ValidationSeverity_SuccessSeverity_IsAnError">IsAnError</a> is `false`.
 (Overrides <a href="P_Ifp_Validation_ValidationSeverity_CausesCancel">ValidationSeverity.CausesCancel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_SuccessSeverity_IsAnError">IsAnError</a></td><td>
Returns `false` indicating a validation success.
 (Overrides <a href="P_Ifp_Validation_ValidationSeverity_IsAnError">ValidationSeverity.IsAnError</a>.)</td></tr></table>&nbsp;
<a href="#validationseverity.successseverity-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSeverity_CompareTo">CompareTo</a></td><td>
Implements <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable(T)</a>. Compares two <a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity</a> objects by delegating to <a href="P_Ifp_Validation_ValidationSeverity_SeverityAsNumber">SeverityAsNumber</a>.
 (Inherited from <a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#validationseverity.successseverity-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />