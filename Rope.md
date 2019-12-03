This page details the current features of the rope (still in development)

To create a rope, much like the binary tree, the following is needed

```php
use PhpTrees\Rope;

$r = new PhpTrees\Rope();

//or, with a default value

$r = new PhpTrees\Rope("Hello World!");
```

The length of the rope can be determined with the length functions

```php
$r = new PhpTrees\Rope("Hello World!");
$r->length(); //in this case 12
```

in a similar fashion, the character at a specific index can also be found

```php
$r = new PhpTrees\Rope("Hello World!");
$r->index(0); //'H'
$r->index(5); //'5' 
$r->index(11); //'11'
```

There are several functions provided to the rope through the RopeFunctions File (included by composer by default) to assist with common rope actions listed below.

2 Ropes can also be concatenated through the use of the concatRope function

```php
$r = new PhpTrees\Rope("Hello");
$r2 = new PhpTrees\Rope(" World!");

$r3 = concatRope($r, $r2); //rope now contains, 'Hello World!'
```