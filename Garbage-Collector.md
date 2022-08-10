The garbage collector of cellox is a precise GC.<br/>
That means that the garbage collector knows whether words in memory are pointers and which store a value - like a string, boolean or a number.<br/>
The Algorithm that is used is called mark-and-sweep.<br/>
It consists of two phases:
1.  Mark phase <br/>
2.  Sweep phase <br/>

In the marking phase we start at the roots and traverse through all the objects the compiler roots refer to.<br/>
In the sweeping phase all the reachable objects have been marked, and therefore we can reclaim the memory that is used by the unmarked objects.