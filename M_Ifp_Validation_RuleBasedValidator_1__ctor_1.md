# RuleBasedValidator(*T*) Constructor (IEnumerable(IValidationRule(*T*)))
 

Constructs a validator that applies the given validation rules to an object in the given order.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public RuleBasedValidator(
	IEnumerable<IValidationRule<T>> rules
)
```

**VB**<br />
``` VB
Public Sub New ( 
	rules As IEnumerable(Of IValidationRule(Of T))
)
```

**C++**<br />
``` C++
public:
RuleBasedValidator(
	IEnumerable<IValidationRule<T>^>^ rules
)
```

**F#**<br />
``` F#
new : 
        rules : IEnumerable<IValidationRule<'T>> -> RuleBasedValidator
```


#### Parameters
&nbsp;<dl><dt>rules</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_Ifp_Validation_IValidationRule_1">IValidationRule</a>(<a href="T_Ifp_Validation_RuleBasedValidator_1">*T*</a>))<br />The <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a>s to apply to an object.</dd></dl>

## See Also


#### Reference
<a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T) Class</a><br /><a href="Overload_Ifp_Validation_RuleBasedValidator_1__ctor">RuleBasedValidator(T) Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />