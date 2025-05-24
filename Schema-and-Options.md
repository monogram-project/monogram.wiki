 🚧  WORK IN PROGRESS  🚧 

The first section of these notes explore possible options for restricting the allowed parses. In the second section we go further and explore extensions such as eliminating the use of `!` as a prefix marker, adjusting precedences and changing matching keywords.

# Restricted Grammer

The key characteristic of a restriction is that every text can be parsed as unrestricted Monogram with the same result. However, not all texts are allowed.  

## Permission based approach

The features I would like to support are as follows, with the usual interpretation that to pass an allowed/forbidden pair a symbol MUST be allowed and MUST NOT be forbidden with the tests applied in order. _Note that these regular expressions apply to the names and values in the abstract syntax tree, not the origin text_. 

```
# Defines a permission
datatype Permission<T> = Allowed(T) | Forbidden(T)
```

- Allowed and forbidden operators e.g. List<Permission<RegEx>>, default `[Allowed(⫽.*⫽)]`

- Allowed and forbidden form-pairs e.g. List<Permission<RegEx>>, default `[Allowed(⫽.*⫽)]`

- Allowed and forbidden labels e.g. List<Record<form=RegEx, labels=Permission<RegEx>>>, default `[(form=⫽.*⫽, labels=Allowed(⫽.*⫽))]`

- Allowed and forbidden prefix-brackets e.g. List<Permission<RegEx>>, default `[Allowed(⫽.*⫽)]`
- Allowed and forbidden separators within prefix-brackets e.g. List<Record<kind=RegEx, separators=Permission<RegEx>>, default `[(kind=⫽.*⫽, separators=[Allowed(⫽.*⫽)])]`

- Allowed and forbidden apply-brackets e.g. List<Permission<RegEx>>, default `[Allowed(⫽.*⫽)]`
- Allowed and forbidden separators within apply-brackets e.g. List<Record<kind=RegEx, separators=Permission<RegEx>>, default `[(kind=⫽.*⫽, separators=[Allowed(⫽.*⫽)])]`

## Functions with Pattern Matching

An alternative approach is to use a functional language to apply restrictions to the parsed result. The concept is to implement a top-level predicate function (e.g. `valid`) that takes the AST as an argument and returns Pass or Fail, where Fail contains a description of the issue.

```
datatype Result = Pass | Fail(message=String, culpits=List<(name=string, value=string)>])
```

# Extensions

Extensions make alterations to the grammar that preserve the basic structure whilst keeping the core structure of paired delimiters-with-interior-labels plus operator precedence. The kind of extensions that I have in mind are:

- Specifying operator precedence, e.g. `Map<Regex, Float>`, range 0 to 1
- Specifying prefix syntax forms, e.g. `Map<Regex, Option<Set<Label>>>`. 
  - These would not require `!` as a marker but equally would prevent them used as a form-pair.
- Specifying form-pairs such as `begin/end` rather than just `let/endblock` e.g. `Map<RegEx, Record<sub=Substitution, alpha=Set<Label>, beta=Set<Label>>`
  - The `alpha` set are labels like `else-if`
  - The `beta` set are labels like `else:`
  - Explicitly listed labels would not need a trailing `:` and would be restricted to their assigned form-pair.


