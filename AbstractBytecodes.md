# Abstract Bytecodes

## Loading constant values

Constant values can be pushed on the stack in several different ways. Integers in particular can be pushed using the various **ICONST\_n** codes, **BIPUSH**, **SIPUSH** and **LDC** or **LDC\_W** for larger values recovered from the stack.

The abstract bytecode:

  * **Ldc(** _arg_ **)**

...can be used instead. It can take as parameter an integer, a float, a double, a long or a string, and will generate the appropriate code. For instance:

    codeHandler << Ldc(1.0f)

...is equivalent to adding the bytecode **FCONST\_0**, and:

    codeHandler << Ldc(35042)

...will add the value 35042 to the constant pool and emit the appropriate **LDC** operation.

## Loading and storing locals 

All Java bytecodes **X**LOAD, **X**LOAD\_n, **X**STORE and **X**STORE\_n where **X** is one of { **A**, **D**, **F**, **I**, **L** } and _n_ is in 0...3 can be replaced by their more general counterparts **XLoad(** _n_ **)** and **XStore(** _n_ **)**, where the appropriate instructions are automatically generated (shortcut, standard or "wide" mode).

## Loading method parameters

You can use the abstract bytecode **ArgLoad(** _n_ **)** to load a method argument. In this case, _n_ corresponds to the position of the argument in the argument list (0-indexed for static methods, 1-indexed for non-static methods, with 0 representing `this`). This will compute the slot position and use the appropriate **X**LOAD operation.

## IInc 

  * **IInc(** _varIndex_, _increment_ **)**

...can be used instead of the standard bytecode **IINC**. It automatically switches to the "wide" mode when the increment or the variable index exceed one-byte values.

## Accessing fields 

Accessing fields is achieved through the following abstract bytecodes:

  * **GetField(** _className_, _fieldName_, _fieldType_ **)**
  * **PutField(** _className_, _fieldName_, _fieldType_ **)**
  * **GetStatic(** _className_, _fieldName_, _fieldType_ **)**
  * **PutStatic(** _className_, _fieldName_, _fieldType_ **)**

The correspondence to Java bytecodes should be obvious. The operands must be prepared on the stack as for the actual bytecodes. All names are given as strings. Thus, to put the value 42 in a static field `answer` of type int in a class `Universe` of a package `questions`, for instance, we write:

    codeHandler << Ldc(42) << PutStatic("questions/Universe", "answer", "I")

Note that the field type must be encoded according to the convention for type descriptors in the JVM (see top of [this page](Home)). The class name corresponds to the fully qualified Java name for the class, where dots are replaced by slashes.

## Method calls

The abstract bytecodes:

  * **InvokeVirtual(** _className_, _methodName_, _methodSignature_ **)**,
  * **InvokeStatic(** _className_, _methodName_, _methodSignature_ **)** and
  * **InvokeSpecial(** _className_, _methodName_, _methodSignature_ **)**

...can be used to call methods. The receiver (for non-static methods) and the arguments must be prepared on the stack as for the corresponding bytecodes, but all relevant information will be added to the constant pool automatically. Again, the method signature must be encoded following the JVM convention. Run `javap -c -v` on some class files to see examples, or read [this page](Home).

## Creating objects and arrays

There is an abstract byte code to create new instances of classes using their default constructor:

  * **DefaultNew(** _className_ **)** creates and initializes a new object of class _className_ and leaves it on the stack

Similarly for arrays:

  * **NewArray(** _className_ **)** creates a new array containing objects of type _className_ (the size has to be on top of the stack)
  * **NewArray(** _primitiveTypeCode_ **)** creates a new array of a primitive type. The integer _primitiveTypeCode_ should correspond to the [codes specified in the JVM](http://java.sun.com/docs/books/jvms/second_edition/html/Instructions2.doc10.html#newarray) for the **NEWARRAY** instruction.

## Labels and control flow

All control instructions have equivalent abstract bytecodes which refer to their target using strings rather than offsets. Labels can be inserted which are, well, labeled with these strings. For example, the following:

    codeHandler << Ldc(42) << Goto("after") << POP << Ldc(41) << Label("After") << IRETURN

...will generate code for a method which always returns 42, as the control flow "jumps over" the instructions which would replace 42 by 41.

The exhaustive list of control flow abstract bytecodes is given here. The correspondence with actual Java bytecodes should be obvious.

  * **Goto(** _target_ **)**
  * **IfEq(** _target_ **)**
  * **IfNe(** _target_ **)**
  * **IfLt(** _target_ **)**
  * **IfLe(** _target_ **)**
  * **IfGt(** _target_ **)**
  * **IfGe(** _target_ **)**
  * **IfNull(** _target_ **)**
  * **IfNonNull(** _target_ **)**
  * **If_ICmpEq(** _target_ **)**
  * **If_ICmpNe(** _target_ **)**
  * **If_ICmpLt(** _target_ **)**
  * **If_ICmpLe(** _target_ **)**
  * **If_ICmpGt(** _target_ **)**
  * **If_ICmpGe(** _target_ **)**
  * **If_ACmpEq(** _target_ **)**
  * **If_ACmpNe(** _target_ **)**

## Line numbers

Class files can store positional information. This is used for instance when the virtual machine needs to print a stack trace, or for debuggers. To store such information with Cafebabe, one can use the **LineNumber(** _n_ **)** abstract byte code. Just like labels and comments, it does not translate into any bytecode, but rather is compiled into a table that is part of the class file format and thus understood by the virtual machine. A **LineNumber(** _n_ **)** abstract bytecode indicates that everything that follows was compiled from code found at line _n_. For instance, for the following code:

    i = i + j; // line 3 in source
    j = 0;     // line 4 in source
    ...

...one could write:

    codeHandler << LineNumber(3) << ILoad(1) << ILoad(2) << IADD << IStore(1)
    codeHandler << LineNumber(4) << Ldc(0) << IStore(2)
    ...

Note that attaching line information is not so useful if one does not attach the source name, using the `.setSourceFile(...)` method on the `ClassFile` instance.

