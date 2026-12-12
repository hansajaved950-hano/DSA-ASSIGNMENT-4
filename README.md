 **DSA Assignment 4**

Name: Hansa Javed
Roll Number: F24-0677
Section: A
Assignment Number: Assignment 4
Course: Data Structures and Algorithms
University: University of Haripur

## Project Description

This is a menu driven C++ program for Assignment 4 of Data Structures and Algorithms. It is an information and navigation system for Taxila. The program shows hashing, binary search tree, graph traversal, shortest path and topological sorting. I wrote all the data structures myself and did not use any STL containers. When the program starts it shows my name, roll number, Assignment 4 and the date and time taken from the computer clock.

## My Values (RR = 77)

Hash table size m = 11 + (77 mod 5) = 13
Hash function = (ASCII sum of key + 77) mod 13
BST keys = (77 + 13 x i) mod 100 : 77, 90, 3, 16, 29, 42, 55, 68, 81, 94
Start vertex = 77 mod 7 = 0
Destination vertex = (77 + 3) mod 7 = 3

## How to Compile and Run

You need a C++ compiler like g++. Open the terminal in the Source_Code folder and type:

g++ Assignment4.cpp -o Assignment4
.\Assignment4

## Menu Options

1. Hash table using chaining
2. Hash table using linear probing
3. Binary Search Tree
4. Graph, BFS and DFS
5. Dijkstra with min heap
6. Topological sort and cycle detection
7. Show my values
0. Exit

## Implemented Data Structures and Operations

### Part 1: Hash Table

I used 10 places from Taxila as keys. One key is Home of Hansa Javed. Two methods are implemented:
1. Separate chaining: insert, search, delete, display, load factor and collisions.
2. Linear probing: insert, search, display, collisions and final positions.
I also compared the number of collisions of both methods.

### Part 2: Binary Search Tree

Insert, search, delete, inorder, preorder, postorder, smallest key, largest key and height. I searched key 5 and deleted the root using the inorder successor.

### Part 3: Graph

The graph has 7 locations of Taxila and 11 roads. It is stored as an adjacency list. Road distances are in km from Google Maps using driving mode. BFS and DFS are done from the start vertex and neighbours are visited in alphabetical order.

### Part 4: Dijkstra Algorithm

I made my own array based min heap with insert, extract minimum and display. Dijkstra uses this heap. The program shows shortest distances to all locations, the shortest path to the destination and the heap after the first five operations.

### Part 5: Topological Sort

A directed graph of 6 courses. Kahn's algorithm is implemented using an array queue. After getting the order, a reverse edge is added and the cycle is detected.

## Repository Files

Source_Code folder has Assignment4.cpp
Screenshots folder has the code and output screenshots and the Google Maps screenshots
Report folder has Assignment4_Report.pdf
