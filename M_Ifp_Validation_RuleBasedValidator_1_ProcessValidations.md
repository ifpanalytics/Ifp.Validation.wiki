# RuleBasedValidator(*T*).ProcessValidations Method 
 

Processes the <a href="P_Ifp_Validation_RuleBasedValidator_1_Rules">Rules</a> one after the other and stops if a rule returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> with <a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a> and <a href="P_Ifp_Validation_IValidationRule_1_CausesValidationProcessToStop">CausesValidationProcessToStop</a> both set to `true`.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
protected virtual IEnumerable<ValidationOutcome> ProcessValidations(
	T objectToValidate
)
```

**VB**<br />
``` VB
Protected Overridable Function ProcessValidations ( 
	objectToValidate As T
) As IEnumerable(Of ValidationOutcome)
```

**C++**<br />
``` C++
protected:
virtual IEnumerable<ValidationOutcome^>^ ProcessValidations(
	T objectToValidate
)
```

**F#**<br />
``` F#
abstract ProcessValidations : 
        objectToValidate : 'T -> IEnumerable<ValidationOutcome> 
override ProcessValidations : 
        objectToValidate : 'T -> IEnumerable<ValidationOutcome> 
```


#### Parameters
&nbsp;<dl><dt>objectToValidate</dt><dd>Type: <a href="T_Ifp_Validation_RuleBasedValidator_1">*T*</a><br />The object to validate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>)<br />A <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> of <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.

## See Also


#### Reference
<a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />