On this page you will find our code convention. Which dictates the style in which we will code the game.

# Codeconventions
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