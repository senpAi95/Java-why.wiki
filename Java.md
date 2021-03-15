Welcome to the Java-why wiki!

# Anti-Patterns

String Concatenation:
```Java
String s = "";
for (Person p : persons) {
    s += ", " + p.getName();
}
s = s.substring(2); //remove first comma
```

vs

```Java
StringBuilder sb = new StringBuilder(persons.size() * 16); // well estimated buffer
for (Person p : persons) {
    if (sb.length() > 0) sb.append(", "); // the JIT optimizes the if away out of the loop (peeling)
    sb.append(p.getName);
}
```

Lost StringBuffer performance

```Java
StringBuffer sb = new StringBuffer();
sb.append("Name: ");
sb.append(name + '\n');
sb.append("!");
...
String s = sb.toString();
```

vs

```Java
StringBuilder sb = new StringBuilder(100);
sb.append("Name: ");
sb.append(name);
sb.append("\n!");
String s = sb.toString();
```

Converting numbers to Strings
```Java
"" + set.size()
new Integer(set.size()).toString() 
```

vs

```Java
Integer.toString(set.size())
```

Overkill initialization

```Java
public class B {
    private int count = 0;
    private String name = null;
    private boolean important = false;
}
```
vs

```Java
public class B {
    private int count;
    private String name;
    private boolean important;
}
```

