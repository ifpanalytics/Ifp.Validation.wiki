# ValidationSeverity.CompareTo Method 
 

Implements <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable(T)</a>. Compares two <a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity</a> objects by delegating to <a href="P_Ifp_Validation_ValidationSeverity_SeverityAsNumber">SeverityAsNumber</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public virtual int CompareTo(
	ValidationSeverity other
)
```

**VB**<br />
``` VB
Public Overridable Function CompareTo ( 
	other As ValidationSeverity
) As Integer
```

**C++**<br />
``` C++
public:
virtual int CompareTo(
	ValidationSeverity^ other
)
```

**F#**<br />
``` F#
abstract CompareTo : 
        other : ValidationSeverity -> int 
override CompareTo : 
        other : ValidationSeverity -> int 
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_Ifp_Validation_ValidationSeverity">Ifp.Validation.ValidationSeverity</a><br />The other <a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity</a> to compare to.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Returns a number indicating smaller, greater or equals as described by <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable(T)</a>.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />