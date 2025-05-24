 🚧  WORK IN PROGRESS  🚧 

The first section of these notes explore possible options for restricting the allowed parses. In the second section we go further and explore extensions such as eliminating the use of `!` as a prefix marker, adjusting precedences and changing matching keywords.

# Restricted Grammer

The key characteristic of a restriction is that every text can be parsed as unrestricted Monogram with the same result. However, not all texts are allowed. The features I would like to support are:

- Allowed and forbidden operators
  - Allowed e.g. by List<Regex>, default `[⫽.*⫽]`
  - Forbidden e.g. by List<RegEx>, default `[]`

- Allowed and forbidden form-pairs
  - Allowed e.g. by List<RegEx>, default `[⫽.*⫽]`



# Extensions

Extensions make alterations to the grammar that preserve the basic structure whilst keeping the core structure of paired delimiters-with-interior-labels plus operator precedence. The kind of extensions that I have in mind are:

- Specifying operator precedence, e.g. `Map<Regex, Float>`, range 0 to 1
- Specifying prefix syntax forms, e.g. `Map<Regex, Option<Set<Label>>>`. 
  - These would not require `!` as a marker but equally would prevent them used as a form-pair.
- Specifying form-pairs such as `begin/end` rather than just `let/endblock` e.g. `Map<RegEx, Record<sub=Substitution, alpha=Set<Label>, beta=Set<Label>>`
  - The `alpha` set are labels like `else-if`
  - The `beta` set are labels like `else:`
  - Explicitly listed labels would not need a trailing `:` and would be restricted to their assigned form-pair.


