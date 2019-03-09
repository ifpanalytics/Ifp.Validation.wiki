# SubCollectionValidator(*T*, *U*).Validator Property 
 

The validator that is applied to each element of the collection returned by <a href="P_Ifp_Validation_SubCollectionValidator_2_Selector">Selector</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
protected IValidator<U> Validator { get; }
```

**VB**<br />
``` VB
Protected ReadOnly Property Validator As IValidator(Of U)
	Get
```

**C++**<br />
``` C++
protected:
property IValidator<U>^ Validator {
	IValidator<U>^ get ();
}
```

**F#**<br />
``` F#
member Validator : IValidator<'U> with get

```


#### Property Value
Type: <a href="T_Ifp_Validation_IValidator_1">IValidator</a>(<a href="T_Ifp_Validation_SubCollectionValidator_2">*U*</a>)

## See Also


#### Reference
<a href="T_Ifp_Validation_SubCollectionValidator_2">SubCollectionValidator(T, U) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />