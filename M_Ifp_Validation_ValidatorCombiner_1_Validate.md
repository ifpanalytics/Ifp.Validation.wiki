# ValidatorCombiner(*T*).Validate Method 
 

Validates *objectToValidate* by calling <a href="M_Ifp_Validation_IValidator_1_Validate">Validate(T)</a> of all <a href="P_Ifp_Validation_ValidatorCombiner_1_Validators">Validators</a> and combining their <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a>.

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
&nbsp;<dl><dt>objectToValidate</dt><dd>Type: <a href="T_Ifp_Validation_ValidatorCombiner_1">*T*</a><br />The object to validate.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a><br />\[Missing <returns> documentation for "M:Ifp.Validation.ValidatorCombiner`1.Validate(`0)"\]

#### Implements
<a href="M_Ifp_Validation_IValidator_1_Validate">IValidator(T).Validate(T)</a><br /><a href="M_Ifp_Validation_IValidator_1_Validate">IValidator(T).Validate(T)</a><br />

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidatorCombiner_1">ValidatorCombiner(T) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />