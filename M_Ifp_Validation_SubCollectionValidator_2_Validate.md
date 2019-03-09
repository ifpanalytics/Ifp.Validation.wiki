# SubCollectionValidator(*T*, *U*).Validate Method 
 

The validation that applies the <a href="P_Ifp_Validation_SubCollectionValidator_2_Validator">Validator</a> to each element returned by <a href="P_Ifp_Validation_SubCollectionValidator_2_Selector">Selector</a>.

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
&nbsp;<dl><dt>objectToValidate</dt><dd>Type: <a href="T_Ifp_Validation_SubCollectionValidator_2">*T*</a><br /></dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a><br />\[Missing <returns> documentation for "M:Ifp.Validation.SubCollectionValidator`2.Validate(`0)"\]

#### Implements
<a href="M_Ifp_Validation_IValidator_1_Validate">IValidator(T).Validate(T)</a><br /><a href="M_Ifp_Validation_IValidator_1_Validate">IValidator(T).Validate(T)</a><br />

## See Also


#### Reference
<a href="T_Ifp_Validation_SubCollectionValidator_2">SubCollectionValidator(T, U) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />