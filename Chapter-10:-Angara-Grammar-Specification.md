**Notation:**
*   `UPPERCASE`: A terminal symbol (a token from the Lexer).
*   `lowercase`: A non-terminal symbol (a rule in the grammar).
*   `->`: "is defined as".
*   `|`: "or".
*   `{ ... }`: Grouping.
*   `[ ... ]`: Optional (0 or 1 time).
*   `( ... )*`: Repetition (0 or more times).
*   `( ... )+`: Repetition (1 or more times).
*   `"text"`: A literal string.

---

#### 1. Top-Level Declarations

```ebnf
program        -> { declaration }* EOF_TOKEN ;

declaration    -> foreign_decl
               | [ "export" ] { class_decl | trait_decl | contract_decl | data_decl | enum_decl | func_decl | var_decl }
               | statement ;

foreign_decl   -> "foreign" { foreign_header | foreign_func | foreign_data } ;

foreign_header -> STRING ";" ;
foreign_func   -> func_decl ; // A func_decl with no body
foreign_data   -> data_decl ; // A data_decl with no constructor logic

var_decl       -> { "let" | "const" } IDENTIFIER "as" type [ "=" expression ] ";" ;
```

#### 2. Statements

```ebnf
statement      -> expr_stmt
               | if_stmt
               | while_stmt
               | for_stmt
               | return_stmt
               | throw_stmt
               | try_stmt
               | break_stmt
               | block_stmt
               | ";" ; // Empty statement

expr_stmt      -> expression ";" ;
if_stmt        -> "if" "(" { expression | let_binding } ")" block_stmt [ "orif" if_stmt | "else" block_stmt ] ;
let_binding    -> "let" IDENTIFIER "=" expression ;
while_stmt     -> "while" "(" expression ")" block_stmt ;
for_stmt       -> "for" "(" { for_initializer | ";" } [ expression ] ";" [ expression ] ")" block_stmt
               | "for" "(" IDENTIFIER "in" expression ")" block_stmt ;
for_initializer-> var_decl | expr_stmt ;
return_stmt    -> "return" [ expression ] ";" ;
throw_stmt     -> "throw" expression ";" ;
try_stmt       -> "try" block_stmt "catch" "(" IDENTIFIER ")" block_stmt ;
break_stmt     -> "break" ";" ;
block_stmt     -> "{" { declaration }* "}" ;
```

#### 3. Type System Declarations

```ebnf
func_decl      -> "func" IDENTIFIER "(" [ param_list ] ")" [ "->" type ] { block_stmt | ";" } ;
param_list     -> parameter { "," parameter }* ;
parameter      -> IDENTIFIER "as" type ;

class_decl     -> "class" IDENTIFIER [ "inherits" IDENTIFIER ] [ "uses" IDENTIFIER { "," IDENTIFIER }* ] [ "signs" IDENTIFIER { "," IDENTIFIER }* ] "{" { class_member }* "}" ;
class_member   -> [ "public" | "private" ] ":"
               | [ "static" ] { var_decl | func_decl } ;

trait_decl     -> "trait" IDENTIFIER "{" { func_decl }* "}" ; // func_decl must have no body
contract_decl  -> "contract" IDENTIFIER "{" { var_decl | func_decl }* "}" ; // func_decl must have no body

data_decl      -> "data" IDENTIFIER "{" { var_decl }* "}" ;
enum_decl      -> "enum" IDENTIFIER "{" [ enum_variant { "," enum_variant }* ] "}" ;
enum_variant   -> IDENTIFIER [ "(" type { "," type }* ")" ] ;
```

#### 4. Type Annotations

```ebnf
type           -> base_type [ "?" ] ;
base_type      -> simple_type | generic_type | record_type | function_type ;
simple_type    -> IDENTIFIER | "nil" | "string" | "i64" | ... | "c_ptr" ;
generic_type   -> "list" "<" type ">" ;
record_type    -> "{" [ record_field { "," record_field }* ] "}" ;
record_field   -> IDENTIFIER ":" type ;
function_type  -> "function" "(" [ type { "," type }* ] ")" "->" type ;
```

#### 5. Expressions (in order of precedence, lowest to highest)

```ebnf
expression     -> assignment ;
assignment     -> call [ assignment_op assignment ] ;
assignment_op  -> "=" | "+=" | "-=" | "*=" | "/=" ;

ternary        -> nil_coalescing [ "?" expression ":" ternary ] ;
nil_coalescing -> logical_or [ "??" nil_coalescing ] ;
logical_or     -> logical_and { "||" logical_and }* ;
logical_and    -> equality { "&&" equality }* ;
equality       -> comparison { ( "!=" | "==" ) comparison | "is" type }* ;
comparison     -> term { ( ">" | ">=" | "<" | "<=" ) term }* ;
term           -> factor { ( "-" | "+" ) factor }* ;
factor         -> unary { ( "/" | "*" | "%" ) unary }* ;

unary          -> { "!" | "-" } unary
               | call ;

call           -> primary { "(" [ arg_list ] ")" | "." IDENTIFIER | "[" expression "]" }* ;
arg_list       -> expression { "," expression }* ;

primary        -> NUMBER_INT | NUMBER_FLOAT | STRING | "true" | "false" | "nil"
               | IDENTIFIER
               | "this"
               | "super" [ "." IDENTIFIER ]
               | "(" expression ")"
               | list_literal
               | record_literal
               | match_expr
               | sizeof_expr
               | retype_expr ;

list_literal   -> "[" [ expression { "," expression }* ] "]" ;
record_literal -> "{" [ IDENTIFIER ":" expression { "," IDENTIFIER ":" expression }* ] "}" ;

match_expr     -> "match" "(" expression ")" "{" [ match_case { "," match_case }* ] "}" ;
match_case     -> "case" pattern ":" { expression | block_stmt } ;
pattern        -> ( IDENTIFIER | "_" ) | ( IDENTIFIER { "." IDENTIFIER }* [ "(" IDENTIFIER ")" ] ) ;

sizeof_expr    -> "sizeof" "<" type ">" "(" ")" ;
retype_expr    -> "retype" "<" type ">" "(" expression ")" ;
```

