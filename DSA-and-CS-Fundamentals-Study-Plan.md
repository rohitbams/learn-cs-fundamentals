# DSA and CS Fundamentals - Topic-Based Study Plan

**Philosophy:** This is a flexible, topic-based curriculum. Move at your own pace - spend as much time as needed on each topic until you feel confident. Focus on **understanding over speed**.

---

## 📚 Core Principle

**Data Structures + Algorithms + Computer Architecture = Deep CS Understanding**

This plan integrates:
- **Data Structures & Algorithms** (CS2001 - Foundations of Computing)
- **Computer Architecture & Memory** (CS2002 - Computer Systems)
- **Programmatic Thinking** through hands-on implementation

---

## 🎯 Learning Approach

For each topic:
1. **Study** the lecture material
2. **Understand WHY** it works (not just how)
3. **Implement** from scratch
4. **Analyze** time and space complexity
5. **Practice** with problems
6. **Connect** to computer architecture (when relevant)

---

## PHASE 1: FOUNDATIONS

### Topic 1: Understanding Arrays & Memory
**Primary Source:** CS2001 - JL01 (Arrays)

**What to Learn:**
- Array fundamentals (indexing, fixed size, contiguous memory)
- Array operations and their complexity
- Multi-dimensional arrays
- Array equality and comparison

**Why It Matters:**
- Foundation for all data structures
- Understanding memory layout
- O(1) access time - what does this mean in hardware?

**Practice:**
- Implement array-based algorithms (searching, basic operations)
- Understand array memory representation

**Connect to Architecture:**
- How are arrays stored in memory?
- Why is sequential access faster? (cache locality)

---

### Topic 2: Test-Driven Development (TDD)
**Primary Source:** CS2001 - JL02 (TDD)

**What to Learn:**
- Writing tests before code
- Unit testing fundamentals
- Red-Green-Refactor cycle

**Why It Matters:**
- Professional coding practice
- Helps you think about edge cases
- Makes you a better problem solver

**Practice:**
- Write tests for all your DSA implementations
- Learn JUnit or your preferred testing framework

---

### Topic 3: Abstract Data Types & Collections
**Primary Source:** CS2001 - JL03 (Collections)

**What to Learn:**
- What is an Abstract Data Type (ADT)?
- Interface vs Implementation
- Generic types and type safety

**Why It Matters:**
- Separates "what" from "how"
- Enables flexible design
- Core OOP principle

**Practice:**
- Design your own collection interfaces
- Understand Java Collections Framework basics

---

## PHASE 2: LINEAR DATA STRUCTURES

### Topic 4: Sorted Arrays & Binary Search
**Primary Source:** CS2001 - JL05 (Sorted Arrays)

**What to Learn:**
- Binary search algorithm
- Maintaining sorted order
- Trade-offs: sorted vs unsorted arrays

**Why It Matters:**
- Introduction to O(log n) complexity
- Foundation for many algorithms
- Understanding trade-offs

**Practice:**
- Implement binary search from scratch
- Solve search problems
- Analyze when sorted arrays are beneficial

---

### Topic 5: Linked Lists
**Primary Source:** CS2001 - JL06 (Linked Lists)

**What to Learn:**
- Singly linked list structure
- Node-based data structures
- Insertion, deletion, traversal
- Linked list vs arrays trade-offs

**Why It Matters:**
- First dynamic data structure
- Understanding pointers/references
- Foundation for graphs, trees

**Practice:**
- Implement from scratch (no libraries)
- Common problems: reverse, detect cycle, merge
- Compare memory usage vs arrays

**Connect to Architecture:**
- Memory fragmentation
- Cache performance of linked lists vs arrays

---

### Topic 6: Doubly Linked Lists
**Primary Source:** CS2001 - JL10 (Doubly Linked Lists)

**What to Learn:**
- Bidirectional traversal
- More complex pointer management
- When to use doubly vs singly linked lists

**Practice:**
- Implement doubly linked list
- Implement operations (insertion at both ends, deletion)

---

### Topic 7: Stacks
**Primary Source:** CS2001 - JL07 (Stacks)

**What to Learn:**
- LIFO principle
- Stack operations (push, pop, peek)
- Array-based vs linked-list-based implementation
- Applications of stacks

**Why It Matters:**
- Function call stack (connects to how programs run!)
- Expression evaluation
- Backtracking algorithms

**Practice:**
- Implement stack with arrays
- Implement stack with linked list
- Solve: balanced parentheses, postfix evaluation
- Understand call stack in recursion

**Connect to Architecture:**
- Program stack vs heap
- Stack frames and function calls

---

### Topic 8: Queues
**Primary Source:** CS2001 - JL08 (Queues)

**What to Learn:**
- FIFO principle
- Queue operations (enqueue, dequeue, front)
- Circular queue implementation
- Priority queues (introduction)

**Why It Matters:**
- Process scheduling
- BFS algorithm foundation
- Real-world modeling (waiting lines)

**Practice:**
- Implement queue with arrays
- Implement queue with linked list
- Circular queue
- Solve queue-based problems

---

## PHASE 3: RECURSION & TREE STRUCTURES

### Topic 9: Recursion
**Primary Source:** CS2001 - JL09 (Recursion)

**What to Learn:**
- Recursive thinking
- Base case and recursive case
- Call stack visualization
- Iteration vs recursion
- Tail recursion

**Why It Matters:**
- Essential for trees and graphs
- Many elegant algorithm solutions
- Understanding how computers execute recursive calls

**Practice:**
- Classic problems: factorial, fibonacci, towers of Hanoi
- Recursive array/list operations
- Visualize the call stack
- Convert recursive to iterative

**Connect to Architecture:**
- Stack overflow - what causes it?
- Memory usage in recursion

---

### Topic 10: Binary Trees
**Primary Source:** CS2001 - JL11 (Trees)

**What to Learn:**
- Tree terminology (root, leaf, parent, child, height, depth)
- Binary tree structure
- Binary Search Tree (BST) properties
- Tree operations (insert, search, delete)

**Why It Matters:**
- Hierarchical data representation
- O(log n) operations (in balanced trees)
- Foundation for many advanced structures

**Practice:**
- Implement BST from scratch
- Insert, search, delete operations
- Find min/max, successor/predecessor

---

### Topic 11: Tree Traversal
**Primary Source:** CS2001 - JL12 (Tree Traversal)

**What to Learn:**
- Depth-First Search (DFS): Inorder, Preorder, Postorder
- Breadth-First Search (BFS): Level-order
- Recursive vs iterative traversal

**Why It Matters:**
- Different ways to process tree data
- Foundation for graph algorithms
- Understanding traversal patterns

**Practice:**
- Implement all traversal types recursively
- Implement iterative versions (using stack/queue)
- Solve: tree height, path sum, level-order traversal

---

### Topic 12: Iterators & Design Patterns
**Primary Source:** CS2001 - JL13 (Iterators), JL04 (Factories)

**What to Learn:**
- Iterator pattern
- Factory pattern
- Separation of concerns
- Clean code design

**Why It Matters:**
- Professional software design
- Reusable, maintainable code
- Understanding frameworks

**Practice:**
- Implement iterators for your data structures
- Use factory pattern for object creation

---

### Topic 13: Polymorphism
**Primary Source:** CS2001 - JL14-15 (Polymorphism)

**What to Learn:**
- Compile-time vs runtime polymorphism
- Method overloading vs overriding
- Using interfaces and abstract classes

**Why It Matters:**
- Writing flexible, extensible code
- Understanding OOP deeply
- Code reusability

**Practice:**
- Implement polymorphic data structure operations
- Use inheritance hierarchies effectively

---

### Topic 14: Java Collections Framework
**Primary Source:** CS2001 - JL16-17 (Collections Framework, Creating Collections)

**What to Learn:**
- List, Set, Map interfaces
- ArrayList, LinkedList, HashSet, TreeSet, HashMap
- When to use which collection
- Big-O of different operations

**Why It Matters:**
- Real-world usage
- Understanding library implementations
- Making informed choices

**Practice:**
- Use different collections for different problems
- Compare performance
- Implement your own collection following framework conventions

---

## PHASE 4: COMPUTER ARCHITECTURE & MEMORY

**Run this phase in PARALLEL with data structures - it will deepen your understanding of WHY certain data structures are faster**

### Topic 15: Digital Logic & Data Representation
**Primary Source:** CS2002 - Logic Lectures (1-8)

**What to Learn:**
- Binary, hexadecimal representation
- Two's complement for negative numbers
- Boolean logic (AND, OR, NOT, XOR)
- Logic gates and circuits
- How data is represented at the bit level

**Why It Matters:**
- Understanding how computers store data
- Why integer overflow happens
- Bitwise operations

**Practice:**
- Binary/hex conversion exercises
- Understand floating-point representation
- Simple logic circuit design

---

### Topic 16: Computer Architecture Basics
**Primary Source:** CS2002 - Architecture Lectures (1-9)

**What to Learn:**
- Von Neumann architecture
- CPU components (ALU, Control Unit, Registers)
- Instruction cycle (fetch-decode-execute)
- Assembly language basics
- Memory hierarchy (registers, cache, RAM, disk)

**Why It Matters:**
- Understanding what happens when code runs
- Why some operations are faster than others
- Foundation for performance optimization

**Practice:**
- Trace simple assembly programs
- Understand instruction execution
- Relate high-level code to low-level operations

---

### Topic 17: C Programming & Memory Management
**Primary Source:** CS2002 - C_SP Lectures (1-10)

**What to Learn:**
- C basics (functions, variables, types)
- Arrays in C (vs Java)
- **Pointers** - the most important concept
- Structs and unions
- Dynamic memory allocation (malloc, free)
- Memory leaks and segmentation faults
- Stack vs heap memory

**Why It Matters:**
- Direct memory manipulation
- Understanding what's happening "under the hood"
- Pointer arithmetic relates to data structure implementation
- Memory management in systems programming

**Practice:**
- Implement data structures in C (linked list, stack, queue)
- Practice with pointers extensively
- Understand memory addresses
- Manage dynamic memory correctly

