# CollectionValidator(*T*).ValidateCollection Method 
 

Validates a <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> of *T* objects.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public ValidationSummary ValidateCollection(
	IEnumerable<T> collectionToValidate
)
```

**VB**<br />
``` VB
Public Function ValidateCollection ( 
	collectionToValidate As IEnumerable(Of T)
) As ValidationSummary
```

**C++**<br />
``` C++
public:
ValidationSummary^ ValidateCollection(
	IEnumerable<T>^ collectionToValidate
)
```

**F#**<br />
``` F#
member ValidateCollection : 
        collectionToValidate : IEnumerable<'T> -> ValidationSummary 

```


#### Parameters
&nbsp;<dl><dt>collectionToValidate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Ifp_Validation_CollectionValidator_1">*T*</a>)<br />The <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> of *T* objects.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a><br />A <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> representing the summary of the results of the application of all <a href="T_Ifp_Validation_IValidationRule_1">Validation rules</a> to all objects in *collectionToValidate*.

## See Also


#### Reference
<a href="T_Ifp_Validation_CollectionValidator_1">CollectionValidator(T) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />