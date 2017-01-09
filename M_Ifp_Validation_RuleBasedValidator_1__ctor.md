# RuleBasedValidator(*T*) Constructor (IValidationRule(*T*)[])
 

Constructs a validator that applies the given validation rules to an object in the given order.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public RuleBasedValidator(
	params IValidationRule<T>[] rules
)
```

**VB**<br />
``` VB
Public Sub New ( 
	ParamArray rules As IValidationRule(Of T)()
)
```

**C++**<br />
``` C++
public:
RuleBasedValidator(
	... array<IValidationRule<T>^>^ rules
)
```

**F#**<br />
``` F#
new : 
        rules : IValidationRule<'T>[] -> RuleBasedValidator
```


#### Parameters
&nbsp;<dl><dt>rules</dt><dd>Type: <a href="T_Ifp_Validation_IValidationRule_1">Ifp.Validation.IValidationRule</a>(<a href="T_Ifp_Validation_RuleBasedValidator_1">*T*</a>)[]<br />The <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a>s to apply to an object.</dd></dl>

## See Also


#### Reference
<a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T) Class</a><br /><a href="Overload_Ifp_Validation_RuleBasedValidator_1__ctor">RuleBasedValidator(T) Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />