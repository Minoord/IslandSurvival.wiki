On this page you will find our code convention. Which dictates the style in which we will code the game.

# Codeconventions
Naming

###### Classes:
Code | Conventie
:-----------|:------------
public class Enemy | The name of the Class is always in English and begins with a Capital letter.
public class EnemyShip | Use PascalCasing for Class names that consist of several words.
public class EnemyShip | A Class is always an 'object'. Examples are "Weapon", "Table", "TargetFollower".

###### Variables:
Code | Conventie
:-----------|:------------
private int _speed | Variable names are always in English and start with an underscore, followed by a lowercase.
private int _scrollSpeed | Use camelCasing for variables that consist of multiple words.
[SerializeField] private int scrollSpeed | Private Serialized Fields don't use an underscore.
public int Speed { get } = 5; | Properties (getters/setters) start with a Capital letter.

###### Functions / methods:
Code | Conventie
:-----------|:------------
Run(); | Method names are always in English and start with a Capital letter.
RunFast(); | Use PascalCasing for method names that consist of multiple words.
Shoot(); | Method names are always a verb: Shoot, Drive, Walk, Run, FollowTarget, etc.

###### Enums:
Code | Conventie
:-----------|:------------