# ValidationRule(*T*) Class
 

The base class for implementing the validation logic. <a href="M_Ifp_Validation_ValidationRule_1_ValidateObject">ValidateObject(T)</a> must be implemented with the validation logic.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ifp.Validation.ValidationRule(T)<br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public abstract class ValidationRule<T> : IValidationRule<T>

```

**VB**<br />
``` VB
Public MustInherit Class ValidationRule(Of T)
	Implements IValidationRule(Of T)
```

**C++**<br />
``` C++
generic<typename T>
public ref class ValidationRule abstract : IValidationRule<T>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type ValidationRule<'T> =  
    class
        interface IValidationRule<'T>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to validate.</dd></dl>&nbsp;
The ValidationRule(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ifp_Validation_ValidationRule_1__ctor">ValidationRule(T)</a></td><td>
Initializes a new instance of the ValidationRule(T) class</td></tr></table>&nbsp;
<a href="#validationrule(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationRule_1_CausesValidationProcessToStop">CausesValidationProcessToStop</a></td><td>
Returns always false. Override this property and return true if the <a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T)</a> should not proceed validation tests in case this validation rule returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> with <a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a>. This is useful to prevent further processing of rules in cases where all the following rules will also fail. A typical use case is a check for `objectToValidate == null`.</td></tr></table>&nbsp;
<a href="#validationrule(*t*)-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_Ifp_Validation_ValidationRule_1_ValidateObject">ValidateObject</a></td><td>
Checks the *objectToValidate* and returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.</td></tr></table>&nbsp;
<a href="#validationrule(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Ifp_Validation_ValidationSummaryBuilderExtensions_ToValidator__1">ToValidator(T)</a></td><td>
Converts a <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a> into an <a href="T_Ifp_Validation_IValidator_1">IValidator(T)</a>.
 (Defined by <a href="T_Ifp_Validation_ValidationSummaryBuilderExtensions">ValidationSummaryBuilderExtensions</a>.)</td></tr></table>&nbsp;
<a href="#validationrule(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />