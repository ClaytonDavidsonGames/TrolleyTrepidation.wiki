# Programming Rules to Follow
These rules will ensure that our code is readable and consistent
## Follow the Rules Below
- For global class variables, put them at the top of the class, with new lines between unrelated variables to increase readability.
```
private int health;
private int healthRegenTimer;

private bool isTouchingGround;

void Start()
{

}
```
- Camel case variable names e.g. variableName
- Pascal case for class, function, and property names e.g. ClassName
- Refrain from using public variables. Most variables DON'T need to be exposed to the editor. If something is desperately needed in another class, use a property
- Keep all braces on new lines
```
if (true)
{

}
```
- Use meaningful variable names e.g. returnedTrolleyCount
- If a line of code is too long, e.g. (multi condition if statement), write it on multiple lines
```
if (reallyLongBooleanConditionOne
&nbsp;&nbsp;&nbsp;&nbsp;&& reallyLongBooleanConditionTwo
&nbsp;&nbsp;&nbsp;&nbsp;&& reallyLongBooleanConditionThree)
{
&nbsp;&nbsp;&nbsp;&nbsp;// Do stuff
}
```
- Make sure functions only do ONE thing, abstraction, abstraction, abstraction
- Same with classes. Classes should be responsible for one thing. With an exception for the Game Controller
- COMMENT your code as you go! Class multi-line comment at the top of the file. Method single line comment at the top of the method. In-line comment for variable description and for confusing or mathematical code.
- If in doubt, follow Unity code guidelines which can be found here: <a href="http://wiki.unity3d.com/index.php?title=Csharp_Coding_Guidelines&oldid=17000">Code Guidelines</a>