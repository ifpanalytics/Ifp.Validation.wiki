# InformationSeverity Properties
 

The <a href="T_Ifp_Validation_ValidationSeverity_InformationSeverity">ValidationSeverity.InformationSeverity</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_InformationSeverity_AllowsCancel">AllowsCancel</a></td><td>
Returns `false`. The user should only be informed. To allow cancellation use <a href="T_Ifp_Validation_ValidationSeverity_WarningSeverity">ValidationSeverity.WarningSeverity</a> instead.
 (Overrides <a href="P_Ifp_Validation_ValidationSeverity_AllowsCancel">ValidationSeverity.AllowsCancel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_InformationSeverity_CausesCancel">CausesCancel</a></td><td>
Returns `false`. Information allows continuation of the process.
 (Overrides <a href="P_Ifp_Validation_ValidationSeverity_CausesCancel">ValidationSeverity.CausesCancel</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a></td><td>
If `true` the severity will be treated as an error and will be presented to the user. This is true for all severities except <a href="P_Ifp_Validation_ValidationSeverity_Success">Success</a>.
 (Inherited from <a href="T_Ifp_Validation_ValidationSeverity">ValidationSeverity</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_Ifp_Validation_ValidationSeverity_InformationSeverity_SeverityAsNumber">SeverityAsNumber</a></td><td>
Returns `10`.
 (Overrides <a href="P_Ifp_Validation_ValidationSeverity_SeverityAsNumber">ValidationSeverity.SeverityAsNumber</a>.)</td></tr></table>&nbsp;
<a href="#informationseverity-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationSeverity_InformationSeverity">ValidationSeverity.InformationSeverity Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />