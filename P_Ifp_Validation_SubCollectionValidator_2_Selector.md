# SubCollectionValidator(*T*, *U*).Selector Property 
 

A Selector function that takes an object *T* and returns a collection *U*.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
protected Func<T, IEnumerable<U>> Selector { get; }
```

**VB**<br />
``` VB
Protected ReadOnly Property Selector As Func(Of T, IEnumerable(Of U))
	Get
```

**C++**<br />
``` C++
protected:
property Func<T, IEnumerable<U>^>^ Selector {
	Func<T, IEnumerable<U>^>^ get ();
}
```

**F#**<br />
``` F#
member Selector : Func<'T, IEnumerable<'U>> with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(<a href="T_Ifp_Validation_SubCollectionValidator_2">*T*</a>, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_Ifp_Validation_SubCollectionValidator_2">*U*</a>))

## See Also


#### Reference
<a href="T_Ifp_Validation_SubCollectionValidator_2">SubCollectionValidator(T, U) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />