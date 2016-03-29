# How to create a custom validation rule

If you need to implement a custom validation rule, you only need to implement your own validator class. The aeFXValidationTest demo app provides a small example how this might look like and work. 

Validator classes use a base class that brings up most of the necessary behaviour. When declaring the class, the most important decision is: "Which type of JavaFX control should be validated by your validation rule?". The example is meant for any class that extends from TextInputControl. 

```java 
/**
 * A sample validator that only allows "Apples", "Peas" or "Bananas". 
 */
public class CustomValidator extends FXAbstractValidator<TextInputControl, FXValidation> {

  @Override
  public void validate(TextInputControl control, FXValidation annotation) throws ValidationException {
    List<String> validInput = Arrays.asList("Apples", "Peas", "Bananas");

    // Step 1 - Evaluate the input and set the isValid property accordingly:
    this.isValid.set(validInput.contains(control.getText()));

    // Step 2 - Tell the validation framework if the input is invalid - throw a 
    // ValidationException with a proper message:
    if (!this.isValid.get()) {
      throw new ValidationException("Only Apples, Peas or Bananas!");
    }
  }
}
```

Next, you override the validate() method and implement your custom validation logic. Your custom validate() implementation must adhere to the same contract that is used by all validators of the framework: 

+ First, evaluate the input, according to your requirements.
+ Then, set the isValid property to the validation result (true or false)
+ At last, if the isValid property value is false, throw a ValidationException.

When you want to apply your validation rule and the new validator class to a control, you use the @FXValidation annotation. In the controller class, this might look like this: 

```java 
/** 
 * The controller class
 */
public class FXMLDocumentController implements Initializable {

  /**
   * 
   */
  @FXML
  @FXValidation(validation = CustomValidator.class)
  private TextField tfCustomInput;
 
  // ...
```

Please note: At present, custom validators and the custom validation annotations behave a little bit different from the default validation rules concerning the validation message. Not only technically from the frameworks's perspective, but also when one needs to code custom validator, it seemed to be a more consequent and convenient solution to define the message in the validator class. The current implementation does not use a "message" attribute in the annotation. This might come with future commits if there is need for this.