**Connect to DSA:**
- How does Java's ArrayList grow dynamically? (similar to malloc/realloc)
- Why are linked lists pointer-based?
- Stack overflow in recursion

---

### Topic 18: Systems Programming Concepts
**Primary Source:** CS2002 - C_SP Lectures (11-19)

**What to Learn:**
- File systems and I/O
- Processes and process management
- Threads and concurrency
- Synchronization primitives
- Inter-process communication (IPC)
- Shared memory

**Why It Matters:**
- How programs interact with OS
- Concurrency and parallelism
- Real-world performance considerations

**Practice:**
- Write programs using system calls
- Understand process creation
- Basic multithreading
- File I/O operations

---

## PHASE 5: ADVANCED ALGORITHMS & COMPLEXITY

### Topic 19: Sorting Algorithms
**Sources:** CS2001 lectures + independent study

**What to Learn:**
- Simple sorts: Bubble, Selection, Insertion
- Efficient sorts: Merge Sort, Quick Sort, Heap Sort
- Time and space complexity of each
- Stability in sorting
- When to use which algorithm

**Why It Matters:**
- Classic algorithms every CS student must know
- Understanding divide-and-conquer
- Trade-offs between algorithms

**Practice:**
- Implement all sorting algorithms from scratch
- Analyze complexity
- Time them on different input sizes
- Understand best/average/worst case

---

### Topic 20: Algorithm Analysis
**Sources:** CS2001 + CS3052 (Computational Complexity)

**What to Learn:**
- Big-O, Big-Theta, Big-Omega notation
- Time complexity analysis
- Space complexity analysis
- Best, average, worst case
- Amortized analysis

**Why It Matters:**
- Comparing algorithms scientifically
- Predicting performance
- Making informed design decisions

**Practice:**
- Analyze all your implementations
- Calculate complexity of recursive algorithms
- Compare theoretical vs actual performance

---

### Topic 21: Searching Algorithms
**What to Learn:**
- Linear search
- Binary search (revisit)
- Depth-First Search (DFS)
- Breadth-First Search (BFS)
- Hash-based searching

**Practice:**
- Implement all search types
- Solve graph problems using DFS/BFS
- Understand when each is appropriate

---

### Topic 22: Hash Tables (If time permits)
**What to Learn:**
- Hash function design
- Collision resolution (chaining, open addressing)
- Load factor and rehashing
- O(1) average-case operations

**Why It Matters:**
- One of the most useful data structures
- Understanding dictionaries/maps
- Real-world applications

**Practice:**
- Implement hash table from scratch
- Design hash functions
- Handle collisions

---

## 🔄 ONGOING PRACTICES

Throughout your learning:

1. **Code Everything From Scratch First**
   - Don't use libraries until you've implemented it yourself
   - Understand every line you write

2. **Connect to Architecture**
   - Always ask: "What's happening in memory?"
   - Why is this fast/slow?
   - Cache behavior, memory access patterns

3. **Solve Problems**
   - LeetCode/HackerRank (start easy, build up)
   - Focus on fundamentals, not tricks
   - Understand multiple solutions

4. **Keep a Learning Journal**
   - Write explanations in your own words
   - Document "aha!" moments
   - Note confusing concepts to revisit

5. **Implement Real Projects**
   - Build something using these structures
   - Apply what you learn practically

6. **Teach Others**
   - Explain concepts to yourself or others
   - If you can't explain it simply, you don't understand it

---

## 📋 Progress Tracking

Create a simple checklist for each topic:
- [ ] Watched/read lecture material
- [ ] Understand the concept (can explain to someone else)
- [ ] Implemented from scratch
- [ ] Analyzed complexity
- [ ] Solved practice problems
- [ ] Connected to architecture/memory concepts

---

## 🎓 Recommended Resources

**Books:**
- "Algorithms" by Robert Sedgewick (mentioned in CS2001)
- "Introduction to Algorithms" (CLRS) - the bible
- "The C Programming Language" by K&R
- "Computer Systems: A Programmer's Perspective" (CS:APP)

**Practice:**
- LeetCode (Easy → Medium)
- HackerRank
- Implement everything in GitHub repo

**Visualization:**
- VisuAlgo.net - visualize algorithms
- Python Tutor - visualize code execution

---

## 🚀 Getting Started

**Start with:**
1. Topic 1 (Arrays) - Build strong foundation
2. Topic 2 (TDD) - Set up good practices early
3. Topic 15 (Digital Logic) - Start understanding hardware
4. Then proceed sequentially through phases

**Remember:**
- **Quality over quantity** - deeply understand each topic
- **Implement everything** - typing code cements learning
- **Connect concepts** - DSA + Architecture = deep understanding
- **Be patient** - foundational learning takes time
- **Stay consistent** - regular study beats cramming

---

## 📌 Next Steps

Once you're ready to start:
1. Pick Topic 1 (Arrays & Memory)
2. Read the lecture material
3. Create a simple implementation file
4. Start coding!

**Let me know when you want to dive into a specific topic, and I can:**
- Extract and explain key concepts from lectures
- Provide implementation guidance
- Suggest practice problems
- Help debug your code
- Clarify confusing concepts

Good luck on your learning journey! 🎯
