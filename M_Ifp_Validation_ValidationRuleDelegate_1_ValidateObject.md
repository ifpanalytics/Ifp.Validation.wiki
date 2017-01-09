# ValidationRuleDelegate(*T*).ValidateObject Method 
 

Implements <a href="M_Ifp_Validation_IValidationRule_1_ValidateObject">ValidateObject(T)</a> by delegating to the validation function passed in the constructor.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public ValidationOutcome ValidateObject(
	T objectToValidate
)
```

**VB**<br />
``` VB
Public Function ValidateObject ( 
	objectToValidate As T
) As ValidationOutcome
```

**C++**<br />
``` C++
public:
virtual ValidationOutcome^ ValidateObject(
	T objectToValidate
) sealed
```

**F#**<br />
``` F#
abstract ValidateObject : 
        objectToValidate : 'T -> ValidationOutcome 
override ValidateObject : 
        objectToValidate : 'T -> ValidationOutcome 
```


#### Parameters
&nbsp;<dl><dt>objectToValidate</dt><dd>Type: <a href="T_Ifp_Validation_ValidationRuleDelegate_1">*T*</a><br />The object to validate.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a><br />The <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.

#### Implements
<a href="M_Ifp_Validation_IValidationRule_1_ValidateObject">IValidationRule(T).ValidateObject(T)</a><br />

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationRuleDelegate_1">ValidationRuleDelegate(T) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />