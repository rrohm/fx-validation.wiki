# How to create a custom validation rule

If you need to implement a custom validation rule, you only need to implement your own validator class. The aeFXValidationTest demo app provides a small example how this might look like and work. 

Validator classes use a base class that brings up most of the necessary behaviour. When declaring the class, the most important decision is, which type of JavaFX control should be validated by your validation rule. The example is meant for any class that extends from TextInputControl. 

```java 
public class CustomValidator extends FXAbstractValidator<TextInputControl, FXValidation> {

}
```