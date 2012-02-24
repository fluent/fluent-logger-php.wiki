# Coding Standards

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
