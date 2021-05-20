Welcome to the vlang-lessons-learnt wiki!

This repo is really only about documenting my experience with V-lang, gotchas, things to remember etc..
The information are no particular order.

### 0-chars in strings
* `"\0"` prints a warning that 0 chars are not allowed in strings (for easy C interoperability reasons I assume)
* however `"\000"` (otcal representation) works fine
* `"\x00"`, the `"\x<hex>"` notation is not supported
* `"\u<uuuu>"` for unicodes is also not supported

### Test that a method throws an error
* `if _ := fn_that_may_throw_an_error { assert false }`
* Within the if / else block, the error message is available

This can also be used implement something like: If the preferred approach succeed, good. If it fails with an error, then use an alternative approach.
```
res := ""
if res = my_fn_that_raises_an_error() {
    // ok path
} else {
    res = another_function()?
}
```

### Inconsistent return error("..") behavior in if-expressions
* 'return' usually means "return from a function", but in an if-expression it is not allowed
``` 
fn my_test() ? { 
    a := if x == 1 {
        "test"
    } else {
        return error("..")
    }
    ...
}
```

This does not work as expected: the function will not return with an error. Instead the compiler with complain.
Replacing `"test"` with `a_function()?` will be accepted by the compiler, but the generated C-code will not compile.
Instead you need to do something like:
``` 
fn my_test() ? { 
   mut a := ""
   if x == 1 {
       a = "test"
   } else {
       return error("..")
   }
   ...
}
```

### Libraries and modules
V supports modules and for an application it seems to recommended to put them into a `./modules` subdirectory. For a re-useable module, that you may want to use in multiple application, may be not the best place to put it.

V also has vpm, a package manager, and you can register / upload your module their, which, however makes it public, which may want or may be not if it is meant to be private. When downloading a module via vpm, it gets cached in ~<user>/.vmodules.  Vpm seems to have no option to register a module only locally, without uploading.

The `v.mod` file has a `dependencies` field, which can be filled with the names of the dependent modules. Directories are not supported.

This offers the following option
* Use git sub-projects for every module to allow that each module has it's own git-repo. Not my favorite
* `..\v\v.exe -path "@vlib;../vlang-mmap/modules"` to update the search path for modules
* Create a soft-link in ~<user>/.modules to point to the directory where your module resides. 
* Create a soft-link in your ./modules directory to point to the directory where your module resides. 

The latter is what I'm currently using, as it makes obvious which modules the apps needs.

v.mod: I haven't tested what will happen if you create a soft-link in <home>.vmodules and then do an `vpm upgrade`.

Win10 now supports soft-links as well: e.g. mklink /d $HOMEPATH/.vmodules/mmap $MY_VLIBS\modules\mmap

### Array slicing
I like the python approach to use `ar[..10]` or `ar[-10 ..]`, and when using a range to automatically make sure that 
lower and upper boundaries are properly adjusted if needed. Unfortunately V-lang doesn't have it and you need to do
`ar[.. math.max(0, ar.len - 10)]` and the like.

In that context, math.max() and friends seem to have issues with casting the return type. It seems they always 
return f64 so that you actually need to write: `ar[.. u64(math.max(0, ar.len - 10))]` to work.

# Assert with message
V-lang has an `assert` statement, but unfortunately it does not support an optional error message, such as
`assert my_fn() == 0, "Expected xyz to provide whatever: $1 != $2"`
