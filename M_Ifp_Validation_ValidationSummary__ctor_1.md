# ValidationSummary Constructor (ValidationOutcome[])
 

Constructs a new <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> out of other <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public ValidationSummary(
	params ValidationOutcome[] validationOutcomes
)
```

**VB**<br />
``` VB
Public Sub New ( 
	ParamArray validationOutcomes As ValidationOutcome()
)
```

**C++**<br />
``` C++
public:
ValidationSummary(
	... array<ValidationOutcome^>^ validationOutcomes
)
```

**F#**<br />
``` F#
new : 
        validationOutcomes : ValidationOutcome[] -> ValidationSummary
```


#### Parameters
&nbsp;<dl><dt>validationOutcomes</dt><dd>Type: <a href="T_Ifp_Validation_ValidationOutcome">Ifp.Validation.ValidationOutcome</a>[]<br />A set of <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> objects that are summarized.</dd></dl>

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationSummary">ValidationSummary Class</a><br /><a href="Overload_Ifp_Validation_ValidationSummary__ctor">ValidationSummary Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br /><a href="T_Ifp_Validation_ValidationSummaryBuilder">Ifp.Validation.ValidationSummaryBuilder</a><br /><a href="M_Ifp_Validation_ValidationSummaryBuilderExtensions_ToSummary">ValidationSummaryBuilderExtensions.ToSummary(ValidationOutcome)</a><br />