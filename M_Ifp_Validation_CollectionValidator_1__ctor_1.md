# CollectionValidator(*T*) Constructor (Validator(*T*))
 

A <a href="T_Ifp_Validation_Validator_1">Validator(T)</a> that is applicable to an instance of *T*. This validator is applied to all objects in the <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> in the <a href="M_Ifp_Validation_CollectionValidator_1_ValidateCollection">ValidateCollection(IEnumerable(T))</a> method.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public CollectionValidator(
	Validator<T> validator
)
```

**VB**<br />
``` VB
Public Sub New ( 
	validator As Validator(Of T)
)
```

**C++**<br />
``` C++
public:
CollectionValidator(
	Validator<T>^ validator
)
```

**F#**<br />
``` F#
new : 
        validator : Validator<'T> -> CollectionValidator
```


#### Parameters
&nbsp;<dl><dt>validator</dt><dd>Type: <a href="T_Ifp_Validation_Validator_1">Ifp.Validation.Validator</a>(<a href="T_Ifp_Validation_CollectionValidator_1">*T*</a>)<br /></dd></dl>

## See Also


#### Reference
<a href="T_Ifp_Validation_CollectionValidator_1">CollectionValidator(T) Class</a><br /><a href="Overload_Ifp_Validation_CollectionValidator_1__ctor">CollectionValidator(T) Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />