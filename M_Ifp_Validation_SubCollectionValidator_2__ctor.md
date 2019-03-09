# SubCollectionValidator(*T*, *U*) Constructor 
 

Constructs a <a href="T_Ifp_Validation_SubCollectionValidator_2">SubCollectionValidator(T, U)</a> by taking a *selector* the returns a collection from an object of type *T* and some <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a>s for the underlying type of the collection.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public SubCollectionValidator(
	Func<T, IEnumerable<U>> selector,
	params IValidator<U>[] validators
)
```

**VB**<br />
``` VB
Public Sub New ( 
	selector As Func(Of T, IEnumerable(Of U)),
	ParamArray validators As IValidator(Of U)()
)
```

**C++**<br />
``` C++
public:
SubCollectionValidator(
	Func<T, IEnumerable<U>^>^ selector, 
	... array<IValidator<U>^>^ validators
)
```

**F#**<br />
``` F#
new : 
        selector : Func<'T, IEnumerable<'U>> * 
        validators : IValidator<'U>[] -> SubCollectionValidator
```


#### Parameters
&nbsp;<dl><dt>selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_Ifp_Validation_SubCollectionValidator_2">*T*</a>, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_Ifp_Validation_SubCollectionValidator_2">*U*</a>))<br />A *selector* that takes an object of type *T* and returns a collection of type *U*.</dd><dt>validators</dt><dd>Type: <a href="T_Ifp_Validation_IValidator_1">Ifp.Validation.IValidator</a>(<a href="T_Ifp_Validation_SubCollectionValidator_2">*U*</a>)[]<br />The <a href="T_Ifp_Validation_IValidator_1">IValidator(T)</a>s to apply to *U*.</dd></dl>

## See Also


#### Reference
<a href="T_Ifp_Validation_SubCollectionValidator_2">SubCollectionValidator(T, U) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />