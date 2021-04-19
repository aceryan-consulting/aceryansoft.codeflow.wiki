## Welcome
aceryansoft.codeflow is a C# simple, fluent and feature driven programming framework targeting .Net standard 2.0 and .Net framework 4.5.2

## Install 
Using nuget
``` powershell 
PM> Install-Package aceryansoft.codeflow
```
Using .net cli
``` powershell 
dotnet add package aceryansoft.codeflow
```

## Hello world 
let's follow the tradition and write our first hello world app :smiley: 
``` c#
using System;
using aceryansoft.codeflow.core;

namespace aceryan.codeflow.samples.HelloWorld
{
    public class HelloWorldCodeFlow
    {
        public void SampleCode()
        {
            var hello = new CodeFlow();
            hello.StartNew()
                 .Call((ctx, inputs) =>
                 {
                    Console.WriteLine("Hello world"); 
                 })
                 .Close();
            hello.Execute();
        }
    }
}
```
 
## Release Notes
Please read [Release notes](https://github.com/aceryan-consulting/aceryansoft.codeflow/blob/develop/src/release.notes.md).     
   
Continue reading: [Basic Concepts](https://github.com/aceryan-consulting/aceryansoft.codeflow/wiki/Basic-Concepts)

