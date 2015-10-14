# Motivation

# Sample Code
```java
public interface Component {
    void performOperation();
}
```

```java
public class ComponentImpl implements Component {
    public void performOperation() {
        System.out.println("Doing work in the base component");
    }
}
```

```java
public class DecoratorA implements Component {
    Component mComponent;

    public DecoratorA(Component component) {
        mComponent = component;
    }

    public void performOperation() {
        System.out.println("Adding functionality with Decorator A");
        mComponent.performOperation();
    }
}

public class DecoratorB implements Component {
    Component mComponent;

    public DecoratorB(Component component) {
        mComponent = component;
    }

    public void performOperation() {
        mComponent.performOperation();
        System.out.println("Adding functionality with Decorator B");
    }
}
```

```java
Component baseComponent = new ComponentImpl();

Component decoratedComponent =
    new DecoratorB(new DecoratorA(baseComponent));

decoratedComponent.performOperation();

// Output:
// Adding functionality with Decorator A
// Doing work in the base component
// Adding functionality with Decorator B
```


# Other Uses

# References
* [Decorator Pattern - TutorialsPoint](http://www.tutorialspoint.com/design_pattern/decorator_pattern.htm)
* [Design Patterns - Gang of Four](https://en.wikipedia.org/wiki/Design_Patterns)
