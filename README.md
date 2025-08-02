


# 🔁 Reverse Singly Linked List (Stack-Based Method)

This project contains a C++ implementation to reverse a singly linked list using a **stack-based approach**. The list is reversed by leveraging the LIFO (Last-In-First-Out) behavior of a stack.

---

## 💡 Problem Statement

Given the head of a singly linked list, reverse the list and return the new head.

### 📥 Input Example
```plaintext
head = [1, 2, 3, 4, 5]
````

### 📤 Output Example

```plaintext
[5, 4, 3, 2, 1]
```

---

## 🧠 Approach: Stack-Based Reversal

1. Traverse the list and push each node onto a stack.
2. Pop nodes from the stack one-by-one to rebuild the list in reverse.
3. Update `temp = temp->next` inside the loop to ensure proper linkage.
4. Finally, terminate the list by setting `temp->next = NULL`.

---

## 🧾 Final Code

```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        if (!head) return nullptr; // Handle empty list

        stack<ListNode*> st;
        ListNode* temp = head;

        // Step 1: Push all nodes onto stack
        while (temp) {
            st.push(temp);
            temp = temp->next;
        }

        // Step 2: Start with new head
        ListNode* newhead = st.top();
        st.pop();
        temp = newhead;

        // Step 3: Reconnect nodes in reverse order
        while (!st.empty()) {
            temp->next = st.top();
            st.pop();
            temp = temp->next;  // ✅ critical step
        }

        // Step 4: Terminate the list
        temp->next = NULL;

        return newhead;
    }
};
```

---

## 🧪 Edge Cases Handled

* ✅ Empty list (`head = NULL`)
* ✅ Single node list (`head = [1]`)
* ✅ Multiple nodes (`head = [1,2,3,4,5]`)

---

## 📊 Time and Space Complexity

| Metric           | Complexity |
| ---------------- | ---------- |
| Time Complexity  | `O(n)`     |
| Space Complexity | `O(n)`     |

> `n` is the number of nodes in the list.

---

## 🛠️ How to Use

1. Include this function in your C++ project.
2. Create a linked list using `ListNode` nodes.
3. Call `reverseList(head)` to get the reversed list.
4. Traverse and print the result if needed.

---

## 📚 Related Concepts

* Stack Data Structure
* Singly Linked Lists
* Pointer Manipulation

---

## ✨ Author

Gadieen Khemkaar


