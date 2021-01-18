As already explained, CodeFlow should be designed as an ordered collection of loosely-coupled activities small enough to be delivered during few days. 

Let's say we are writing our next awesome library, where we use artificial intelligence to predict customer behaviors (loyalty, spending, etc ...).   


**First we create our context** 

Our context should be any class extending CodeFlowContext. 

```c# 
public class AiContext : CodeFlowContext
    {
        public List<Customer> Customers { get; set; } = new List<Customer>();
        public List<Order> Orders { get; set; } = new List<Order>();
        public decimal LoyaltyThreshold { get; set; }
        public decimal SpendingThreshold { get; set; }

        public AiContext()
        {
            ContextProperties["Customers"] = new ContextProperty(() => Customers, (obj) => { Customers = (List<Customer>)obj; });
            ContextProperties["Orders"] = new ContextProperty(() => Orders, (obj) => { Orders = (List<Order>)obj; });
            ContextProperties["LoyaltyThreshold"] = new ContextProperty(() => LoyaltyThreshold, (obj) => { LoyaltyThreshold = (decimal)obj; });
            ContextProperties["SpendingThreshold"] = new ContextProperty(() => SpendingThreshold, (obj) => { SpendingThreshold = (decimal)obj; });
        }
        public override T As<T>()
        {
            if (typeof(T) == typeof(AiContext))
                return this as T;
            throw new NotImplementedException();
        }
    }
```

Yes, of course you are probably asking yourself why we are writing these weird lines inside our constructor. The answer is simple, our codeflow context is shared between all activities and we only want to use untyped references to interface (ICodeFlowContext) in our activities.

For instance we can use the code bellow to access context properties or collections. 
```c# 
public void Execute(ICodeFlowContext context, params object[] inputs)
        {
            var loyaltyThreshold = context.GetValue<decimal>("LoyaltyThreshold");
            var customers = context.GetCollection<Customer>("Customers");
            // do any stuff ... 
        }
```


**Then we define the basic structure of our codeflow** 

let's create some simple classe to wrap our codeflow logic. 
```c# 
  public class AiCodeFlowWrapper
    {
        public void Run()
        {
            var aicodeFlow = new CodeFlow();
            aicodeFlow.StartNew(cfg => {
                cfg.WithContext(() =>
                {
                    return new AiContext(); 
                });
            })
            .Call((ctx, inputs) =>
            {
                Console.WriteLine("Hello World");
            })
            .Close();

            aicodeFlow.Execute();
        }
    }
```
We create a new CodeFlow instance with an AiContext and then we call a simple delegate to print a message after the execute method.  

Continue reading: [Middlewares](https://github.com/aceryan-consulting/aceryansoft.codeflow/wiki/Middlewares) 