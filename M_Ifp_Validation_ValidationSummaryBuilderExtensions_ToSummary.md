# ValidationSummaryBuilderExtensions.ToSummary Method 
 

Converts a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> to a <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public static ValidationSummary ToSummary(
	this ValidationOutcome validationOutcome
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToSummary ( 
	validationOutcome As ValidationOutcome
) As ValidationSummary
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static ValidationSummary^ ToSummary(
	ValidationOutcome^ validationOutcome
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToSummary : 
        validationOutcome : ValidationOutcome -> ValidationSummary 

```


#### Parameters
&nbsp;<dl><dt>validationOutcome</dt><dd>Type: <a href="T_Ifp_Validation_ValidationOutcome">Ifp.Validation.ValidationOutcome</a><br />The <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> to wrap into a <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a>.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a><br />A <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> that contains the <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationSummaryBuilderExtensions">ValidationSummaryBuilderExtensions Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />