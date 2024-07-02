## Introduction
The Visitor Pattern is a design pattern that allows operations to be performed on a set of objects without changing the classes of the objects. It enables adding new operations to existing object structures without modifying the structures themselves. This pattern typically involves two hierarchies: one for the objects being visited (elements) and one for the visitors, which define the operations to be performed on the elements.

The tree is immutable. If you want to change parts of the tree you can use a rewriting visitor explained below.

## The Visitor
The following C# code demonstrates an implementation of the Visitor Pattern using a generic interface IVisitor<TReturn> that returns a value of type TReturn.

```csharp
public interface IVisitor<out TReturn>
{
    TReturn Visit(AstNode node);

    IEnumerable<TReturn> Visit(BlockNode block)
    {
        var result = new List<TReturn>();

        foreach (var child in block.Children)
        {
            result.Add(Visit(child));
        }

        return result;
    }
}
```

### Interface IVisitor<TReturn>
The IVisitor<TReturn> interface defines the signatures of the visit methods that will be implemented by concrete visitor classes. The method Visit(AstNode node) is an abstract method that will be implemented by concrete visitors to perform operations on AstNode objects.

### Method Visit(BlockNode block)
The method Visit(BlockNode block) is a concrete implementation within the interface that returns a list of results for the BlockNode's children. It iterates through all children of a BlockNode and recursively calls the Visit(AstNode node) method on each child. The results are collected in a list and returned as an IEnumerable<TReturn>.

There is also a non returning variant of the visitor interface.

To print the tree you can use the `PrintVisitor` which builds a string.

## Rewriting the tree

To make it more comfortable to rewrite certain parts of the tree you can implement a visitor that implements the Rewriter class. The rewriter has implemented methods for all standard node types which you can override. 

