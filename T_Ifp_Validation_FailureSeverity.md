# FailureSeverity Enumeration
 

An enumeration of predefined failure severities.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public enum FailureSeverity
```

**VB**<br />
``` VB
Public Enumeration FailureSeverity
```

**C++**<br />
``` C++
public enum class FailureSeverity
```

**F#**<br />
``` F#
type FailureSeverity
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:Ifp.Validation.FailureSeverity.Information">**Information**</td><td>0</td><td>Failure severity Information indicates that there is a minor rule violation. This violation might be shown to the user but should never prevent the user from proceeding.</td></tr><tr><td /><td target="F:Ifp.Validation.FailureSeverity.Warning">**Warning**</td><td>1</td><td>Failure severity Warning indicates a rule violation that the user must confirm. An user should be able to either proceed or to cancel.</td></tr><tr><td /><td target="F:Ifp.Validation.FailureSeverity.Error">**Error**</td><td>2</td><td>Failure severity Error indicates a rule violation that the user must confirm. An user should not be able to proceed.</td></tr></table>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />