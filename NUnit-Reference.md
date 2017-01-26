

## References
[NUnit Constraint Model](https://github.com/nunit/docs/wiki/Constraint-Model)
## Check for Null 
Assert.That(obj, !Is.Null, "Object can't be null");

## String Test
`Assert.That("car", Is.TypeOf<string>(), "car is not of type string");`

`Assert.That(!string.IsNullOrEmpty("car"), "car can't be empty");`


## Int Test
`Assert.That(3, Is.TypeOf<int>(), "3 is not of type int");`

`Assert.That(7, Is.GreaterThan(0) , "7 can't be less than 0");`

`Assert.That(1, Is.EqualTo(1), "1 should be equal to 1");`