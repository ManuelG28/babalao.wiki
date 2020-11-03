# Babalao's programming style guide

In this guide it is covered the basic guidelines that we MUST consider to get a high interoperability regarding our project development. We set some programming styles based on [PSR-12](https://www.php-fig.org/psr/psr-12/)

## 1. Files

### 1.1 File names

Every file will be named in an intuitive way related to its content.
It will not be able to have more than one **class** declarated into the same file. 

### 1.2 PHP tags

The tags allowed in PHP code will only be **<? Php** or **<?=**.

### 1.3. Encoding characters

Files MUST be encoded in **UTF-8**.

### 1.4. Use of *side effects*

A file will be able to declare a new symbol (a function, class, enumeration, etc.) or include logic with *side effects* but no both at the same time. 

**Note:** Let a *side effect* be any action outside of a symbol declaration. Side effects cover things such as output production (*echo*), extern files including (which are not part of some symbol functionality), changing system configurations, etc.

## 2. Symbols declaration

### 2.1. Namespaces and classes

Every class is into a file as itself and in a namespace of at least one level.

Classes MUST be declared in **StudlyCaps**.

The opening brace for the class MUST go on its own line; the closing brace for the class MUST go on the next line after the body.

An instance of a class declaration in a right way:

```php
<?php
namespace Vendor\Model;

class Foo
{
    //code
}
```


**Note:** *class* term refers to every type of the same: class, interface, enumeration, etc.

### 2.2. Constants

Class constants MUST be declared in **UPPER_CASE** and **underscore** as separator.


Example of correct use of constants:

```php
<?php
namespace Vendor\Model;

class Foo
{
    const DATE_APPROVED = '2012-06-01';
    const VERSION = '1.0';
}
```

### 2.3. Properties

Class properties MUST be declared in **under_score**.

Visibility MUST be declared on all properties.

**Remark:** Indicate property types always as possible.

Example of correctly written properties:

```php
<?php

namespace Vendor\Package;

class ClassName
{
    public $foo = null;
    public static int $bar_count = 0;
}
```

### 2.4. Methods

Methods MUST be declared in **camelCase**

Visibility MUST be declared on all methods.

The opening brace MUST go on its own line, and the closing brace MUST go on the next line following the body. 

Avoid redundant documentation:

```php
// Good
class Url
{
    public static function fromString(string $url): Url
    {
        // ...
    }
}

// Bad: The description is redundant, and the method is fully type-hinted.
class Url
{
    /**
     * Create a url from a string.
     * @param string $url
     * @return \Spatie\Url\Url
     */
    public static function fromString(string $url): Url { //Bad: open brace is not in its own line
        // ...
    }
}
```

Example of a correctly written method declaration:

```php
<?php
namespace Vendor\Model;

class Foo
{
    public function aFoo()
    {

    } 
}
```

### 2.5. if, else if, else statements

Always use curly brackets.

An if structure looks like the following. Note the placement of parentheses and braces; and that else and elseif are on the same line as the closing brace from the earlier body.

```php
// Good
if ($expr1) {
    // if body
} elseif ($expr2) {
    // elseif body
} else {
    // else body;
}

// Bad
if ($condition) ...
```

### 2.6. while, do while, for and foreach blocks

A while statement looks like the following. Note the placement of parentheses, and braces.

```php
<?php
while ($expr) {
    // structure body
}

do {
    // structure body;
} while ($expr);

for ($i = 0; $i < 10; $i++) {
    // for body
}

foreach ($iterable as $key => $value) {
    // foreach body
}

```