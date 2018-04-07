This fork aims to add performance testing features to an existing Unit Testing library: Moq.

# Basics

```csharp
var performanceContext = new PerformanceContext();
var mockIngredient = new Mock<IIngredient>(performanceContext, MockBehaviour.Default);
mockIngredient.Setup(x => x.GetPrice()).With(new TimeSpan(1000)).Returns(10);
var kitchen = new Kitchen(mockIngredient.Object);

performanceContext.Run(() => kitchen.Refill());

Assert.True(performanceContext.TimeTaken.Ticks < 2000);
```

This is the quickest way to use the library as of now. All time measurements are assumed to be milliseconds. We plan to extend the library to work with TimeSpans.

The main addition is that of a PerformanceContext class, which serves as a wrapper around the test for performance measurement. We also added the With verb to Moq's setup language. This allows the user to specify the time taken by each setup.

# Performance Models

```csharp
var performanceContext = new PerformanceContext();
var mockIngredient = new Mock<IIngredient>(performanceContext, MockBehaviour.Default);
mockIngredient.Setup(x => x.GetPrice()).With(new GaussianDistributionPerformanceModel(1000, 50)).Returns(10);
var kitchen = new Kitchen(mockIngredient.Object);

performanceContext.Run(() => kitchen.Refill());

Assert.True(performanceContext.TimeTaken.Ticks < 2000);
```

The With verb can also take an implementation of IPeformanceModel. We provide a list of basic implementations already:
* ConstantPerformanceModel: returns a constant time
* UniformDistributionPerformanceModel: samples the time taken from a uniform distribution
* GaussianDistributionPerformanceModel: samples the time taken from a Gaussian distribution
* LogNormalDistributionPerformanceModel: samples the time taken from a lognormal distribution
* WeibullDistributionPerformanceModel: samples the time taken from a Weibull distribution
* CauchyDistributionPerformanceModel: samples the time taken from a Cauchy distribution
* ExponentialDistributionPerformanceModel: samples the time taken from an exponential distribution

# Visualisation (WIP)
We intend to provide visualisation and reporting methods. In development are two types of visualisations:
* Time Rankings: return the list of known setups, from the longest estimated time to the shortest.
* Timeline: returns a visual timeline of the events. For now the only events are mocked dependency calls.

# Known Issues
Slight inaccuracy (around 0.1 seconds). This is mostly due to the way Moq intercepts dependency calls.