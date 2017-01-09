# ValidationRuleDelegate(*T*) Constructor (ValidationFunction(*T*))
 

Constructs a new <a href="T_Ifp_Validation_ValidationRuleDelegate_1">ValidationRuleDelegate(T)</a> object and takes a <a href="T_Ifp_Validation_ValidationFunction_1">ValidationFunction(T)</a> delegate that does the validation.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public ValidationRuleDelegate(
	ValidationFunction<T> validationFunction
)
```

**VB**<br />
``` VB
Public Sub New ( 
	validationFunction As ValidationFunction(Of T)
)
```

**C++**<br />
``` C++
public:
ValidationRuleDelegate(
	ValidationFunction<T>^ validationFunction
)
```

**F#**<br />
``` F#
new : 
        validationFunction : ValidationFunction<'T> -> ValidationRuleDelegate
```


#### Parameters
&nbsp;<dl><dt>validationFunction</dt><dd>Type: <a href="T_Ifp_Validation_ValidationFunction_1">Ifp.Validation.ValidationFunction</a>(<a href="T_Ifp_Validation_ValidationRuleDelegate_1">*T*</a>)<br />The <a href="T_Ifp_Validation_ValidationFunction_1">ValidationFunction(T)</a> delegate, that implements the validation logic.</dd></dl>

## Remarks
The <a href="P_Ifp_Validation_IValidationRule_1_CausesValidationProcessToStop">CausesValidationProcessToStop</a> property is `false`.

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationRuleDelegate_1">ValidationRuleDelegate(T) Class</a><br /><a href="Overload_Ifp_Validation_ValidationRuleDelegate_1__ctor">ValidationRuleDelegate(T) Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />