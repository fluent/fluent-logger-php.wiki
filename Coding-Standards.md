# Coding Standards

## PHP Tag

use php tag. don't use others.

````
<?php

// don't need end tag.
````

these tags are not allowed.

````
<?
?>
<script type="php">
</script>
...
````

## Indent

4 spaces. do not use tab.

## Left braces placement

function and class declaration: next line

````
class A
{ // <- next line
    function abc()
    { // <- next line
    }
}
````

Others : end of line

````
if (true) { // putting left brace to end of line.

}
````

## Spaces

- before parenthesis
function declaretion and function call does not need space. otherwise need 1 space.

````
/* okay */
function abc()
{
}

/* don't put a space before left parentheses */
function abc ()
{
}

/* okay */
abc();

/* don't put a space before left parentheses */
abc ();

/* other statements requires 1 space */
if (true) {

}

/* need space */
if(true){

}

````

## within cases

don't put spaces within any brackets and parenthes.

````
/* okay */
array("a", "b", "c");

/* don't put spaces within parentheses */
array( "a", "b", "c" );
````

## DocComment

methods requires doc comment. class should have one.

````
    /**
     * <Summary>
     *
     * [Description]
     *
     * @param <Type> <VarName> <Explanation>
     * @return <Type> <Explanation>
     */
    public function doExec($handle)
    {
        foreach ($this->array as $obj) {
            /* @var <Type> $obj <Explanation> (this makes IDE friendly) */
        }
    }
````

fluent-logger-php uses Symfony2 like @api annotation.

- @api means:
this method signature will be keep this minor version.

# Version

````
<Major>.<Minor>.<Fix>
````

