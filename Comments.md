If you want to add a comments in your text files you do it by starting the line with a # (whitespaces are ignored) like this

```gherkin
# this is a comment with leading spaces which is allowed`
```

This is **not** a legal comment, the entire row is treated as a step
```gherkin
Given a number #only integers allowed
```