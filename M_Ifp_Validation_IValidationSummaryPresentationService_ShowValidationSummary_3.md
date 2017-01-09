# IValidationSummaryPresentationService.ShowValidationSummary Method (ValidationSummary, Boolean, String, String)
 

Presents the outcome of a validation to the user if *showOnlyOnFailures* is `false` or if the <a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a> is <a href="P_Ifp_Validation_ValidationSeverity_Information">Information</a>, <a href="P_Ifp_Validation_ValidationSeverity_Warning">Warning</a> or <a href="P_Ifp_Validation_ValidationSeverity_Error">Error</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
bool ShowValidationSummary(
	ValidationSummary validationSummary,
	bool showOnlyOnFailures,
	string headerText,
	string howToProceedMessage
)
```

**VB**<br />
``` VB
Function ShowValidationSummary ( 
	validationSummary As ValidationSummary,
	showOnlyOnFailures As Boolean,
	headerText As String,
	howToProceedMessage As String
) As Boolean
```

**C++**<br />
``` C++
bool ShowValidationSummary(
	ValidationSummary^ validationSummary, 
	bool showOnlyOnFailures, 
	String^ headerText, 
	String^ howToProceedMessage
)
```

**F#**<br />
``` F#
abstract ShowValidationSummary : 
        validationSummary : ValidationSummary * 
        showOnlyOnFailures : bool * 
        headerText : string * 
        howToProceedMessage : string -> bool 

```


#### Parameters
&nbsp;<dl><dt>validationSummary</dt><dd>Type: <a href="T_Ifp_Validation_ValidationSummary">Ifp.Validation.ValidationSummary</a><br />The <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> to present. A <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> is usually created by a <a href="T_Ifp_Validation_Validator_1">Validator(T)</a>.</dd><dt>showOnlyOnFailures</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />if `false` the dialog will be shown in any case. If `true` the dialog will be shown in case of a <a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a> has a severity with <a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a> set to true. This is the case by all severities except <a href="P_Ifp_Validation_ValidationSeverity_Success">Success</a>.</dd><dt>headerText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A custom caption for the dialog.</dd><dt>howToProceedMessage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A hint text for the user about the consequences if he proceeds or cancels the process.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Returns `true` if the user want's to proceed or if there were no errors.

## See Also


#### Reference
<a href="T_Ifp_Validation_IValidationSummaryPresentationService">IValidationSummaryPresentationService Interface</a><br /><a href="Overload_Ifp_Validation_IValidationSummaryPresentationService_ShowValidationSummary">ShowValidationSummary Overload</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />