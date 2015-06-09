This trigger allows you to validate against a regular expression.
Properties:
- `Value` : The string value you want to evaluate against an expression (required)
- `Expression` : The regular expression used for match evaluation (required)
- `Options` : Regular expression option enum flag (optional - defaults to 'None')

###Example
Evaluate an email in the textbox 'emailTextBox':
```xml
<triggers:RegexStateTrigger Value="{x:Bind emailTextBox.Text, Mode=OneWay}"
		Expression="^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,4}$"
		Options="IgnoreCase"
		/>
```
![regextrigger](https://cloud.githubusercontent.com/assets/1378165/8049580/d72c561e-0e15-11e5-9ea4-4cb861966be9.gif)

