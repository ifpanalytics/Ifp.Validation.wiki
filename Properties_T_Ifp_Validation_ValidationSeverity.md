# ValidationSeverity Properties
 

The <a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_AllowsCancel">AllowsCancel</a></td><td>
If `true` the process can be canceled by the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_CausesCancel">CausesCancel</a></td><td>
If `true` the process will be canceled in any case.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ifp_Validation_ValidationSeverity_Error">Error</a></td><td>
One of the default severities. Returns a instance of <a href="T_Ifp_Validation_ValidationSeverity_ErrorSeverity">ValidationSeverity.ErrorSeverity</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ifp_Validation_ValidationSeverity_Information">Information</a></td><td>
One of the default severities. Returns a instance of <a href="T_Ifp_Validation_ValidationSeverity_InformationSeverity">ValidationSeverity.InformationSeverity</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a></td><td>
If `true` the severity will be treated as an error and will be presented to the user. This is true for all severities except <a href="P_Ifp_Validation_ValidationSeverity_Success">Success</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_SeverityAsNumber">SeverityAsNumber</a></td><td>
Returns a number to allow comparison between <a href="T_Ifp_Validation_ValidationSeverity">validation severities</a>. This number is used by the <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a> to calculate the <a href="P_Ifp_Validation_ValidationSummary_Severity">Severity</a> by looking for the highest severity of all <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ifp_Validation_ValidationSeverity_Success">Success</a></td><td>
One of the default severities. Returns a instance of <a href="T_Ifp_Validation_ValidationSeverity_SuccessSeverity">ValidationSeverity.SuccessSeverity</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_Ifp_Validation_ValidationSeverity_Warning">Warning</a></td><td>
One of the default severities. Returns a instance of <a href="T_Ifp_Validation_ValidationSeverity_WarningSeverity">ValidationSeverity.WarningSeverity</a>.</td></tr></table>&nbsp;
<a href="#validationseverity-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />