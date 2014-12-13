### Nelibur.Sword is a library to take with you in the battle of Clean Code

## What to read
* [Extended Thread Pool](http://www.codeproject.com/Articles/27358/Extended-Thread-Pool) your own extensible and configurable Thread Pool.
* [Dynamic Visitor Pattern](http://www.codeproject.com/Articles/563043/Dynamic-Visitor-Pattern)
* [MayBe monad: usage examples](http://www.codeproject.com/Articles/845601/MayBe-monad-usage-examples)

## Some useful types
* `Option<T>`
* `Visitor`
* etc

## `Option<T>`

`Option<T>` it's MayBe monad like `Nullable<T>`, if value can be null, use `Option<T>`. `Option<T>` doesn't has struct constrain like `Nullable<T>`. That's all what you need to know about this monad.

```csharp
private static EmailRequest GetEmailRequest()
{
    return new EmailRequest { Recipient = "John Doe" };
} 
````
### Do sample

This example shows how to execute an action if email request is not `null`.

```csharp
private static void DoSample()
{
    GetEmailRequest()
        .ToOption()
        .Do(x => ExecuteAction(x));
} 
````

### Where sample

This example shows how to filter data, for example we want execute an action only on valid `EmailRequest`

```csharp
private static void DoWithWhereSample()
{
    GetEmailRequest()
        .ToOption()
        .Where(x => x.IsValid())
        .Do(x => ExecuteAction(x));
} 
````

### Map sample

Another simple example. We want to check `EmailRequest`, if a request is valid create an `Email` and execute an action on the email instance

```csharp
private static void MapSample()
{
    GetEmailRequest()
        .ToOption()
        .Where(x => x.IsValid())
        .Map(x => Email.From(x))
        .Do(x => ExecuteAction(x));
} 
````

### Match sample

Match is similar to `Map`function, but it execute an `Action<T>` if input predicate is `true`

```csharp
private static void MatchSample()
{
    GetEmailRequest()
        .ToOption()
        .Where(x => x.IsValid())
        .Map(x => Email.From(x))
        .Match(x => IsLuckyRecipient(x.Recipient), x => ExecuteLuckyAction(x))
        .Do(x => ExecuteAction(x));
} 
````

### MatchType sample

MatchType is similar to `Match` function, but execute an `Action<Target>` only if type of input value is the same as target type.

```csharp
private static void MatchTypeSample()
{
    GetEmailRequest()
        .ToOption()
        .Where(x => x.IsValid())
        .Map(x => Email.From(x))
        .MatchType<HappyEmail>(x => Console.WriteLine("Happy"))
        .MatchType<QuickEmail>(x => Console.WriteLine("Quick"))
        .Do(x => Console.WriteLine(x));
} 
````