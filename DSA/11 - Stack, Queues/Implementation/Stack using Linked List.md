# Stack using Linked List

[GeeksforGeeks – Implement Stack using Linked List](https://www.geeksforgeeks.org/problems/implement-stack-using-linked-list/1)

## Approach: Using Linked List (Top at Head)

### Intuition

- Implement a stack using a singly linked list.
- Maintain a pointer `topNode` that points to the top element of the stack.
- Initially, set `topNode = NULL`, indicating an empty stack.
- Insert and delete elements at the beginning of the linked list.
- This follows the LIFO (Last In, First Out) principle.
- Maintain a `count` variable to track the number of elements.

### Algorithm

1. Initialize `topNode = NULL` and `count = 0`.
2. **isEmpty():** Return `true` if `topNode == NULL`.
3. **push(x):**
   - Create a new node with value `x`.
   - Point its `next` to the current `topNode`.
   - Update `topNode` to the new node.
   - Increment `count`.
4. **pop():**
   - If the stack is not empty, store the current top node in a temporary pointer.
   - Move `topNode` to the next node.
   - Delete the previous top node.
   - Decrement `count`.
5. **peek():** Return `topNode->data` if the stack is not empty; otherwise, return `-1`.
6. **size():** Return the current value of `count`.

### Code
```cpp
class myStack {
public:
    Node* topNode;
    int count;

    myStack() {
        count = 0;
        topNode = NULL;
    }

    bool isEmpty() {
        return topNode == NULL;
    }

    void push(int x) {
        Node* temp = new Node(x);
        temp->next = topNode;
        topNode = temp;
        count++;
    }

    void pop() {
        if(topNode != NULL) {
            Node* temp = topNode;
            topNode = topNode->next;
            delete temp;
            count--;
        }
    }

    int peek() {
        if(topNode == NULL)
            return -1;
        return topNode->data;
    }

    int size() {
        return count;
    }
};
```

### Complexity Analysis

| Operation | Time Complexity |
|---|---|
| push() | O(1) |
| pop() | O(1) |
| peek() | O(1) |
| isEmpty() | O(1) |
| size() | O(1) |

- **Space Complexity:** O(n), where `n` is the number of elements in the stack.

### Key Concepts

- **Stack (LIFO):** Last In, First Out.
- **Top Pointer:** Points to the first node of the linked list.
- **Push:** Insert a new node at the beginning.
- **Pop:** Delete the first node.
- **Dynamic Memory Allocation:** Nodes are created dynamically using `new`.
- **Memory Management:** Delete removed nodes using `delete` to avoid memory leaks.
