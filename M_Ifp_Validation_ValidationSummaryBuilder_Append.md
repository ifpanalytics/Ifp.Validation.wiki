# ValidationSummaryBuilder.Append Method (FailureSeverity, String)
 

Appends a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>, that will be build from the parameters.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public ValidationSummaryBuilder Append(
	FailureSeverity severity,
	string message
)
```

**VB**<br />
``` VB
Public Function Append ( 
	severity As FailureSeverity,
	message As String
) As ValidationSummaryBuilder
```

**C++**<br />
``` C++
public:
ValidationSummaryBuilder^ Append(
	FailureSeverity severity, 
	String^ message
)
```

**F#**<br />
``` F#
member Append : 
        severity : FailureSeverity * 
        message : string -> ValidationSummaryBuilder 

```


#### Parameters
&nbsp;<dl><dt>severity</dt><dd>Type: <a href="T_Ifp_Validation_FailureSeverity">Ifp.Validation.FailureSeverity</a><br />The <a href="T_Ifp_Validation_FailureSeverity">FailureSeverity</a> of the <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message to pass to a <a href="T_Ifp_Validation_ValidationOutcomeWithMessage">ValidationOutcomeWithMessage</a>.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationSummaryBuilder">ValidationSummaryBuilder</a><br />The builder itself.

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationSummaryBuilder">ValidationSummaryBuilder Class</a><br /><a href="Overload_Ifp_Validation_ValidationSummaryBuilder_Append">Append Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />