# Problem Statement

The question: What is the V-approach for a design pattern where
- you have a default implementation and several specialisation
- the default implementation consists of multiple functions, often calling each other
- in the specialisation, you often want to replace only 1 or few aspects (functions) of the default implementation
- it would be nice if the default implementation could be extended, without the need to make modifications to all the specialisations. Such as add an additional method in between, because a new specialisation would benefit from it. 

In Java (or other object oriented languages with some sort of inheritance), I would do the following (pseudo code):

```
public class MyDefault {
    public void   fn_1(String name) { fn_2(name + "a") }
    public void   fn_2(String text) { fn_3("Hello " + text) }
    public void   fn_3(String text) { fn_4("*bold*" + text + "*bold*") }
    public String fn_4(String text) { return text.to_lower_case() }
}

public class Spec1 extends MyDefault {
    public void   fn_3(String text) { fn_4("*green*" + text + "*green*") }
}

public class Spec2 extends MyDefault {
    public void   fn_1(String text) { fn_2(text) }
}

public class Spec3 extends MyDefault {
    public void   fn_1(String text) { fn_2(text) }
    public void   fn_3(String text) { return text.to_upper_case() }
}
```

In my real current V-code I copy & paste the default implementation, and then make the modifications needed. Because it is copy & paste, I must be careful to update all specialisations, if some core logic is being changed. And of course, it happened already, that I missed something. Ofcourse we all know, copy & paste is bad, and the implementation is fragile and error prone. 

I understand V is not object oriented and probably never will be. I'm fine with that. Instead V has Sum-types and interfaces. But I yet have to find a design pattern for this problem in V.


