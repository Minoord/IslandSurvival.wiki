On this page you will find our code convention. Which dictates the style in which we will code the game.

# Code Conventions
Naming

###### Classes:
Code | Conventie
:-----------|:------------
public class Player | The name of the Class is always in English and begins with a Capital letter.
public class PlayerMovement | Use PascalCasing for Class names that consist of several words.
public class PlayerMovement | A Class is always an 'object'. Examples are "Weapon", "Table", "TargetFollower".

###### Variables:
Code | Conventie
:-----------|:------------
private float _damage | Variable names are always in English and start with an underscore, followed by a lowercase.
private float _damageAmount | Use camelCasing for variables that consist of multiple words.
[SerializeField] private float damageAmount | Private Serialized Fields don't use an underscore.
public float Damage { get } = 10; | Properties (getters/setters) start with a Capital letter.

###### Functions / methods:
Code | Conventie
:-----------|:------------
Jump(); | Method names are always in English and start with a Capital letter.
ShootTarget(); | Use PascalCasing for method names that consist of multiple words.
Attack(); | Method names are always a verb: Attack, Shoot, Walk, Sprint, etc.

###### Enums:
Code | Conventie
:-----------|:------------
public enum DamageTypes | Enum names are always in English and start with a Capital letter.
public enum DamageTypes | Use PascalCasing for Enum names that consist of multiple words.
public enum EnemyIds | Enum names always indicate a collection. DamageTypes, EnvironmentIds, EnemyIds, etc.

###### Namespaces:
Code | Conventie
:-----------|:------------
namespace Enemy | Namespace names are always in English and start with a Capital letter.
namespace Enemy | Use PascalCasing for namepsace names that consist of multiple words.

###### BaseClasses:
Code | Conventie
:-----------|:------------
public class Enemy | The name of a baseclass always represents a 'baseObject', such as "weapon, ability, menu, etc.

## Variable Decleration
#### Placing
Declare method variables at the start of your code block. 
```c#
public void myMethod(){
	var variable1;     	// beginning of method block
	if (condition){
    		var variable2; 	// beginning of "if" block
    		...
	}
}
```
#### Use of var
Use 'var' instead of a type for method variables. 
```c#
var name = "name";
var damage = 50f;
```
#### Use references
Use local variables to reference long object statements.
```c#
var distanceThreshold = 5f;
var playerPosition = gameObject.transform.position;
var l = enemies.Count;
for (int i = 0; i < l; i++)
{
        var enemy = enemies[i];
        var enemyPosition = enemy.transform.position;
        var distanceToPlayer = Vector3.Distance(playerPosition, enemyPosition);
        var isInRange = distanceToPlayer <= distanceThreshold;
	if (isInRange) enemy.Attack();
}
```
## if() statements
```c#
if(condition) statements;

if(condition)
     longStatements;

else if(condition) statements;

else if(condition)
     longStatements;

else statements;
```
## for() statements
```c#
for (int i = 0; i < enemies.Count; i++)
{
     statements;
}
```
###### Tip:
Create a local variable of the collection you want to loop over. This prevents the application constantly recalculating the length to the memory. Which increases performance.
```c#
int l = enemies.Count;
for (int i = 0; i < l; i++)
{
     statements;
}
```
# General Best Practises
Use prefixes in your variable names, such as "currentPlayer", "targetEnemy", "newObject", etc.
```c#
public void Shoot(GameObject target, Bullet newBullet)
{
     // fire newBullet at target
}
```
### DRY - Don't Repeat Yourself
Prevent repeating code whenever possible. This prevents having to apply the same change in multiple places when expanding functionality in your code.
<br>
// Insert DRY example here

### Everything is private by default
When you need to grant access to a variable to other classes, use getters & setters. Only make public Methods when you are absolutely sure other classes should be allowed access to this class.

### Single Responsibility Principle
Every class only has 1 responsibility.
<br>
// Insert example code for SRP.

### Code Readability
Code Readability is a big priority. The intention of your code needs to become clear as soon as possible. Examples of this are ordening chunks of code into methods with clear names that describe what the chunck of code does, or introducing a variable instead of constantly repeating long lines of code.

### Configurable Code
Make sure that you consider the Unity Editor when writing your code. What variables should be accessible, what methods should be callable? Etc. This increases code reusability.

### Open Closed Principle
When writing your code, try to make your code 'open' for later extensions, but closed to any direct adjustments. Meaning that to extend the code, you should not have to edit existing code.

### If() Statements
If statements should only really be used to check a true/false statement, not to switch behaviour. Try to prevent code smell!