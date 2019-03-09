# ValidationSummaryBuilderExtensions.ToValidator(*T*) Method 
 

Converts a <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule(T)</a> into an <a href="T_Ifp_Validation_IValidator_1">IValidator(T)</a>.

**Namespace:**&nbsp;<a href="N_Ifp_Validation">Ifp.Validation</a><br />**Assembly:**&nbsp;Ifp.Validation (in Ifp.Validation.dll) Version: 1.4.0

## Syntax

**C#**<br />
``` C#
public static IValidator<T> ToValidator<T>(
	this IValidationRule<T> rule
)

```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function ToValidator(Of T) ( 
	rule As IValidationRule(Of T)
) As IValidator(Of T)
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
generic<typename T>
static IValidator<T>^ ToValidator(
	IValidationRule<T>^ rule
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member ToValidator : 
        rule : IValidationRule<'T> -> IValidator<'T> 

```


#### Parameters
&nbsp;<dl><dt>rule</dt><dd>Type: <a href="T_Ifp_Validation_IValidationRule_1">Ifp.Validation.IValidationRule</a>(*T*)<br />The rule that get's converted into an <a href="T_Ifp_Validation_IValidator_1">IValidator(T)</a>.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the object to validate.</dd></dl>

#### Return Value
Type: <a href="T_Ifp_Validation_IValidator_1">IValidator</a>(*T*)<br />An <a href="T_Ifp_Validation_IValidator_1">IValidator(T)</a> that calls the *rule* on <a href="M_Ifp_Validation_IValidator_1_Validate">Validate(T)</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_Ifp_Validation_IValidationRule_1">IValidationRule</a>(*T*). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ifp_Validation_ValidationSummaryBuilderExtensions">ValidationSummaryBuilderExtensions Class</a><br /><a href="N_Ifp_Validation">Ifp.Validation Namespace</a><br />