# IValidationRule(*T*) Interface
 

Classes that validate other objects should implement this interface. Classes that implement this interface can be combined to rules sets by the <a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T)</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public interface IValidationRule<in T>

```

**VB**<br />
``` VB
Public Interface IValidationRule(Of In T)
```

**C++**<br />
``` C++
generic<typename T>
public interface class IValidationRule
```

**F#**<br />
``` F#
type IValidationRule<'T> =  interface end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to validate.</dd></dl>&nbsp;
The IValidationRule(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ifp_Validation_IValidationRule_1_CausesValidationProcessToStop">CausesValidationProcessToStop</a></td><td>
Returns true if the <a href="T_Ifp_Validation_RuleBasedValidator_1">RuleBasedValidator(T)</a> should not proceed validation tests in case the validation returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> with <a href="P_Ifp_Validation_ValidationSeverity_IsAnError">IsAnError</a>. This is useful to prevent further processing of rules in cases where all the following rules will also fail. A typical use case is a check for `objectToValidate == null`.</td></tr></table>&nbsp;
<a href="#ivalidationrule(*t*)-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_IValidationRule_1_ValidateObject">ValidateObject</a></td><td>
Checks the *objectToValidate* and returns a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.</td></tr></table>&nbsp;
<a href="#ivalidationrule(*t*)-interface">Back to Top</a>

## Remarks
You should not implement this interface directly. Use <a href="T_Ifp_Validation_ValidationRule_1">ValidationRule(T)</a> as base class instead.

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br /><a href="T_Ifp_Validation_ValidationRule_1">Ifp.Validation.ValidationRule(T)</a><br /><a href="T_Ifp_Validation_ValidationRuleDelegate_1">Ifp.Validation.ValidationRuleDelegate(T)</a><br />