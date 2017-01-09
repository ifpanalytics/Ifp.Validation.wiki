# IValidationRule(*T*).ValidateObject Method 
 

Checks the *objectToValidate* and returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
ValidationOutcome ValidateObject(
	T objectToValidate
)
```

**VB**<br />
``` VB
Function ValidateObject ( 
	objectToValidate As T
) As ValidationOutcome
```

**C++**<br />
``` C++
ValidationOutcome^ ValidateObject(
	T objectToValidate
)
```

**F#**<br />
``` F#
abstract ValidateObject : 
        objectToValidate : 'T -> ValidationOutcome 

```


#### Parameters
&nbsp;<dl><dt>objectToValidate</dt><dd>Type: <a href="T_Ifp_Validation_IValidationRule_1">*T*</a><br />The object to validate.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a><br />A <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> that represents the result of the validation.

## See Also


#### Reference
<a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T) Interface</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />