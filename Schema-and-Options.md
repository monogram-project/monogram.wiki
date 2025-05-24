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

- Allowed and forbidden labels e.g. List<Record<form=RegEx, labels=Permission<RegEx>>>, default `[(form: ⫽.*⫽, labels: Allowed(⫽.*⫽))]`

- Allowed and forbidden prefix-brackets e.g. List<Permission<RegEx>>, default `[Allowed(⫽.*⫽)]`
- Allowed and forbidden separators within prefix-brackets e.g. List<Record<kind: RegEx, separators: Permission<RegEx>>, default `[(kind: ⫽.*⫽, separators: [Allowed(⫽.*⫽)])]`

- Allowed and forbidden apply-brackets e.g. List<Permission<RegEx>>, default `[Allowed(⫽.*⫽)]`
- Allowed and forbidden separators within apply-brackets e.g. List<Record<kind: RegEx, separators: Permission<RegEx>>, default `[(kind: ⫽.*⫽, separators: [Allowed(⫽.*⫽)])]`

### Possible concrete syntax

Using identifiers for categories, `⫽...⫽` for regexs, `[...]` for lists, `(...)` for tuples and prefix `+`/`-` for allowed/forbidden.

```
# Default
operator => [ +⫽.*⫽ ]

# Forbid brackets as function-apply
apply => [ -⫽brackets⫽ ]
```

## Functions with Pattern Matching

An alternative approach is to use a functional language to apply restrictions to the parsed result. What follows here is a sketch of the general concept - it is not a specific proposal. And the functional language is pseudo-code and not a real programming language. The concept is to implement a top-level predicate function (e.g. `valid`) that takes the AST as an argument and returns Pass or Fail, where Fail contains a description of the issue.

```
# The culprits are name-value pairs in the form of a named-tuple.
datatype Result = Pass | Fail(message: String, culprit: Term)
```

The abstract syntax tree would be represented as a tagged-datatype where the attributes and children were available as lists for matching.

```
datatype Attribute = Kind | Separator | Value | ...
type AttributePair = (Attribute, String)
type Description = /* An opaque type available to the system for generating good error messages */

# Contents are another named-tuple.
type Contents = (attributes: List<AttributePair>, children: List<Term>, description: Description)

# A tagtype is a special algebraic datatype where the constructors all share exactly the 
# same content-type. As a consequence unwrapping (deconstructing) the value yields a 
# single type, so is automatically available.
tagtype Term<Contents> = Form | Number | ...

# And a handy service function that gets the children from a term.
children(term) => unwrap(term).children
```

This design allows for easy recursion. For example to disallow brackets as function-application, you could write:
```
# The '=' sign allows for keeping hold of the whole variable as well as the deconstructed parts.
# The '?' sign is for further qualifying matches and is read as "where".
valid(term = Apply(attrs, kids)) ? Brackets.in(attrs) => Fail('Brackets cannot be used like an index').culprit(term)
# The `all` function applies its first argument to all the elements of the second argument.
valid(term) => valid.all(children(term))
```

# Extensions

Extensions make alterations to the grammar that preserve the basic structure whilst keeping the core structure of paired delimiters-with-interior-labels plus operator precedence. The kind of extensions that I have in mind are:

- Specifying operator precedence, e.g. `List<(Regex, Float)>`, range 0 to 1
  - Includes infix identifiers and their precedence
- Specifying prefix syntax forms and their labels, e.g. `List<Regex, Set<RegEx>>`. 
  - These would not require `!` as a marker but equally would prevent them used as a form-pair.
- Specifying form-pairs and their labels such as `begin/end` rather than just `let/endblock` e.g. `List<RegEx, Record<sub=RegExSubstitution, alpha=Set<Label>, beta=Set<Label>>`
  - The `alpha` set are labels like `else-if`
  - The `beta` set are labels like `else:`
  - Explicitly listed labels would not need a trailing `:` and would be restricted to their assigned form-pair.


