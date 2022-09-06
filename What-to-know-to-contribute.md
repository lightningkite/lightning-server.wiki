## Philosophy

The most obvious way to write it is the way the library should work.  This is the key across all of the design, and needs to be adhered to above almost all other principles.  Please keep this in mind as you work.

One odd thing we have compromised on is that **using static is considered acceptable to simplify the reading and use of the library**.  I don't love this, but there are so many dependencies needed in so many places while writing a server that it was considered an acceptable compromise.

## Kotlin Symbol Processor (KSP)

This project makes use of KSP to automatically add information to some data classes.

You can see some basics [here](https://kotlinlang.org/docs/ksp-overview.html).