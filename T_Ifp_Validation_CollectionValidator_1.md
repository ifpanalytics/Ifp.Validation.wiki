# CollectionValidator(*T*) Class
 

Takes one or more validation rules for *T* and validates <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> against that rules.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Ifp.Validation.CollectionValidator(T)<br />
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public class CollectionValidator<T>

```

**VB**<br />
``` VB
Public Class CollectionValidator(Of T)
```

**C++**<br />
``` C++
generic<typename T>
public ref class CollectionValidator
```

**F#**<br />
``` F#
type CollectionValidator<'T> =  class end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to validate.</dd></dl>&nbsp;
The CollectionValidator(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_CollectionValidator_1__ctor">CollectionValidator(T)(IValidationRule(T)[])</a></td><td>
Constructor for the CollectionValidator(T) that takes a variable number of <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a> objects.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_CollectionValidator_1__ctor_2">CollectionValidator(T)(IEnumerable(IValidationRule(T)))</a></td><td>
Constructs a CollectionValidator(T) and takes an enumeration of <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_CollectionValidator_1__ctor_1">CollectionValidator(T)(Validator(T))</a></td><td>
A <a href="T_Ifp_Validation_Validator_1">Validator(T)</a> that is applicable to an instance of *T*. This validator is applied to all objects in the <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> in the <a href="M_Ifp_Validation_CollectionValidator_1_ValidateCollection">ValidateCollection(IEnumerable(T))</a> method.</td></tr></table>&nbsp;
<a href="#collectionvalidator(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Ifp_Validation_CollectionValidator_1_Validator">Validator</a></td><td>
The <a href="T_Ifp_Validation_Validator_1">Validator(T)</a> that represents the rules given in the constructor.</td></tr></table>&nbsp;
<a href="#collectionvalidator(*t*)-class">Back to Top</a>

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
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_CollectionValidator_1_ValidateCollection">ValidateCollection</a></td><td>
Validates a <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> of *T* objects.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ifp_Validation_CollectionValidator_1_ValidateCollectionLoop">ValidateCollectionLoop</a></td><td>
Apply all rules, represented by <a href="P_Ifp_Validation_CollectionValidator_1_Validator">Validator</a> to the *collectionToValidate*. Override this method to change the order of application of the rules.</td></tr></table>&nbsp;
<a href="#collectionvalidator(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />