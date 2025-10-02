# Lectures
## Lecture1: Finite State Automata
### Alphabets
Alphabets denoted by ∑: Finite set of symbols/chars used for encoding
∑ can be {0,1},{a,b} etc..

### Strings
Strings (denoted w) over an alphabet ∑ is a finite sequence fo symbols in ∑
∑ = {a,b} can = a,b,abb,ε etc..

### Languages
Languages are a set of strings.
A language L over alphabet ∑ is a set of strings over ∑. L is a subset of ∑*

### Machines
Machines are those that compute by accepting *all* the strings in some language, and rejecting *all* others.

Equivalence between language and machine: accept words if and only if part of the language.

Machine M for a language L:
Given input string w, machine M scans w from L->R, processing one symbol per step. It shoudl either accept or reject w depending if w is represented in L.

We can encode all decision problems.
### Representing FSA
Can represent as *graph* datastructure. If all nodes have a connection. In a structure Language 0: {a^<sup>m</sup>b^<sup>n</sup>c^<sup>m+n</sup>|m,n≥0} in alphabet ∑={a,b,c}, this language could represent addition - aabbcccc is valid, as is ac, or abcc.

Language 1: {a^<sup>m</sup>b^<sup>n</sup>c^<sup>m+n</sup>|m,n≥0} can denote subtraction. Other functions can be represented in a language form. A machine that only accepts words in Language 0 is an addition acceptor, where Language 1 is a subtraction acceptor.

Langugage 2: {0,1}

L = {w | w has an odd number of 1s} = {1,01,10,010,111 etc..}

Language 2 is a "regular language". For every regular language, an acceptor machine can be constructed that is part of the class of "**finite state automata**"

### Push-down automata
Push-down automata recognise both context free or regular languages. No finite state automata can accept both addition and subtraction.

Context sensitive languages also require Turing Machines. No function that is not turing complete can be computed!

### Finite state automata
Contain a finite set of states, finite set of transitions (associated with symbols from an alphabet).

A deterministic finite state automaton is a 5 tuple, (Q,∑,δ, q<sub>0</sub>, F)
- Q (finite set of states)
- ∑ (finite input alphabet [symbolset])
- δ (transition function, that determines for each state and each symbol the next state )
- q<sub>0</sub> (Initial state - q<sub>0</sub> ∈ Q)
- F (Set of accept/final states)

Only one transition exists for each pair of state/symbol. Initial state can also be an accept state.

### Deterministic FSA
Computation starts in initial state, using 1 symbol and following the transition until the input is used. ALL input must be read. If automata is in an "accept" state, the input is accepted, otherwise it is rejected. 

For a FSA M, L(M) = is the set of strings ∑ that is accepted by M.

Any FSA may be represented by its state diagram. Directed graph datastructure. Follow state transitions and figure out if in accept state at the end, to accept vs deny. 

### Non-Deterministic Automata (NFSA)
Non-Deterministic Automata have state transitions defined by a function - one outgoing edge per symbol. If there's more than 1 outgoing edge, the FSA is non-deterministic. In a NFSA, a state may have no outgoing edges for a symbol (deadlock condition). A string is accepted by NFSE if there exists at least one sequence of transitions corresponding to an input string from start state to accept state. NFSA runs all sequences in parallel to check deterministically if there is a solution. 

### NFSA Formalized: 


A Non-deterministic finite state automaton is a 5 tuple, (Q,∑,δ, q<sub>0</sub>, F)
- Q (finite set of states)
- ∑ (finite input alphabet [symbolset])
- δ ⊆ Q×(∑∪{ε}×Q) (transition relationof the alphabet, that determines for each state and each symbol of the alphabet  (or ε) the possible next states)
- q<sub>0</sub> (Initial state - q<sub>0</sub> ∈ Q)
- F (Set of accept/final states)

If there is a state that accepts the input string, NFSA accepts w, otherwise rejects.
NFSA doesn't require that every state has a transition for every letter. Sequences are aborted when there are no valid transitions. 

Nondeterministic computation is represented by a tree of possibilities
State transition relations can be viewed as a map from each state symbol pair to a subset of states that may be empty. 

DFSA ⊆ NFSA - languages recognized by some DFSA are recognized by some NFSA. All DFSA are representable as NFSA. 


