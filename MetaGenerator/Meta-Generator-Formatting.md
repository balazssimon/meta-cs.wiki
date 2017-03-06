The Meta-Generator language is more powerful than other template languages, since it allows much better control over the formatting of the output.

The following formatting rules apply to templates:
* Empty lines are automatically deleted.
* An empty line appears in the output only if it is explicitly marked using the hat (^) sign.
* If a new line should not be added to the end of a line it can be marked using the backslash (\\) sign.

The following template demonstrates these rules:
```
template EmptyLines()
    Apple
^
    Pear

    Green
    [Empty1()]
    Blue

    Black
    [Empty2()]
    White

    First, \
Second, \
Third
end template

template Empty1()

end template

template Empty2()
^
end template
```

The *EmptyLines()* template outputs:
```
    Apple

    Pear
    Green
    Blue
    Black

    White
    First, Second, Third

```


If another template or function is called that returns multiple lines, those lines are written to the output with the same indentation. This indentation is the same whitespace that appears at the beginning of the line where the template of function is called. For example:
```
template Indent1()
    Indent1 - line 1
    [Indent2()]
    Indent1 - line 2
end template

template Indent2()
    Indent2 - line 1
	[Indent3()]
    Indent2 - line 2
end template

template Indent3()
    Indent3 - line 1
    Indent3 - line 2
end template
```

The *Indent1()* template outputs:
```
    Indent1 - line 1
        Indent2 - line 1
            Indent3 - line 1
            Indent3 - line 2
        Indent2 - line 2
    Indent1 - line 2
```

The preserving of indentation is a very powerful tool to maintain a readable output.
