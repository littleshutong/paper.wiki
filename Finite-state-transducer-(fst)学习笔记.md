### Write fst
编译:g++ -I/usr/local/include buildfst.cc -L/usr/local/bin -lfst -o buildfst

buildfst.cc代码:
```c++
#include <fst/fstlib.h> 
using namespace fst;

int main() 
{
    // A vector FST is a general mutable FST
    StdVectorFst fst;
    // Adds state 0 to the initially empty FST and make it the start state.
    fst.AddState();   // 1st state will be state 0 (returned by AddState)
    fst.SetStart(0);  // arg is state ID
    // Adds two arcs exiting state 0.
    // Arc constructor args: ilabel, olabel, weight, dest state ID.
    fst.AddArc(0, StdArc(1, 1, 0.5, 1));  // 1st arg is src state ID
    fst.AddArc(0, StdArc(2, 2, 1.5, 1));

    // Adds state 1 and its arc.
    fst.AddState();
    fst.AddArc(1, StdArc(3, 3, 2.5, 2));

    // Adds state 2 and set its final weight.
    fst.AddState();
    fst.SetFinal(2, 3.5);  // 1st arg is state ID, 2nd arg weight 
    fst.Write("binary.fst");
    
    return 0;
}
```
### Read fst
编译: g++ -std=c++11 -I/usr/local/include readfst.cc -L/usr/local/lib -lfst -ldl -o  readfst (注意构建gcc命令不好使)

readfst.cc代码:
``` c++
#include <fst/fstlib.h> 
using namespace fst;

int main() 
{
    //Read fst
    StdFst *fst = StdFst::Read("binary.fst");
    return 0;
}
```
