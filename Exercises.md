# Exercises
## Exercises1: Finite state automata
1. a) 01101 1-4-3-4-1-2 (invalid. needs to end on 1)

    b) 00,1010,0110,11,1001 

    c) 01,0100,0100,10,1011

2) Equal even amount of 1 & 0s.

3) True. If start with 0, must be only 1 long.

4) Notebook: Opposite to trailrun sticker.

5) Notebook: Opposite to trailrun sticker.

6) a) 
- Q {1,2,3,4}
- ∑ {a,b}
- δ 
        |a | b|

    1:  |2 | 3|

    2:  |4 | 3|

    3:  |2 | 4|

    4:  |4 | 4|
- q<sub>0</sub>  1
- F 4

b) accept: aa, aaa, bb reject: ba, ab

c) Minimum 2 of same letter

7) a)

- Q {1,2,3,4,5}
- ∑ {ε,a,b}
- δ 
        |ε | a| b|

    1:  |2| ∅| 3|

    2:  |4,3|5|∅|

    3:  |∅|∅|5|

    4:  |∅| 5|∅|
    
    5:  |4| ∅|∅|


- q<sub>0</sub> 1
- F 5

b) 1->2->5 accept. 1->2->3 not accepted.

8) See graph opp.side of trailrun notebook.
9) See graph opp.side of trailrun notebook.