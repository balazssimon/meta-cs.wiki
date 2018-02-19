Expessions and variable declarations in the Meta-Generator language have the same syntax as in C#. However, for readability reasons, control statements are different.

The Meta-Generator language supports the following control statements:
* return
* if
* switch
* typed switch
* while
* repeat
* loop

## return statement

The return statement has the same syntax as in C#, and it can only be used within a function. Templates cannot have return statements.

The following examples show how variables can be declared, and how the return statement can be used:
```
template SumT1(int a, int b)
    [int sum = a+b]
	[int prod]
	[prod = a*b]
    The sum of [a]+[b] is [sum]
    The product of [a]*[b] is [prod]
end template

function int SumF1(int a, int b)
	int sum = a+b;
	int prod;
	prod = a*b;
    return sum;
end function
```

If the *SumT1* template is called with a=3 and b=5, the following will be returned:
```
    The sum of 3+5 is 8
    The product of 3*5 is 15
```

Note that the variable declarations and variable assignments do not appear in the template output. This ensures that helper variables can be calculated inside a template without putting their values to the output unintentionally.


## if statement

The *if* control statement allows conditional execution. An *if* statement has the following syntax:
```
    if (condition1)
        // ...
    else if (condition2)
        // ...
    else if (condition3)
        // ...
    else
        // ...
    end if
```

The *else if* and *else* branches are optional, but the whole *if* statement must be closed with *end if*. The curly braces of C# are replaced with these constructs, since an *if* statement can also appear in a template and these constructs provide better readability.

The following examples show how the *if* control statement can be used in templates and functions:
```
template IfT1(int a, string msg)
	[if (a > 0)]
positive
	[else if (a < 0)]
negative
	[else]
[msg]
	[end if]
end template

function string IfF1(int a, string msg)
	if (a > 0)
		return "positive";
	else if (a < 0)
		return "negative";
	else
		return msg;
	end if
end function

template IfT2()
Templates:
    [IfT1(1, "hello")]
    [IfT1(-1, "hello")]
    [IfT1(0, "hello")]
Functions:
    [IfF1(1, "hello")]
    [IfF1(-1, "hello")]
    [IfF1(0, "hello")]
end template
```

The output of the *IfT2* template is:
```
Templates:
    positive
    negative
    hello
Functions:
    positive
    negative
    hello
```

## switch statement

The *switch* control statement allows discriminating cases based on different values. A *switch* statement has the following syntax:
```
    switch (variable)
    case value1:
        // ...
    case value2, value3:
        // ...
    default:
        // ...
    end switch
```

The number of cases is arbitrary, and they are optional. The default branch is also optional. The cases of a switch statement cannot continue through each other, the *switch* statement is only an abbreviation of a series of *if-else* statements. The above example is equivalent to:
```
    if (variable == value1)
        // ...
    else if (variable == value2 || variable == value3)
        // ...
    else
        // ...
    end if
```

The following examples show how the *switch* control statement can be used in templates and functions:
```
template SwitchT1(int a, string msg)
	[switch (a)]
	[case 1:]
one
	[case 2:]
two
	[case 3, 4:]
three or four
	[default:]
[msg]
	[end switch]
end template

function string SwitchF1(int a, string msg)
	switch (a)
	case 1: return "one";
	case 2: return "two";
	case 3, 4: return "three or four";
	default: return msg;
	end switch
end function

template SwitchT2()
Templates:
    [SwitchT1(1, "hello")]
    [SwitchT1(3, "hello")]
    [SwitchT1(0, "hello")]
Functions:
    [SwitchF1(1, "hello")]
    [SwitchF1(4, "hello")]
    [SwitchF1(0, "hello")]
end template
```

The output of the *SwitchT2* template is:
```
Templates:
    one
    three or four
    hello
Functions:
    one
    three or four
    hello
```

## typed switch statement

Sometimes a decision must be made based on the type of a value, and then the value must be cast to its specific type to be able to access its specific members. The typed switch statement helps with this problem.

Suppose we have the following classes defined in the C# code:
```csharp
    public class Person
    {
        public string Name { get; set; }
    }

    public class Student : Person
    {
        public string StudentId { get; set; }
    }

    public class Baby : Person
    {
        public DateTime BirthDate { get; set; }
    }
```

Then we can use these types also in the generators. The following example shows how a typed switch statement looks like:
```
template TypedSwitchT1(Person p)
	[switch (p)]
	[type as Student:]
[p.StudentId]
	[type as Baby:]
[p.BirthDate]
	[default:]
[p.Name]
	[end switch]
end template

function string TypedSwitchF1(Person p)
	switch (p)
	type as Student: return p.StudentId;
	type as Baby: return p.BirthDate.ToString();
	default: return p.Name;
	end switch
end function
```

Note that although the input parameter *p* is of type *Person*, in the *type as* branches we can use the type specific parts of *p*, since *p* is always casted to the appropriate type inside a *type as* branch.

The *case* branches and the *type as* branches can also be mixed with each other, for example:
```
template TypedSwitchT2(Person p)
	[switch (p)]
	[case null:]
null
	[type as Student:]
[p.StudentId]
	[end switch]
end template

function string TypedSwitchF2(Person p)
	switch (p)
	case null: return "null";
	type as Student: return p.StudentId;
	end switch
	return "";
end function
```

## for statement

For statements are for iterating through values.

A for statement has the following syntax:
```
for (init declaration; end condition; step expression)
    // ...
end for
```

The following examples show how the *for* control statement can be used in templates and functions:
```
template ForT1()
	[for (int i = 0; i < 5; ++i)]
[i]
	[end for]
end template

function void ForF1()
	for (int i = 0; i < 5; ++i)
		Console.WriteLine(i);
	end for
end function
```

## while statement

While statements are for iterating as long as a condition is true.

A while statement has the following syntax:
```
while (condition)
    // ...
end while
```

The following examples show how the *while* control statement can be used in templates and functions:
```
template WhileT1()
	[int n = 0]
	[while (n < 5)]
[n++]
	[end while]
end template

function void WhileF1()
	int n = 0;
	while (n < 5)
		Console.WriteLine(n++);
	end while
end function
```

## repeat statement

Repeat statements are for iterating until a condition becomes true. Their bodies are executed at least once.

A repeat statement has the following syntax:
```
repeat
    // ...
until (condition)
```

The following examples show how the *repeat* control statement can be used in templates and functions:
```
template RepeatT1()
	[int n = 0]
	[repeat]
[n++]
	[until (n < 5)]
end template

function void RepeatF1()
	int n = 0;
	repeat
		Console.WriteLine(n++);
	until (n < 5)
end function
```

## loop statement

Loop statements provide a useful way of traversing object graphs. Loop statements are translated to cascaded for-each statements in C#.

A loop statement has the following syntax:
```
loop (start->next1->next2)
    // ...
end loop
```

The number of next elements is arbitrary, it can be zero or more. The start and the next elements form a loop-chain, and they are called the loop-chain items.

The following example shows how to use a loop statement:
```
template LoopT1(IEnumerable<Person> persons)
	[loop (p:persons)]
[p.Name]
	[end loop]
end template

function void LoopF1(IEnumerable<Person> persons)
	loop (p:persons)
		Console.WriteLine(p.Name);
	end loop
end function
```

The *LoopF1* function is equivalent to the following C# code:
```csharp
void LoopF1(IEnumerable<Person> persons)
{
	foreach (var p in persons)
	{
		Console.WriteLine(p.Name);
	}
}
```

The loop-chain can be continued with members (properties or method calls) of the previous loop-chain item. For example:
```
template LoopT2(IEnumerable<Person> persons)
	[loop (p:persons->n:Name)]
[n]
	[end loop]
end template

function void LoopF2(IEnumerable<Person> persons)
	loop (p:persons->n:Name)
		Console.WriteLine(n);
	end loop
end function
```

These also list the names of the persons. The prefix of a chain item can be omitted if the member name is a viable local variable name in the context. If the prefix is omitted, the value of the chain item can be referenced with the member name:
```
template LoopT3(IEnumerable<Person> persons)
	[loop (p:persons->Name)]
[Name]
	[end loop]
end template

function void LoopF3(IEnumerable<Person> persons)
	loop (p:persons->Name)
		Console.WriteLine(Name);
	end loop
end function
```

The *LoopF3* function is equivalent to the following C# code:
```csharp
void LoopF3(IEnumerable<Person> persons)
{
	foreach (var p in persons)
	{
		foreach (var Name in new string[] { p.Name })
		{
			Console.WriteLine(Name);
		}
	}
}
```

The *typeof* loop-chain item is a special item and it is used for filtering objects of specific types:
```
template LoopT4(IEnumerable<Person> persons)
	[loop (p:persons->typeof(Baby)->bd:BirthDate)]
[bd]
	[end loop]
end template

function void LoopF4(IEnumerable<Person> persons)
	loop (p:persons->typeof(Baby)->bd:BirthDate)
		Console.WriteLine(bd);
	end loop
end function
```

Note that after the *typeof* loop-chain item we can reference the type specific members.

The items of the loop can also be filtered using a where expression:
```
template LoopT5(IEnumerable<Person> persons)
	[loop (p:persons->b:typeof(Baby) where b.BirthDate.Year > 2000 && b.Name.StartsWith("A"))]
[b.Name]
	[end loop]
end template

function void LoopF5(IEnumerable<Person> persons)
	loop (p:persons->b:typeof(Baby) where b.BirthDate.Year > 2000 && b.Name.StartsWith("A"))
		Console.WriteLine(b.Name);
	end loop
end function
```

*LoopT5* and *LoopF5* list the names of all babies born after the year 2000 and whose name start with the letter 'A'.

Another important feature of the loop-statement is the *separator*. Separators are used when generating a list of values and they have to be separated by a special string (usually a comma). Separators are always strings and can be defined in loops as follows:
```
template LoopT6(IEnumerable<Person> persons)
	[loop (p:persons; separator sep = ", ")]
[p.Name][sep]\
	[end loop]
end template

function void LoopF6(IEnumerable<Person> persons)
	loop (p:persons; separator sep = ", ")
		Console.Write(p.Name);
		Console.Write(sep);
	end loop
end function
```

The number of separators is always one less than the number of items, hence, the separator is not printed after the last item (it will be the empty string).

Sometimes we need to decide whether the loop has any items to visit at all. For this purpose we can use the special *hasloop* function. The parameter of this function is a loop header. The function returns true if the loop would yield at least one result. It returns false if there are no results, i.e. the body of the loop would never execute. For example:
```
template LoopT7(IEnumerable<Person> persons)
	[if (hasloop(p:persons where p.Name.StartsWith("A")))]
Persons whose name start with the letter 'A':
		[loop (p:persons; separator sep = ", ")]
[p.Name][sep]\
		[end loop]
	[end if]
end template

function void LoopF7(IEnumerable<Person> persons)
	if (hasloop(p:persons where p.Name.StartsWith("A")))
		Console.WriteLine("Persons whose names start with the letter 'A':");
		loop (p:persons where p.Name.StartsWith("A"); separator sep = ", ")
			Console.Write(p.Name);
			Console.Write(sep);
		end loop
	end if
end function
```



