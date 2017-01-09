# IValidationRule(*T*) Properties
 

The <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a> generic type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_IValidationRule_1_CausesValidationProcessToStop">CausesValidationProcessToStop</a></td><td>
Returns true if the <a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T)</a> should not proceed validation tests in case the validation returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> with <a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a>. This is useful to prevent further processing of rules in cases where all the following rules will also fail. A typical use case is a check for `objectToValidate == null`.</td></tr></table>&nbsp;
<a href="#ivalidationrule(*t*)-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T) Interface</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />