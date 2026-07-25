When asked about this code in an interview, you can explain:

JVM loads BankingSystemMain, SavingAccount, CurrentAccount, and IBankingInterface into the Method Area.
main() creates a stack frame in the Java Stack.
new SavingAccount(2000) creates a SavingAccount object in the Heap.
The constructor initializes the heap object's balance field using the constructor parameter.
The local variable saving stores only a reference to the object, not the object itself.
The same process creates the CurrentAccount object.
Calling saving.deposit(2000) uses runtime polymorphism: the interface reference points to a SavingAccount, so the JVM invokes SavingAccount.deposit().
balance is updated in the heap object, and the method's local variables (amount, this) exist only in the method's stack frame.
When main() finishes, its stack frame is removed. The objects remain in the heap until they become unreachable and are later reclaimed by the Garbage Collector.

Understanding this flow is a strong foundation for Java interviews
