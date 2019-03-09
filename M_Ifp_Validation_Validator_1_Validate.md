# Validator(*T*).Validate Method 
 

Validate an object and return the <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> objects wrapped in a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public abstract ValidationSummary Validate(
	T objectToValidate
)
```

**VB**<br />
``` VB
Public MustOverride Function Validate ( 
	objectToValidate As T
) As ValidationSummary
```

**C++**<br />
``` C++
public:
virtual ValidationSummary^ Validate(
	T objectToValidate
) abstract
```

**F#**<br />
``` F#
abstract Validate : 
        objectToValidate : 'T -> ValidationSummary 

```


#### Parameters
&nbsp;<dl><dt>objectToValidate</dt><dd>Type: <a href="T_Ifp_Validation_Validator_1">*T*</a><br />The object to validate.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a><br />The <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> that wraps a several <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>. The <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> can be used as a model that can be presented to the user.

#### Implements
<a href="M_Ifp_Validation_IValidator_1_Validate">IValidator(T).Validate(T)</a><br />

## See Also


#### Reference
<a href="T_Ifp_Validation_Validator_1">Validator(T) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />