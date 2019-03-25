Here are reproducible examples of the errors listed in `{argh}`:


``` r
> mutttate()
Error in mutttate() : could not find function "mutttate"
> 
> mean$Species
Error in mean$Species : object of type 'closure' is not subsettable
> 
> "a" + "n"
Error in "a" + "n" : non-numeric argument to binary operator
> 
> library(rieojtiorejtjreio)
Error in library(rieojtiorejtjreio) : 
  there is no package called ‘rieojtiorejtjreio’
> 
> fkopkfokzpofr
Error: object 'fkopkfokzpofr' not found
> 
> ```
Error: attempt to use zero-length variable name
> 
> 1 + 2 (3)
Error: attempt to apply non-function
> 
> plop <) 12
Error: unexpected ')' in "plop <)"
> 
> read.csv("fiezjfijeziofj.csv")
Error in file(file, "rt") : cannot open the connection
In addition: Warning message:
In file(file, "rt") :
  cannot open file 'fiezjfijeziofj.csv': No such file or directory
> 
> x <- function(plop = c("a", "b")){
+   plop <- match.arg(plop)
+ }
> x(3)
Error in match.arg(plop) : 'arg' must be NULL or a character vector
```