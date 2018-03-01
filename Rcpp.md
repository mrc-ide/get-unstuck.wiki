# TOC

1. [Debugging Rcpp code without mega crash](#debugging-rcpp-code-without-mega-crash)
2. [Demystify missing symbol error messages](#demystify-missing-symbol-error-messages)
3. [Fail to compile due to missing ISO C++ standard](#fail-to-compile-due-to-missing-iso-c-standard)
4. [Streamlining program flow between R and C++](#streamlining-program-flow-between-r-and-c)
5. [Making RcppList with more than 20 elements](#making-rcpplist-with-more-than-20-elements)
6. [Including non boost packages within Rcpp](#including-non-boost-packages-within-rcpp)
7. [R crashes every other time package loaded](#r-crashes-every-other-time-package-loaded)

## Debugging Rcpp code without mega crash

When C++ code fails inside something like VisualStudio or Xcode it tends to give you some clue as to what went wrong. On the other hand, when it fails within R it tends to crash spectacularly with no warning!

There are a few ways to debug Rcpp code, but here is one very simple method that works on Mac (if someone could add equivalent instructions for PC that would be very useful). First, open terminal and run the following lines:

```
R -d lldb
run
```

This will run R from within terminal while also using a debugger. You can write any normal R commands here and it will be the same as if they were typed in ordinary R. Send the commands that originally caused R to crash. You should get a slightly more elegant crash with some more information about what went wrong. To get even more info use the command 

`bt`

to get a backtrace of where the issue came from. Although it's not quite as good as debugging in VisualStudio, it may provide some clues.


## Demystify missing symbol error messages

Sometimes you might get an error message that complains of a "Symbol not found" inside a function that *resembles* one of your functions, but the function name also contains a bunch of crazy letters. This is because C++ encodes functions into a low-level assembler name that uniquely identifies the function (remember that functions can be "overloaded" to do multiple things with the same function name, so this unique identifier is necessary). This process is called mangling, and in order to make sense of the error message we need to demangle it. This can be done by typing the command

`c++filt`

followed by the mangled function name into the console, which will then return the demangled function name, giving you more of a clue as to where the bug lies.


## Fail to compile due to missing ISO C++ standard

Some commonly used C++ functions and methods may have been introduced fairly recently, for example, the `gamma_distribution` was only introduced in C++ 11. If any of these methods are used within Rcpp code then R must be using the correct version of C++, otherwise you will get an error like

"This file requires compiler and library support for the upcoming ISO C++ standard"

You can solve this problem in a couple of ways. If you only want to get the code working on your current machine you can force R to use a particular version of C++ by setting compiler flags:

`Sys.setenv("PKG_CXXFLAGS"="-std=c++11")`

If you are writing an Rcpp package and want to make sure the correct version of C++ is used on any machine that downloads it, you need to add the following to the DESCRIPTION file:

`+SystemRequirements: C++11`

Obviously this example is for C++ 11, but you can alter as needed.


## Streamlining program flow between R and C++

There are many ways to pass values between R and C++ code, but one way that I found useful when starting out was to make use of Rcpp::List objects. These have the advantage of holding multiple data types and mapping to R lists in an intuitive way. For example, we could create an R function that passes a list of arguments to an Rcpp function like this:

```
# example R function
myFunction <- function(a=5, b=1:10) {

   # create argument list
   argList <- list(a=a, b=b)

   # call Rcpp function using argList as input
   rawOutput <- myFunction_Rcpp(argList)

   # do some post-processing of raw output
   ret <- as.data.frame(rawOutput)

   # return final output
   return(ret)
}
```

and on the C++ side of things we would have:

```
// example Rcpp function
Rcpp::List myFunction_Rcpp(Rcpp::List argList) {
   
   // extract arguments from Rcpp list and recast in native C++ style
   double a = Rcpp::as<double>(argList["a"]);
   vector<double> b = Rcpp::as<vector<double> >(argList["b"]);

   // (do something with these parameters)
   vector<double> myOutput(a,b[0]);

   // return output as Rcpp list
   return Rcpp::List::create(Rcpp::Named("prevalence")=myOutput);
}
```

Notice that both the input and output of the Rcpp function are Rcpp lists, but all the actual work inside the function is done using standard C++ types. Proficient C++ users may want to make use of other Rcpp methods like `Rcpp::NumericVector`, but for beginners this method keeps things simple as C++ code can be ported over directly without too much work.


## Making Rcpp::List with more than 20 elements

Short Rcpp lists can be created using following method:

```
return Rcpp::List::create(Rcpp::Named("prevalence")=prevalence_vector,
                          Rcpp::Named("incidence")=incidence_vector);
```

However, this method is only meant as short-hand, and comes with the limitation that lists can only hold 20 elements. To make longer lists you need something more like this:

```
Rcpp::List ret(21);
for (int i=0; i<21; i++) {
   ret[i] = Rcpp::wrap(myOutput[i]);
}
```

The names of elements in this list can then be set separately using `ret.names() = myNames;`, where `myNames` is an `Rcpp::StringVector` with the same number of elements as `ret`.

## Including non boost packages within Rcpp

The *BH* package contains a number of boost headers that allow a degree of boost functionality to be used within Rcpp. This can be simply done by including BH within ```LinkingTo:``` in your package DESCRIPTION and then including the necessary header where appropriate along with `[[Rcpp::depends(BH)]] ` before the function using boost. For example (example from Dirk on [StackOverflow](https://stackoverflow.com/questions/16131462/how-to-use-boost-library-in-c-with-rcpp)):

```
#include <Rcpp.h>
#include <boost/math/common_factor.hpp>  // included in BH  

// [[Rcpp::depends(BH)]]    

using namespace Rcpp;

// [[Rcpp::export]]   
int computeGCD(int a, int b) {
  return boost::math::gcd(a, b);
}
```

However, if you want functionality not provided by BH, e.g. float_sort, then you need to include the files within your *inst* directory of your package. So to include float_sort your *inst* directory should now look like (the unnecessary nested directories matches how it appears within boost and this header references require this lay out):

```
inst
+--include
|  +--boost
|     +--static_assert.hpp
|     +--sort
|        +--spreadsort
|           +--float_sort.hpp
|           +--detail
|              +--constants.hpp
|              +--float_sort.hpp
| ---
```

Then you need to add the following to your src/Makevars file:

`PKG_CPPFLAGS = -I"../inst/include/"`

Now just include the necessary headers within your header files, e.g.:

```
// [[Rcpp::depends(BH)]]
#include <boost/sort/spreadsort/float_sort.hpp>
```

And now you can use the float_sort function as needed, for example to sort the first 100 elements:

``` boost::sort::spreadsort::float_sort(my_vector.begin(), my_vector.begin() + first_100_to_sort); ```

## R crashes every other time package loaded

I've hit the situation before where R crashes every _other_ time that an Rcpp package is loaded. I'm not sure what causes this, but one solution that seems to work is to delete all compiled files (those ending in .o and .so on a Mac) along with the automatically generated RcppExports.cpp file. The reload the package, which will re-create all these files, and hopefully the problem should be gone.



