# oberon error
module for runtime error handling with errors as objects, inspired by [error handling in golang](https://go.dev/blog/error-handling-and-go)

### usage

error piping
```mod
MODULE procedure;

IMPORT errors, format;

PROCEDURE MyProcedure(myInteger : INTEGER) : errors.Error;
VAR
    error : errors.Error;
    errorMessage : ARRAY 128 OF CHAR;
BEGIN
    IF myInteger # 123
    THEN
        format.Clear(errorMessage);
        format.AppendStr(errorMessage, "unexpected integer");
        format.AppendInt(errorMessage, myInteger);
        format.AppendStr(errorMessage, ", expected integer 123");
        RETURN errors.Pipe(NIL, "procedure", errorMessage);
    END;

    RETURN NIL;
END Accept;


END procedure.
```

error raising
```mod
MODULE main;

IMPORT procedure;

VAR
    error : errors.Error;
BEGIN
    error := procedure.MyProcedure(321);
    IF error # NIL
    THEN
        errors.Raise(error, "error");
        RETURN;
    END;
END main.
```