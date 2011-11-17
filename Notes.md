### [Home](https://github.com/OrangeLabsUK/2c/wiki/Home) > Notes
Notes about anything that doesn't quite fit into the base sections.

# Maths
Some useful math operations that you should know by heart.

### How to find the angle between two vectors
http://www.youtube.com/watch?v=98C7iv8OcnI

cos( angle ) = dotProduct( a, b ) / ( a.length() * b.length() )

function dotProduct(a, b)
{
   return ( a.x * b.x ) + ( a.y * b.y ) + (a.z * b.z );
}

function vector.length()
{
   return ( x * x ) + ( y * y ) + ( z * z );
}

arccos( result ) = angle;