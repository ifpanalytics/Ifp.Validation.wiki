# ValidationRuleDelegate(*T*) Constructor (ValidationFunction(*T*), Boolean)
 

Constructs a new <a href="T_Ifp_Validation_ValidationRuleDelegate_1">ValidationRuleDelegate(T)</a> object and takes a <a href="T_Ifp_Validation_ValidationFunction_1">ValidationFunction(T)</a> delegate that does the validation.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public ValidationRuleDelegate(
	ValidationFunction<T> validationFunction,
	bool causesValidationProcessToStop
)
```

**VB**<br />
``` VB
Public Sub New ( 
	validationFunction As ValidationFunction(Of T),
	causesValidationProcessToStop As Boolean
)
```

**C++**<br />
``` C++
public:
ValidationRuleDelegate(
	ValidationFunction<T>^ validationFunction, 
	bool causesValidationProcessToStop
)
```

**F#**<br />
``` F#
new : 
        validationFunction : ValidationFunction<'T> * 
        causesValidationProcessToStop : bool -> ValidationRuleDelegate
```


#### Parameters
&nbsp;<dl><dt>validationFunction</dt><dd>Type: <a href="T_Ifp_Validation_ValidationFunction_1">Ifp.Validation.ValidationFunction</a>(<a href="T_Ifp_Validation_ValidationRuleDelegate_1">*T*</a>)<br />The <a href="T_Ifp_Validation_ValidationFunction_1">ValidationFunction(T)</a> delegate, that implements the validation logic.</dd><dt>causesValidationProcessToStop</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Pass `true` to prevent the <a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T)</a> to proceed with more <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a>.</dd></dl>

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationRuleDelegate_1">ValidationRuleDelegate(T) Class</a><br /><a href="Overload_Ifp_Validation_ValidationRuleDelegate_1__ctor">ValidationRuleDelegate(T) Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />