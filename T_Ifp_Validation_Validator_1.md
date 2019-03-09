# Validator(*T*) Class
 

Base class for validators. Those validators usually don't perform validations on there own but delegate the validation to one or more <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a> objects. These <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a> objects perform a single isolated validation and the Validator(T) collects the single <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> and wrap them in a <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ifp.Validation.Validator(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ifp_Validation_RuleBasedValidator_1">Ifp.Validation.RuleBasedValidator(T)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ifp_Validation_SubCollectionValidator_2">Ifp.Validation.SubCollectionValidator(T, U)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_Ifp_Validation_ValidatorCombiner_1">Ifp.Validation.ValidatorCombiner(T)</a><br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public abstract class Validator<T> : IValidator<T>

```

**VB**<br />
``` VB
Public MustInherit Class Validator(Of T)
	Implements IValidator(Of T)
```

**C++**<br />
``` C++
generic<typename T>
public ref class Validator abstract : IValidator<T>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type Validator<'T> =  
    class
        interface IValidator<'T>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to validate.</dd></dl>&nbsp;
The Validator(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ifp_Validation_Validator_1__ctor">Validator(T)</a></td><td>
Initializes a new instance of the Validator(T) class</td></tr></table>&nbsp;
<a href="#validator(*t*)-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_Validator_1_Validate">Validate</a></td><td>
Validate an object and return the <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> objects wrapped in a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.</td></tr></table>&nbsp;
<a href="#validator(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />