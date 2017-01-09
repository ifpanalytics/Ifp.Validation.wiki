# ValidationFunction(*T*) Delegate
 

The ValidationFunction(T) delegate defines a function that can validate another object. The signature is the same as in <a href="M_Ifp_Validation_IValidationRule_1_ValidateObject">ValidateObject(T)</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation.TestProxy (in Ifp.Validation.TestProxy.dll) Version: 0.0.0.0

## Syntax

**C#**<br />
``` C#
public delegate ValidationOutcome ValidationFunction<T>(
	T objectToValidate
)

```

**VB**<br />
``` VB
Public Delegate Function ValidationFunction(Of T) ( 
	objectToValidate As T
) As ValidationOutcome
```

**C++**<br />
``` C++
generic<typename T>
public delegate ValidationOutcome^ ValidationFunction(
	T objectToValidate
)
```

**F#**<br />
``` F#
type ValidationFunction = 
    delegate of 
        objectToValidate : 'T -> ValidationOutcome
```


#### Parameters
&nbsp;<dl><dt>objectToValidate</dt><dd>Type: *T*<br />The object to validate.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to validate.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a><br />A <a href="T_Ifp_Validation_ValidationOutcome">ValidationOutcome</a> that represents the result of the validation.

## See Also


#### Reference
<a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />