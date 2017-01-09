# IValidationSummaryPresentationService Interface
 

Interface for services that can show a <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> as a dialog to the user. This library does not include an implementation of such a service. A WPF specific implementation can be found in the <a href="https://github.com/ifpanalytics/Ifp.Validation.WPF" target="_blank">Ifp.Validation.WPF</a> package.
&nbsp;<table><tr><th>![Notes to Implementers](media/AlertNote.png) Notes to Implementers</th></tr><tr><td>Implementers of this interface should respect the <a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a> property by
&nbsp;<dl><dt><a href="P_Ifp_Validation_ValidationSeverity_Information">Information</a></dt><dd>Present the outcome to the user and let the user proceed (e.g. by displaying a dialog with an OK button).</dd><dt><a href="P_Ifp_Validation_ValidationSeverity_Warning">Warning</a></dt><dd>Present the outcome to the user and let the user decide whether to proceed or to cancel. (e.g. by displaying a dialog with an OK and a Cancel button).</dd><dt><a href="P_Ifp_Validation_ValidationSeverity_Error">Error</a></dt><dd>Present the outcome to the user and only offer the option to cancel the process (e.g. by displaying a dialog with a disabled OK and an enabled Cancel button).</dd></dl></td></tr></table>&nbsp;
**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public interface IValidationSummaryPresentationService
```

**VB**<br />
``` VB
Public Interface IValidationSummaryPresentationService
```

**C++**<br />
``` C++
public interface class IValidationSummaryPresentationService
```

**F#**<br />
``` F#
type IValidationSummaryPresentationService =  interface end
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_IValidationSummaryPresentationService_ShowValidationSummary">ShowValidationSummary(ValidationSummary)</a></td><td>
Presents the outcome of a validation to the user if the <a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a> is <a href="P_Ifp_Validation_ValidationSeverity_Information">Information</a>, <a href="P_Ifp_Validation_ValidationSeverity_Warning">Warning</a> or <a href="P_Ifp_Validation_ValidationSeverity_Error">Error</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_IValidationSummaryPresentationService_ShowValidationSummary_1">ShowValidationSummary(ValidationSummary, Boolean)</a></td><td>
Presents the outcome of a validation to the user if *showOnlyOnFailures* is `false` or if the <a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a> is <a href="P_Ifp_Validation_ValidationSeverity_Information">Information</a>, <a href="P_Ifp_Validation_ValidationSeverity_Warning">Warning</a> or <a href="P_Ifp_Validation_ValidationSeverity_Error">Error</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_IValidationSummaryPresentationService_ShowValidationSummary_2">ShowValidationSummary(ValidationSummary, Boolean, String)</a></td><td>
Presents the outcome of a validation to the user if *showOnlyOnFailures* is `false` or if the <a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a> is <a href="P_Ifp_Validation_ValidationSeverity_Information">Information</a>, <a href="P_Ifp_Validation_ValidationSeverity_Warning">Warning</a> or <a href="P_Ifp_Validation_ValidationSeverity_Error">Error</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_IValidationSummaryPresentationService_ShowValidationSummary_3">ShowValidationSummary(ValidationSummary, Boolean, String, String)</a></td><td>
Presents the outcome of a validation to the user if *showOnlyOnFailures* is `false` or if the <a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a> is <a href="P_Ifp_Validation_ValidationSeverity_Information">Information</a>, <a href="P_Ifp_Validation_ValidationSeverity_Warning">Warning</a> or <a href="P_Ifp_Validation_ValidationSeverity_Error">Error</a>.</td></tr></table>&nbsp;
<a href="#ivalidationsummarypresentationservice-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />