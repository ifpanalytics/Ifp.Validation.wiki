# SubCollectionValidator(*T*, *U*) Class
 

Validates an object of type *T* by applying <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a>s to a collection that is accessible from *T*. The rules that get applied are of the underlying type of the collection accessed.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_Ifp_Validation_Validator_1">Ifp.Validation.Validator</a>(*T*)<br />&nbsp;&nbsp;&nbsp;&nbsp;Ifp.Validation.SubCollectionValidator(T, U)<br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public class SubCollectionValidator<T, U> : Validator<T>, 
	IValidator<T>

```

**VB**<br />
``` VB
Public Class SubCollectionValidator(Of T, U)
	Inherits Validator(Of T)
	Implements IValidator(Of T)
```

**C++**<br />
``` C++
generic<typename T, typename U>
public ref class SubCollectionValidator : public Validator<T>, 
	IValidator<T>
```

**F#**<br />
``` F#
type SubCollectionValidator<'T, 'U> =  
    class
        inherit Validator<'T>
        interface IValidator<'T>
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type to validate</dd><dt>U</dt><dd>The underlying type of the collection that is accessible from *T*</dd></dl>&nbsp;
The SubCollectionValidator(T, U) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_SubCollectionValidator_2__ctor">SubCollectionValidator(T, U)</a></td><td>
Constructs a SubCollectionValidator(T, U) by taking a *selector* the returns a collection from an object of type *T* and some <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a>s for the underlying type of the collection.</td></tr></table>&nbsp;
<a href="#subcollectionvalidator(*t*,-*u*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Ifp_Validation_SubCollectionValidator_2_Selector">Selector</a></td><td>
A <a href="P_Ifp_Validation_SubCollectionValidator_2_Selector">Selector</a> function that takes an object *T* and returns a collection *U*.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Ifp_Validation_SubCollectionValidator_2_Validator">Validator</a></td><td>
The validator that is applied to each element of the collection returned by <a href="P_Ifp_Validation_SubCollectionValidator_2_Selector">Selector</a>.</td></tr></table>&nbsp;
<a href="#subcollectionvalidator(*t*,-*u*)-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_SubCollectionValidator_2_Validate">Validate</a></td><td>
The validation that applies the <a href="P_Ifp_Validation_SubCollectionValidator_2_Validator">Validator</a> to each element returned by <a href="P_Ifp_Validation_SubCollectionValidator_2_Selector">Selector</a>.
 (Overrides <a href="M_Ifp_Validation_Validator_1_Validate">Validator(T).Validate(T)</a>.)</td></tr></table>&nbsp;
<a href="#subcollectionvalidator(*t*,-*u*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />