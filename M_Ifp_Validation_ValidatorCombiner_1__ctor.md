# ValidatorCombiner(*T*) Constructor (IValidator(*T*)[])
 

Constructs an <a href="T_Ifp_Validation_IValidator_1">IValidator(T)</a> that combines the <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> of the *validators* in the given order.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public ValidatorCombiner(
	params IValidator<T>[] validators
)
```

**VB**<br />
``` VB
Public Sub New ( 
	ParamArray validators As IValidator(Of T)()
)
```

**C++**<br />
``` C++
public:
ValidatorCombiner(
	... array<IValidator<T>^>^ validators
)
```

**F#**<br />
``` F#
new : 
        validators : IValidator<'T>[] -> ValidatorCombiner
```


#### Parameters
&nbsp;<dl><dt>validators</dt><dd>Type: <a href="T_Ifp_Validation_IValidator_1">Ifp.Validation.IValidator</a>(<a href="T_Ifp_Validation_ValidatorCombiner_1">*T*</a>)[]<br />The <a href="T_Ifp_Validation_IValidator_1">IValidator(T)</a>s to combine.</dd></dl>

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidatorCombiner_1">ValidatorCombiner(T) Class</a><br /><a href="Overload_Ifp_Validation_ValidatorCombiner_1__ctor">ValidatorCombiner(T) Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />