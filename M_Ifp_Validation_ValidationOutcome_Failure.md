# ValidationOutcome.Failure Method 
 

Static factory method for predefined <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> types. The predefined outcomes are described by the <a href="T_Ifp_Validation_FailureSeverity">FailureSeverity</a> enum.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public static ValidationOutcome Failure(
	FailureSeverity severity,
	string message
)
```

**VB**<br />
``` VB
Public Shared Function Failure ( 
	severity As FailureSeverity,
	message As String
) As ValidationOutcome
```

**C++**<br />
``` C++
public:
static ValidationOutcome^ Failure(
	FailureSeverity severity, 
	String^ message
)
```

**F#**<br />
``` F#
static member Failure : 
        severity : FailureSeverity * 
        message : string -> ValidationOutcome 

```


#### Parameters
&nbsp;<dl><dt>severity</dt><dd>Type: <a href="T_Ifp_Validation_FailureSeverity">Ifp.Validation.FailureSeverity</a><br />One of the predefined <a href="T_Ifp_Validation_FailureSeverity">FailureSeverity</a> values.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A message, describing the failure.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a><br />Returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> that corresponds to the *severity*.

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />