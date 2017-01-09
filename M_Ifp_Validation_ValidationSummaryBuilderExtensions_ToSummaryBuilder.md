# ValidationSummaryBuilderExtensions.ToSummaryBuilder Method 
 

Converts a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> to a <a href="T_Ifp_Validation_ValidationSummaryBuilder">ValidationSummaryBuilder</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public static ValidationSummaryBuilder ToSummaryBuilder(
	this ValidationOutcome validationOutcome
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToSummaryBuilder ( 
	validationOutcome As ValidationOutcome
) As ValidationSummaryBuilder
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static ValidationSummaryBuilder^ ToSummaryBuilder(
	ValidationOutcome^ validationOutcome
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToSummaryBuilder : 
        validationOutcome : ValidationOutcome -> ValidationSummaryBuilder 

```


#### Parameters
&nbsp;<dl><dt>validationOutcome</dt><dd>Type: <a href="T_Ifp_Validation_ValidationOutcome">Ifp.Validation.ValidationOutcome</a><br />A <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> that is append to a new <a href="T_Ifp_Validation_ValidationSummaryBuilder">ValidationSummaryBuilder</a>.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationSummaryBuilder">ValidationSummaryBuilder</a><br />A <a href="T_Ifp_Validation_ValidationSummaryBuilder">ValidationSummaryBuilder</a> with the <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> appended.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationSummaryBuilderExtensions">ValidationSummaryBuilderExtensions Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />