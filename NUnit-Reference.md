## String Test
`Assert.That("car", Is.TypeOf<string>(), "car is not of type string");`

`Assert.That(string.IsNullOrEmpty("car"), "car can't be empty");`


## Int Test
`Assert.That(3, Is.TypeOf<int>(), "1 is not of type int");`

`Assert.That(7, Is.GreaterThan(0) , "ClientID can't be less than 0");`