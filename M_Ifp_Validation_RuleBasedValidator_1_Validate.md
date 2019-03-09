# RuleBasedValidator(*T*).Validate Method 
 

Validates an object by applying the rules given in the constructor <a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T)</a> to the object in the order specified in the constructor./>

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public override ValidationSummary Validate(
	T objectToValidate
)
```

**VB**<br />
``` VB
Public Overrides Function Validate ( 
	objectToValidate As T
) As ValidationSummary
```

**C++**<br />
``` C++
public:
virtual ValidationSummary^ Validate(
	T objectToValidate
) override
```

**F#**<br />
``` F#
abstract Validate : 
        objectToValidate : 'T -> ValidationSummary 
override Validate : 
        objectToValidate : 'T -> ValidationSummary 
```


#### Parameters
&nbsp;<dl><dt>objectToValidate</dt><dd>Type: <a href="T_Ifp_Validation_RuleBasedValidator_1">*T*</a><br />The object to validate.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a><br />A <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> that contains the <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> of every applied <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a>.

#### Implements
<a href="M_Ifp_Validation_IValidator_1_Validate">IValidator(T).Validate(T)</a><br />

## See Also


#### Reference
<a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />