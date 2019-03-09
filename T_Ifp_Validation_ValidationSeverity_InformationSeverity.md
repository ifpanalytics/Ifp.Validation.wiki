# ValidationSeverity.InformationSeverity Class
 

A default severity. The ValidationSeverity.InformationSeverity indicates that an object conforms to a validation rule, but the user should be informed about something.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Ifp_Validation_ValidationSeverity">Ifp.Validation.ValidationSeverity</a><br />&nbsp;&nbsp;&nbsp;&nbsp;Ifp.Validation.ValidationSeverity.InformationSeverity<br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public class InformationSeverity : ValidationSeverity
```

**VB**<br />
``` VB
Public Class InformationSeverity
	Inherits ValidationSeverity
```

**C++**<br />
``` C++
public ref class InformationSeverity : public ValidationSeverity
```

**F#**<br />
``` F#
type InformationSeverity =  
    class
        inherit ValidationSeverity
    end
```

The ValidationSeverity.InformationSeverity type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSeverity_InformationSeverity__ctor">ValidationSeverity.InformationSeverity</a></td><td>
Initializes a new instance of the ValidationSeverity.InformationSeverity class</td></tr></table>&nbsp;
<a href="#validationseverity.informationseverity-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_InformationSeverity_AllowsCancel">AllowsCancel</a></td><td>
Returns `false`. The user should only be informed. To allow cancellation use <a href="T_Ifp_Validation_ValidationSeverity_WarningSeverity">ValidationSeverity.WarningSeverity</a> instead.
 (Overrides <a href="P_Ifp_Validation_ValidationSeverity_AllowsCancel">ValidationSeverity.AllowsCancel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_InformationSeverity_CausesCancel">CausesCancel</a></td><td>
Returns `false`. Information allows continuation of the process.
 (Overrides <a href="P_Ifp_Validation_ValidationSeverity_CausesCancel">ValidationSeverity.CausesCancel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a></td><td>
If `true` the severity will be treated as an error and will be presented to the user. This is true for all severities except <a href="P_Ifp_Validation_ValidationSeverity_Success">Success</a>.
 (Inherited from <a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_InformationSeverity_SeverityAsNumber">SeverityAsNumber</a></td><td>
Returns `10`.
 (Overrides <a href="P_Ifp_Validation_ValidationSeverity_SeverityAsNumber">ValidationSeverity.SeverityAsNumber</a>.)</td></tr></table>&nbsp;
<a href="#validationseverity.informationseverity-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidationSeverity_CompareTo">CompareTo</a></td><td>
Implements <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable(T)</a>. Compares two <a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity</a> objects by delegating to <a href="P_Ifp_Validation_ValidationSeverity_SeverityAsNumber">SeverityAsNumber</a>.
 (Inherited from <a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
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
<a href="#validationseverity.informationseverity-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />