# ValidationRuleDelegate(*T*).CausesValidationProcessToStop Property 
 

Use the constructor <a href="M_Ifp_Validation_ValidationRuleDelegate_1__ctor_1">ValidationRuleDelegate(T)(ValidationFunction(T), Boolean)</a> to configure this property. Return true if the <a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T)</a> should not proceed validation tests in case this validation rule returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> with <a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a>. This is useful to prevent further processing of rules in cases where all the following rules will also fail. A typical use case is a check for `objectToValidate == null`.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public bool CausesValidationProcessToStop { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property CausesValidationProcessToStop As Boolean
	Get
```

**C++**<br />
``` C++
public:
virtual property bool CausesValidationProcessToStop {
	bool get () sealed;
}
```

**F#**<br />
``` F#
abstract CausesValidationProcessToStop : bool with get
override CausesValidationProcessToStop : bool with get
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_Ifp_Validation_IValidationRule_1_CausesValidationProcessToStop">IValidationRule(T).CausesValidationProcessToStop</a><br />

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationRuleDelegate_1">ValidationRuleDelegate(T) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />