# ValidationSeverity.SeverityAsNumber Property 
 

Returns a number to allow comparison between <a href="T_Ifp_Validation_ValidationSeverity">validation severities</a>. This number is used by the <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> to calculate the <a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a> by looking for the highest severity of all <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
protected abstract int SeverityAsNumber { get; }
```

**VB**<br />
``` VB
Protected MustOverride ReadOnly Property SeverityAsNumber As Integer
	Get
```

**C++**<br />
``` C++
protected:
virtual property int SeverityAsNumber {
	int get () abstract;
}
```

**F#**<br />
``` F#
abstract SeverityAsNumber : int with get

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />