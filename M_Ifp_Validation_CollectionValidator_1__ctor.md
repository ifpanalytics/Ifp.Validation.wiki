# CollectionValidator(*T*) Constructor (IValidationRule(*T*)[])
 

Constructor for the <a href="T_Ifp_Validation_CollectionValidator_1">CollectionValidator(T)</a> that takes a variable number of <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a> objects.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public CollectionValidator(
	params IValidationRule<T>[] validationRules
)
```

**VB**<br />
``` VB
Public Sub New ( 
	ParamArray validationRules As IValidationRule(Of T)()
)
```

**C++**<br />
``` C++
public:
CollectionValidator(
	... array<IValidationRule<T>^>^ validationRules
)
```

**F#**<br />
``` F#
new : 
        validationRules : IValidationRule<'T>[] -> CollectionValidator
```


#### Parameters
&nbsp;<dl><dt>validationRules</dt><dd>Type: <a href="T_Ifp_Validation_IValidationRule_1">Ifp.Validation.IValidationRule</a>(<a href="T_Ifp_Validation_CollectionValidator_1">*T*</a>)[]<br />A variable number of <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a> objects.</dd></dl>

## See Also


#### Reference
<a href="T_Ifp_Validation_CollectionValidator_1">CollectionValidator(T) Class</a><br /><a href="Overload_Ifp_Validation_CollectionValidator_1__ctor">CollectionValidator(T) Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />