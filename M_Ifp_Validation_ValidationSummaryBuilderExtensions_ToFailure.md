# ValidationSummaryBuilderExtensions.ToFailure Method 
 

Converts a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> to a predefined <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public static ValidationOutcome ToFailure(
	this string message,
	FailureSeverity severity
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToFailure ( 
	message As String,
	severity As FailureSeverity
) As ValidationOutcome
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static ValidationOutcome^ ToFailure(
	String^ message, 
	FailureSeverity severity
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToFailure : 
        message : string * 
        severity : FailureSeverity -> ValidationOutcome 

```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message to append to a <a href="T_Ifp_Validation_ValidationOutcomeWithMessage">ValidationOutcomeWithMessage</a>.</dd><dt>severity</dt><dd>Type: <a href="T_Ifp_Validation_FailureSeverity">Ifp.Validation.FailureSeverity</a><br />The <a href="T_Ifp_Validation_FailureSeverity">FailureSeverity</a> that is used to construct one of the predefined <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a><br />Returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> that corresponds to the *severity*.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationSummaryBuilderExtensions">ValidationSummaryBuilderExtensions Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />