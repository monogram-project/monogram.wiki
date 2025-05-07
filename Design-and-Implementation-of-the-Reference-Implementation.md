# Grammar

The grammar of Monogram is, at its core, a simple operator-precedence grammar with expressions that are either simple or bracketed. Brackets come in two versions: heavyweight (like `while` ... `endwhile`) and lightweight (like `[` and `]`). The heavyweight brackets typically play the role of statements and lightweight brackets the role of expressions in programming languages, although these are not hard-and-fast.

The heavyweight brackets can punctuate their content with separators called 'labels' (e.g. `else:`). These help Monogram imitate the more elaborate statement syntax of real programming languages. For example:

```
if x:
   f( x )
else:
   default
endif
```

We allow prefix operators and prefix forms to extend this basic scheme. We interpret an operator as prefix when it occurs in an expression context rather than an operator context. And we mark prefix forms with an `!` and they simply read a sequence of expressions off the input that are terminated by a `;` or newline.

Unfortunately I cannot find an elegant way to include postfix operators or forms so they are not supported.

# Syntactic Roles

Monogram distinguishes the following syntactic roles:

- Literals: string and number e.g. `"yes"`, `0`
- Identifiers e.g. `foo`
- Lightweight brackets `()[]{}`
- Operators e.g. `+`, `**`
- Heavyweight brackets (a.k.a.) forms which come in opening/closing pairs e.g. `for`, `endfor`
- Labels e.g. `else:`, `else-if`

These roles are dynamically discovered in Monogram (although future versions will allow static configuration).

# Tokenizer

The monogram tool has a separate tokenization process from parse process. The initial tokenization phase can identify token boundaries but it can only roughly classify the tokens at this stage. In addition we update two flags on the tokens as we go - `PrecedencedByNewline` and `FollowedByWhitespace`. Furthermore the tokenizer keeps precise track of the boundaries (span) of its tokens. Here is the full structure of the token.

```go
type Token struct {
	Type                 TokenType // The type of token (Sign, Bracket, etc.)
	SubType              uint8     // The specific subtype of the token (if any)
	Text                 string    // The raw text of the token
	Specifier            string    // The specifier for the token (if any) for multi-line strings
	Span                 Span      // The span of the token in the source code
	PrecededByNewline    bool      // New field to indicate if the token is preceded by a newline
	FollowedByWhitespace bool      // New field to indicate if the token is followed by whitespace
	EscapeSeen           bool      // New field to indicate if an escape sequence was seen
	IsMultiLine          bool      // New field to indicate if the token is a multi-line string
	QuoteRune            rune      // New field to indicate the quote rune for strings
	NextToken            *Token    // The next token in the chain

	SubTokens []*Token // Subtokens for interpolated string tokens

	// Cache for precedence
	precValue int  // Cached precedence value
	precValid bool // Indicates if the precedence has been computed
	errFlag   bool // Cached error flag for precedence validity
}
```

# Classifier

An intermediate phase is needed to identify the identifiers being used as heavyweight brackets. For example, you cannot know that `def` is a heavyweight bracket matched by `enddef` until you encounter the `enddef`. As a result, the reference implementation makes no attempt to parse-as-it-goes. Instead it reads in the entire input as a string, creates a full array of tokens, classifies the tokens further, and then finally performs a parse.

The intermediate classification pass marks tokens as open/close heavyweight brackets. Additionally it threads all the tokens into a singly-linked list, which simplifies writing predicates that involve look-aheads and the flags. However, even this classification is not entirely final because some classification can only be done in the context of the parse.

# Parser

## Core Algorithm

The parse phase is written as a recursive descent parser with operator precedence at its core. The algorithmic structure for this is shown below in Python:

```py
class Parser:
    def readExprPrec(self, outer_prec: int) -> Node:
        lhs = self.readPrimaryExpr()
        while self.hasMoreInput():
            token = self.peekToken()
            t_prec = token.precedence()
            if t_prec <= outer_prec:
                operator = token.readToken()
                rhs = self.readExprPrec(t_prec)
                lhs = OperatorNode(operator, lhs, rhs)
            else:
                break
        return lhs
```

The method `readExprPrec` is the core of the parser, built on `readPrimaryExpr`. The latter is responsible for parsing literals, bracketed expressions and literal expressions.

Heavyweight brackets are responsible for the syntactic richness of Monogram and also most of the complexity of the parser. The first wrinkle is that heavyweight brackets have their contents broken up with labels _but_ inside lightweight brackets there are no labels. So the parser has to keep track of whether it is inside a heavy or light weight brackets at all times. This is achieved by passing a context parameter into both `readExprPrec` and `readPrimaryExpr`. 

The context parameter consists of a couple of bits, which we ideally want to pass by value rather than reference, to avoid updates leaking out to upper dynamic scopes. So an int with some supporting functions is ideal.

```py
# Context is passed by value, so in Python would be modelled with 2-bits in an int.
def insideForm( context ): return (context & 0b01) != 0
def setInsideForm( content, value: bool ) -> int: return ( context & 0b10 ) | (0b01 if value else 0b00) 
def acceptNewline( context ): return context & 0b10
def setAcceptNewline( context, value: bool ) -> int: return ( context & 0b01 ) | (0b10 if value else 0b00)
```

This makes the algorithm look a bit more like this:

```py
class Parser:
    def readExprPrec(self, outer_prec: int, context: int) -> Node:
        lhs = self.readPrimaryExpr(context)
        while self.hasMoreInput():
            token = self.peekToken()
            t_prec = token.precedence()
            if t_prec <= outer_prec:
                operator = token.readToken()
                rhs = self.readExprPrec(t_prec, context)
                lhs = OperatorNode(operator, lhs, rhs)
            else:
                break
        return lhs
```

Inside a heavyweight context, an identifier token immediately followed by a colon-token is classified as a label. Note that 'immediately followed by' means no whitespace between the two tokens, which obviously uses the `FollowedByWhitespace` flag.

## Nodes

The parser returns `Node` objects, which are deliberately modelled on my cut-down version of XML, code-named [MinXML](https://github.com/sfkleach/minxml), which proved very successful in [a previous project](https://github.com/spicery/ginger). They consist of a name, some string-valued attributes and a list of children. Here's the Go version followed by a possible Python version.

```go
type Node struct {
    Name     string            // The name of the node
    Options  map[string]string // Attributes (name-value pairs)
    Children []*Node           // Child nodes
}
```

```py
class Node:
    def __init__(self, name, attrs=None, children=None):
        self._name = name
        self._attrs = attrs if attrs is not None else {}
        self._children = children if children is not None else []
```

Although this is a very flexible data type for an AST it has definite disadvantages relative to a structured type that breaks out all the sub-cases. So instead of having a separate type for different node you have different literal strings, which is a bit messy. Here's the list of strings it uses for node names, option keys and option values.

```go
const NameForm = "form"
const NamePart = "part"
const NameUnit = "unit"
const NameApply = "apply"
const NameArguments = "arguments"
const NameDelimited = "delimited"
const NameGet = "get"
const NameIdentifier = "identifier"
const NameInvoke = "invoke"
const NameNumber = "number"
const NameOperator = "operator"
const NameString = "string"
const NameJoin = "join"
const NameJoinLines = "joinlines"
const NameInterpolate = "interpolation"

const OptionValue = "value"
const OptionsDecimalValue = "decimal"
const OptionName = "name"
const OptionKind = "kind"
const OptionSeparator = "separator"
const OptionKeyword = "keyword"
const OptionSpan = "span"
const OptionSyntax = "syntax"
const OptionQuote = "quote"
const OptionSpecifier = "specifier"
const OptionSrc = "src"

const ValueInfix = "infix"
const ValuePrefix = "prefix"
const ValueSurround = "surround"
const ValueComma = "comma"
const ValueSemicolon = "semicolon"
const ValueUndefined = "undefined"
```