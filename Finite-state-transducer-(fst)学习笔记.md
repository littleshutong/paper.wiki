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
    //VectorFst<StdArc> fst;
    //VectorFst<Arc> fst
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
using namespace std;
using namespace fst;


typedef StdArc::StateId StateId;
void displayArc(StdArc arc);

int main() 
{

    typedef StdArc::StateId StateId;
    //Read fst
    StdFst *fst = StdFst::Read("binary.fst");

    // Gets the initial state; if == kNoState => empty FST.
    //StateId initial_state = fst->Start();
    int initial_state = fst->Start();
    // print fst
    cout<< "print fst"<< endl;
    // Iterates over the FSTs states. 
    // print fst
    for (StateIterator<StdFst> siter(*fst); !siter.Done(); siter.Next()) 
    {
        StateId state_id = siter.Value();
        cout<<"state_id = "<< state_id <<endl;
        // Iterates over state i's arcs.
        for (ArcIterator<StdFst> aiter(*fst, state_id); !aiter.Done(); aiter.Next())
        {
            const StdArc &arc = aiter.Value();
            displayArc(arc);
        }
    }

    // match fst
    cout<< "match fst"<< endl;
    for (StateIterator<StdFst> siter(*fst); !siter.Done(); siter.Next()) 
    {
        StateId state_id = siter.Value();
        Matcher<StdFst> matcher(*fst, MATCH_INPUT);
        matcher.SetState(state_id);
        //StdArc::ilabel input = 3;
        int input = 3;
        if (matcher.Find(input)) 
        {
           for (; !matcher.Done(); matcher.Next())
           {
               const StdArc &arc = matcher.Value();
               cout<<"state_id = "<< state_id <<", "; 
               displayArc(arc);
           }
        }
    }
    return 0;
}

void displayArc(StdArc arc) 
{
    cout<<"StdArc [ ilabel = "<<arc.ilabel << ", olable = "<< arc.olabel << ", weight = " << arc.weight << ", nextstate = "<< arc.nextstate << "]\n";
}
```
