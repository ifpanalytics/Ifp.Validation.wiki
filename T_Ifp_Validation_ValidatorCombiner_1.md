# ValidatorCombiner(*T*) Class
 

An <a href="T_Ifp_Validation_IValidator_1">IValidator(T)</a> which combines the <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> of other <a href="T_Ifp_Validation_IValidator_1">IValidator(T)</a>s.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Ifp_Validation_Validator_1">Ifp.Validation.Validator</a>(*T*)<br />&nbsp;&nbsp;&nbsp;&nbsp;Ifp.Validation.ValidatorCombiner(T)<br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public class ValidatorCombiner<T> : Validator<T>, 
	IValidator<T>

```

**VB**<br />
``` VB
Public Class ValidatorCombiner(Of T)
	Inherits Validator(Of T)
	Implements IValidator(Of T)
```

**C++**<br />
``` C++
generic<typename T>
public ref class ValidatorCombiner : public Validator<T>, 
	IValidator<T>
```

**F#**<br />
``` F#
type ValidatorCombiner<'T> =  
    class
        inherit Validator<'T>
        interface IValidator<'T>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to validate</dd></dl>&nbsp;
The ValidatorCombiner(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidatorCombiner_1__ctor">ValidatorCombiner(T)(IValidator(T)[])</a></td><td>
Constructs an <a href="T_Ifp_Validation_IValidator_1">IValidator(T)</a> that combines the <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> of the *validators* in the given order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidatorCombiner_1__ctor_1">ValidatorCombiner(T)(IEnumerable(IValidator(T)))</a></td><td>
Constructs an <a href="T_Ifp_Validation_IValidator_1">IValidator(T)</a> that combines the <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> of the *validators* in the given order.</td></tr></table>&nbsp;
<a href="#validatorcombiner(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Ifp_Validation_ValidatorCombiner_1_Validators">Validators</a></td><td>
The collection of validators that get combined.</td></tr></table>&nbsp;
<a href="#validatorcombiner(*t*)-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_ValidatorCombiner_1_Validate">Validate</a></td><td>
Validates *objectToValidate* by calling <a href="M_Ifp_Validation_IValidator_1_Validate">Validate(T)</a> of all <a href="P_Ifp_Validation_ValidatorCombiner_1_Validators">Validators</a> and combining their <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a>.
 (Overrides <a href="M_Ifp_Validation_Validator_1_Validate">Validator(T).Validate(T)</a>.)</td></tr></table>&nbsp;
<a href="#validatorcombiner(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />