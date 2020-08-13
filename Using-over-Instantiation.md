## Create an instance

```AutoMoqFixture``` inherits from [Fixture](https://github.com/AutoFixture/AutoFixture/wiki/Cheat-Sheet) and all its features and extends it with further functions

Create an instance of ```AutoMoqFixture``` e.g. in your Constructor. If you want to write log messages to the test output, you must pass the instance of ITestOutputHelper.

```csharp
public class AutoMoqFixtureTests
{
        AutoMoqFixture _fixture;

        public AutoMoqFixtureTests(ITestOutputHelper logger)
        {
            _fixture = new AutoMoqFixture();                    
                      or
            //to write log messages to the test output 
            _fixture = new AutoMoqFixture(logger);
        }
```

#### Sample A
You can have your test class created by the framework (here e.g. `GroupedHostedService groupedHostedService`) and all its dependencies are created automatically

```csharp
[Fact]
public async Task StartAsync_WithDefaultModuleDescriptions_VerifyHostedServices_SuccessfullProcessing()
{
    var groupedHostedService = _fixture.Create<GroupedHostedService>();
    await groupedHostedService.StartAsync(CancellationToken.None);

    Assert.True(groupedHostedService.HasCompletedSuccessfull());
}
```

#### Sample B
If you want to test a member of a class property (here e.g. `CommandQueue commandQueue`), you have to register this object before the test class itself

```csharp
[Fact]
public async Task StartAsync_WithDefaultModuleDescriptions_VerifyHostedServices_SuccessfullProcessing()
{
    _fixture.Freeze<CommandQueue>();

    var groupedHostedService = _fixture.Create<GroupedHostedService>();

    await groupedHostedService.StartAsync(CancellationToken.None);

    Assert.True(groupedHostedService.HasCompletedSuccessfull());
    Assert.True(commandQueue.ProcessMessages);
}
```

#### Sample C
If you want to indicate that the parameter value should not have properties auto populated

```csharp
[Fact]
public async Task StartAsync_WithDefaultModuleDescriptions_VerifyHostedServices_SuccessfullProcessing()
{
    var queue= _fixture.Build<CommandQueue>()
                 .OmitAutoProperties()
                 .Create();
    _fixture.Inject(queue);

    var groupedHostedService = _fixture.Create<GroupedHostedService>();

    await groupedHostedService.StartAsync(CancellationToken.None);

    Assert.True(groupedHostedService.HasCompletedSuccessfull());
    Assert.True(commandQueue.ProcessMessages);
}
```

### Sample D
If you wand to `Setup` the behavior of a a Mock instance (here e.g. `Mock<IServiceManager> serviceManagerMock`)

```csharp
//If you wand an array in your test case, you have the ability to configure the count of that array e.g 5
[Fact]
public async Task StartAsync_WithDefaultModuleDescriptions_VerifyHostedServices_SuccessfullProcessing()
{
    //If you wand an array in your test case, you have the ability to configure the count of that array e.g 5
    var moduleDescriptionDummy = _fixture.CreateMany<ModuleDescription>(5);

    //you can change the behavior of a method by using 'Setup' as below
    var serviceManagerMock = _fixture.Create<Mock<IServiceManager>>();
    serviceManagerMock.Setup(p => p.GetAll()).Returns(moduleDescriptionDummy);
    _fixture.Inject(serviceManagerMock);

    var groupedHostedService = _fixture.Create<GroupedHostedService>();

    await groupedHostedService.StartAsync(CancellationToken.None);

    Assert.True(groupedHostedService.HasCompletedSuccessfull());
    Assert.True(commandQueue.ProcessMessages);
    serviceManagerMock.Verify(p => p.GetAll(), Times.Once);
}
```