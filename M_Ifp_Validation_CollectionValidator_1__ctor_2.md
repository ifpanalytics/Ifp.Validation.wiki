# CollectionValidator(*T*) Constructor (IEnumerable(IValidationRule(*T*)))
 

Constructs a <a href="T_Ifp_Validation_CollectionValidator_1">CollectionValidator(T)</a> and takes an enumeration of <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public CollectionValidator(
	IEnumerable<IValidationRule<T>> validationRules
)
```

**VB**<br />
``` VB
Public Sub New ( 
	validationRules As IEnumerable(Of IValidationRule(Of T))
)
```

**C++**<br />
``` C++
public:
CollectionValidator(
	IEnumerable<IValidationRule<T>^>^ validationRules
)
```

**F#**<br />
``` F#
new : 
        validationRules : IEnumerable<IValidationRule<'T>> -> CollectionValidator
```


#### Parameters
&nbsp;<dl><dt>validationRules</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Ifp_Validation_IValidationRule_1">IValidationRule</a>(<a href="T_Ifp_Validation_CollectionValidator_1">*T*</a>))<br />The <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> of <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a> objects.</dd></dl>

## See Also


#### Reference
<a href="T_Ifp_Validation_CollectionValidator_1">CollectionValidator(T) Class</a><br /><a href="Overload_Ifp_Validation_CollectionValidator_1__ctor">CollectionValidator(T) Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />