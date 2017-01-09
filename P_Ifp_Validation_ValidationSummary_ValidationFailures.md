# ValidationSummary.ValidationFailures Property 
 

Returns all <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> objects that are errors (ValidationOutcomes with <a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a>)

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public IEnumerable<ValidationOutcomeWithMessage> ValidationFailures { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ValidationFailures As IEnumerable(Of ValidationOutcomeWithMessage)
	Get
```

**C++**<br />
``` C++
public:
property IEnumerable<ValidationOutcomeWithMessage^>^ ValidationFailures {
	IEnumerable<ValidationOutcomeWithMessage^>^ get ();
}
```

**F#**<br />
``` F#
member ValidationFailures : IEnumerable<ValidationOutcomeWithMessage> with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_Ifp_Validation_ValidationOutcomeWithMessage">ValidationOutcomeWithMessage</a>)

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationSummary">ValidationSummary Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />