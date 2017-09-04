Some common errors and tips that I found working with Grails at Asaas:

## Error java.lang.OutOfMemoryError: GC overhead limit exceeded

Sometimes when I try to run grails, I get the error: 

`Error java.lang.OutOfMemoryError: GC overhead limit exceeded`

This message means that for some reason the garbage collector is taking an excessive amount of time (by default 98% of all CPU time of the process) and recovers very little memory in each run (by default 2% of the heap).

This effectively means that your program stops doing any progress and is busy running only the garbage collection at all time.

My personal work around is to run grails with the following command:

`grails -Xms1024M -Xmx2048M --plain-output`

The last parameter, `--plain-output`, makes the grails console more easily to read.

## Formatters

In order to format dates:

`<format:date date="${grailsDateVariable}"/>`

In order to format currencies:

`<format:currencyWithMonetarySymbol number="${creditTransferRequest.netValue}"/>`

## Print on views

In order to print a variable when inside a .gsp file, you should:

```
<%
    System.out.println financialTransactionPendingList
%>
```


