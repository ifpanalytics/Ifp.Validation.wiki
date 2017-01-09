# CollectionValidator(*T*).ValidateCollectionLoop Method 
 

Apply all rules, represented by <a href="P_Ifp_Validation_CollectionValidator_1_Validator">Validator</a> to the *collectionToValidate*. Override this method to change the order of application of the rules.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
protected virtual IEnumerable<ValidationSummary> ValidateCollectionLoop(
	IEnumerable<T> collectionToValidate
)
```

**VB**<br />
``` VB
Protected Overridable Function ValidateCollectionLoop ( 
	collectionToValidate As IEnumerable(Of T)
) As IEnumerable(Of ValidationSummary)
```

**C++**<br />
``` C++
protected:
virtual IEnumerable<ValidationSummary^>^ ValidateCollectionLoop(
	IEnumerable<T>^ collectionToValidate
)
```

**F#**<br />
``` F#
abstract ValidateCollectionLoop : 
        collectionToValidate : IEnumerable<'T> -> IEnumerable<ValidationSummary> 
override ValidateCollectionLoop : 
        collectionToValidate : IEnumerable<'T> -> IEnumerable<ValidationSummary> 
```


#### Parameters
&nbsp;<dl><dt>collectionToValidate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Ifp_Validation_CollectionValidator_1">*T*</a>)<br />The <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> of objects to validate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a>)<br />A <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> of <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> objects, where each <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> represents the result of the validation of a object of the *collectionToValidate*.

## See Also


#### Reference
<a href="T_Ifp_Validation_CollectionValidator_1">CollectionValidator(T) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />