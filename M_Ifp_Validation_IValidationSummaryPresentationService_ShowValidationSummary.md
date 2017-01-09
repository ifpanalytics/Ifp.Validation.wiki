# IValidationSummaryPresentationService.ShowValidationSummary Method (ValidationSummary)
 

Presents the outcome of a validation to the user if the <a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a> is <a href="P_Ifp_Validation_ValidationSeverity_Information">Information</a>, <a href="P_Ifp_Validation_ValidationSeverity_Warning">Warning</a> or <a href="P_Ifp_Validation_ValidationSeverity_Error">Error</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
bool ShowValidationSummary(
	ValidationSummary validationSummary
)
```

**VB**<br />
``` VB
Function ShowValidationSummary ( 
	validationSummary As ValidationSummary
) As Boolean
```

**C++**<br />
``` C++
bool ShowValidationSummary(
	ValidationSummary^ validationSummary
)
```

**F#**<br />
``` F#
abstract ShowValidationSummary : 
        validationSummary : ValidationSummary -> bool 

```


#### Parameters
&nbsp;<dl><dt>validationSummary</dt><dd>Type: <a href="T_Ifp_Validation_ValidationSummary">Ifp.Validation.ValidationSummary</a><br />The <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> to present. A <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> is usually created by a <a href="T_Ifp_Validation_Validator_1">Validator(T)</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns `true` if the user want's to proceed or if there were no errors.

## See Also


#### Reference
<a href="T_Ifp_Validation_IValidationSummaryPresentationService">IValidationSummaryPresentationService Interface</a><br /><a href="Overload_Ifp_Validation_IValidationSummaryPresentationService_ShowValidationSummary">ShowValidationSummary Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />