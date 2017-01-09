# IValidationRule(*T*).CausesValidationProcessToStop Property 
 

Returns true if the <a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T)</a> should not proceed validation tests in case the validation returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> with <a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a>. This is useful to prevent further processing of rules in cases where all the following rules will also fail. A typical use case is a check for `objectToValidate == null`.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
bool CausesValidationProcessToStop { get; }
```

**VB**<br />
``` VB
ReadOnly Property CausesValidationProcessToStop As Boolean
	Get
```

**C++**<br />
``` C++
property bool CausesValidationProcessToStop {
	bool get ();
}
```

**F#**<br />
``` F#
abstract CausesValidationProcessToStop : bool with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T) Interface</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />