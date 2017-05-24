To keep the coding style consistent, following coding conventions will be used throughout the project:

* _Indentations_ consist of 4 spaces per indentation level. Spaces should be used instead of tabs to indent.
* _Format_ used is UTF-8
* _Line breaks_ should be done in Unix Style.


### Python
For Python we're using [PEP 8](https://www.python.org/dev/peps/pep-0008/) with increased line limit to 100 characters. 
We code in __Python3__.

#### Docstrings
We're using [Google Style Python Docstrings](http://google.github.io/styleguide/pyguide.html?showone=Comments#Comments) with additions from [PEP 257](https://www.python.org/dev/peps/pep-0257/), which will be described in the following:

##### PEP 257 Additions:

The docstring is a phrase ending in a period. It prescribes the function or method's effect as a command ("Do this", "Return that"), not as a description; e.g. don't write "Returns the pathname ...".

The one-line docstring should NOT be a "signature" reiterating the function/method parameters (which can be obtained by introspection). Don't do:

```python
def function(a, b):
    """function(a, b) -> list"""
```

### Javascript/JSX