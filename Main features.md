+ [x] Pure Fortran implementation;
+ [x] KISS and user-friendly:
    + [x] simple API (one main *object* plus few other *helpers*);
    + [x] easy building and porting on heterogeneous architectures:
        + [x] the vector components are defined as real with parametrized kind; the default kind parameter is set to be 64-bit-like finite precision (defined by means of the portable `select_real_kind` intrinsic function), but it can be easily changed at compile time;
+ [x] comprehensive (almost complete set of operators for vectorial calculus algebra);
    + [x] all operators accept mixed type/kind arguments: vectors can be mixed with integers and reals of any kinds by means of generic interfaces with dynamic dispatch resolved at compile time;
+ [x] efficient and *non intrusive* (all object methods and operators are *pure* or *elemental*):
    + [x] threads/processes safe;
+ [x] Tests-Driven Developed ([TDD](https://en.wikipedia.org/wiki/Test-driven_development));
+ [x] well documented:
    + [x] complete [API](http://szaghi.github.io/VecFor/index.html) reference;
    + [x] comprehensive [wiki](https://github.com/szaghi/VecFor/wiki):
+ [x] collaborative developed on [GitHub](https://github.com/szaghi/VecFor);
+ [x] [FOSS licensed](https://github.com/szaghi/VecFor/wiki/Copyrights);

Any feature request is welcome.
