# IValidator(*T*) Interface
 

A validator takes an object of type *T* and performs a validation. The result of the validation is represented by a collection of <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> wrapped in a <a href="T_Ifp_Validation_ValidationSummary">ValidationSummary</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public interface IValidator<in T>

```

**VB**<br />
``` VB
Public Interface IValidator(Of In T)
```

**C++**<br />
``` C++
generic<typename T>
public interface class IValidator
```

**F#**<br />
``` F#
type IValidator<'T> =  interface end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to validate.</dd></dl>&nbsp;
The IValidator(T) type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ifp_Validation_IValidator_1_Validate">Validate</a></td><td>
Validate an object and return the <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> objects wrapped in a <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a>.</td></tr></table>&nbsp;
<a href="#ivalidator(*t*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />