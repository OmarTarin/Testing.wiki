Welcome to the Testing wiki!

# Unit Test utility for testing purposes

## Benefits
- Automatic object initialization
- simple code readability
- simple code maintainability
- concentration only on the test case

we combine three libraries 
- Moq for mocking
- AutoFixture to create object out of the box
- Divergic.Logging.Xunit to write log messages to the test output

and make the usability easier.

Another weakness is that IServiceProvider automatically creates mocked objects like ```Mock<some class>```

There are two ways to use them
- Using over [annotation](https://github.com/OmarTarin/Testing/wiki/Using-over-Annotation)
- Using create a [instance](https://github.com/OmarTarin/Testing/wiki/Using-over-Instantiation)

### Links
- https://github.com/roryprimrose/Divergic.Logging.Xunit
- https://github.com/AutoFixture/AutoFixture
- https://github.com/moq/moq4

For better understanding it will be helpful to know the following [Autofixture Cheat-Sheet](https://github.com/AutoFixture/AutoFixture/wiki/Cheat-Sheet)
