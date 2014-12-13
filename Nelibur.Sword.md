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
