# Data Structures and Algorithms in TypeScript

I use this repository to study one DSA concept at a time, implement it in TypeScript, and explain why the solution works. For each problem, I compare approaches, test edge cases, and record the time and space complexity.

## Learning roadmap

I check off a topic once I can implement its core techniques without looking at my notes and explain the trade-offs. I push completed solutions as I go, so some folders may appear on GitHub later.

### Foundations and collections

- [ ] `01` Complexity Analysis
- [ ] `02` Arrays
- [ ] `03` Strings
- [ ] `04` Hashing
- [ ] `05` Matrix and 2D Arrays

### Searching, sorting, and linear data structures

- [ ] `06` Searching
- [ ] `07` Sorting
- [ ] `08` Linked List
- [ ] `09` Stack
- [ ] `10` Queue and Deque

### Recursion and problem-solving techniques

- [ ] `11` Recursion
- [ ] `12` Backtracking
- [ ] `13` Bit Manipulation
- [ ] `14` Mathematics

### Trees, heaps, and greedy algorithms

- [ ] `15` Trees
- [ ] `16` Binary Search Tree
- [ ] `17` Heap and Priority Queue
- [ ] `18` Greedy Algorithms

### Graphs, dynamic programming, and advanced topics

- [ ] `19` Graphs
- [ ] `20` Dynamic Programming
- [ ] `21` Trie
- [ ] `22` Advanced Data Structures and Algorithms

## How I practice

1. Work through a small example by hand.
2. Write a straightforward solution and identify the most expensive operation.
3. Try a more efficient approach and explain what changes in time or memory use.
4. Test typical inputs and edge cases, then revisit the problem later without notes.

For example, finding the largest value in an unsorted array takes one pass. Keeping only the largest value seen so far uses **O(n) time** and **O(1) extra space**. Sorting the entire array would do more work than the question requires.

## Run a solution

With Node.js and npm installed, run these commands from the repository root.

```sh
npm ci
npm run check
```

Use the `solve` script with the relative path to a TypeScript file. For example, once the first exercise is available, run the following command.

```sh
npm run solve -- 01-complexity-analysis/01-time-complexity.ts
```

## Author

**Sunny Sharma** · Full-Stack Developer

[Portfolio](https://sunnysharma.dev) · [GitHub](https://github.com/sunny8240) · [LinkedIn](https://www.linkedin.com/in/sunny-sharma-4b75a6325/) · [LeetCode](https://leetcode.com/u/sunny8240/) · [HackerRank](https://www.hackerrank.com/profile/sunny0x)
