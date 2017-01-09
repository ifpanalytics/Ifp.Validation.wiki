# ValidationRule(*T*).ValidateObject Method 
 

Checks the *objectToValidate* and returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public abstract ValidationOutcome ValidateObject(
	T objectToValidate
)
```

**VB**<br />
``` VB
Public MustOverride Function ValidateObject ( 
	objectToValidate As T
) As ValidationOutcome
```

**C++**<br />
``` C++
public:
virtual ValidationOutcome^ ValidateObject(
	T objectToValidate
) abstract
```

**F#**<br />
``` F#
abstract ValidateObject : 
        objectToValidate : 'T -> ValidationOutcome 

```


#### Parameters
&nbsp;<dl><dt>objectToValidate</dt><dd>Type: <a href="T_Ifp_Validation_ValidationRule_1">*T*</a><br />The object to validate.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a><br />A <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> that represents the result of the validation.

#### Implements
<a href="M_Ifp_Validation_IValidationRule_1_ValidateObject">IValidationRule(T).ValidateObject(T)</a><br />

## Remarks
You can use the <a href="M_Ifp_Validation_ValidationSummaryBuilderExtensions_ToFailure">ToFailure(String, FailureSeverity)</a> extension method to construct a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.

## Examples

Indicate success by returning <a href="P_Ifp_Validation_ValidationOutcome_Success">Success</a>.

**C#**<br />
``` C#
public override ValidationOutcome ValidateObject(Animal objectToValidate)
{
    return ValidationOutcome.Success;
}
```

Return a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> by using the <a href="M_Ifp_Validation_ValidationOutcome_Failure">Failure(FailureSeverity, String)</a> method.

**C#**<br />
``` C#
public override ValidationOutcome ValidateObject(Animal objectToValidate)
{
    return ValidationOutcome.Failure(FailureSeverity.Error, "This is an error message.");
}
```

Return a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> using the <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> extension method <a href="M_Ifp_Validation_ValidationSummaryBuilderExtensions_ToFailure">ToFailure(String, FailureSeverity)</a>.

**C#**<br />
``` C#
public override ValidationOutcome ValidateObject(Animal objectToValidate)
{
    return "This is an error message.".ToFailure(FailureSeverity.Error);
}
```


## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationRule_1">ValidationRule(T) Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />