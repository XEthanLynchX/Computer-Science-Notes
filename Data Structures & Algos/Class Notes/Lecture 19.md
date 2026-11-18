[[Data Structures & Algos/Class Notes/Lectures|← All lectures]]

# Lecture 19: Deleting a Node from a BST

Builds on [[Data Structures & Algos/Class Notes/Lecture 14|Lecture 14]] (BST insert, search, first look at delete) and [[Data Structures & Algos/Class Notes/Lecture 18|Lecture 18]] (AVL trees).

> [!important] This class's rule
> When the node you're deleting has two children (including the **root**), **copy the largest node in the left subtree** into it. That node is the **inorder predecessor**.
> Lecture 14's example used the inorder successor (smallest in the right subtree). Both are valid BST deletes, but **use the predecessor for this class**.

---

## Step 0: Find the node

Search for the value the same way as in Lecture 14 (smaller → left, larger → right). Keep track of the node's **parent**, because deleting changes one of the parent's pointers.

If you reach null, the value isn't in the tree and there's nothing to delete.

Then handle one of 3 cases:

1. The node is a **leaf**
2. The node has **one** non-empty subtree
3. The node has **both** left and right non-empty subtrees

---

## Example tree

All examples below start from this tree:

```
            50
          /    \
        30      70
       /  \    /  \
     20   40  60   80
    /    /  \
   10   35   45
            /
           42
```

---

## Case 1: The node is a leaf

**Remove it.** Set the parent's pointer to it to null.

**Delete 10:** 10 has no children, so 20's left pointer becomes null.

```
            50
          /    \
        30      70
       /  \    /  \
     20   40  60   80
         /  \
        35   45
            /
           42
```

---

## Case 2: The node has one non-empty subtree

**Replace the node with its only child.** The parent's pointer skips over the deleted node and points to the child. The child's **whole subtree moves up** with it.

**Delete 20:** 20 has one child (10), so 30's left pointer now points to 10.

```
            50
          /    \
        30      70
       /  \    /  \
     10   40  60   80
         /  \
        35   45
            /
           42
```

This is safe because everything in that subtree was already on the correct side of the parent.

---

## Case 3: The node has both subtrees

You can't just remove the node, because its parent only has room for one pointer and there are two subtrees to keep. Instead, **keep the node and replace its value**:

1. **Find the inorder predecessor**, the **largest value in the left subtree**: go **left once**, then go **right as far as you can**.
2. **Copy** the predecessor's value into the node you're deleting.
3. **Delete the predecessor** from its old spot. It has **no right child** (otherwise it wouldn't be the largest), so this is always **Case 1 or Case 2**.

**Why it works:** the predecessor is larger than everything left in the left subtree, and smaller than everything in the right subtree. So it fits in the deleted node's spot without breaking the BST rule.

**Delete 30:**

- Go left to 20, then try right. 20 has no right child, so **20** is the predecessor. (The predecessor can be the left child itself.)
- Copy 20 into 30's node.
- Delete the old 20. It has one child (10), so this is Case 2 and 10 moves up.

```
            50
          /    \
        20      70
       /  \    /  \
     10   40  60   80
         /  \
        35   45
            /
           42
```

---

## Deleting the root

Use the same 3 cases. The only difference is that the root has **no parent**, so you update the **root pointer** instead.

| Root has… | What happens |
| --- | --- |
| No children | The tree becomes **empty** (root = null) |
| One child | That child becomes the **new root** |
| Two children | **Copy the largest node in the left subtree** into the root, then delete that node. The root node stays; only its value changes. |

**Delete 50 (the root):**

- Go left to 30, then right to 40, then right to 45. 45 has no right child, so **45** is the predecessor.
- Copy 45 into the root.
- Delete the old 45. It has one child (42), so this is Case 2 and 42 moves up to become 40's right child.

```
            45
          /    \
        30      70
       /  \    /  \
     20   40  60   80
    /    /  \
   10   35   42
```

This example shows that the predecessor **can have a left child**. Don't just erase it; check which case it is.

---

## Predecessor vs. successor

| | **Inorder predecessor (this class)** | Inorder successor |
| --- | --- | --- |
| What it is | Largest value in the **left** subtree | Smallest value in the **right** subtree |
| How to find it | Left once, then **right** until you can't | Right once, then **left** until you can't |
| Children it can have | Only a **left** child | Only a **right** child |
| Delete 50 above gives | 45 at the root | 60 at the root |

Both keep the tree a valid BST. They just give different trees, so on an exam, use the one your professor uses.

---

## Code (Java)

```java
Node delete(Node n, int key) {
    if (n == null) return null;                       // not found
    if (key < n.key)      n.left  = delete(n.left, key);
    else if (key > n.key) n.right = delete(n.right, key);
    else {                                            // found the node
        if (n.left == null)  return n.right;          // Case 1 (both null) or Case 2
        if (n.right == null) return n.left;           // Case 2
        Node pred = n.left;                           // Case 3: left once...
        while (pred.right != null) pred = pred.right; // ...then right as far as possible
        n.key = pred.key;                             // copy the predecessor's value
        n.left = delete(n.left, pred.key);            // delete the old copy (Case 1 or 2)
    }
    return n;
}
// usage: root = delete(root, key);
```

- Returning the replacement node and storing it (`n.left = ...`) is how the parent's pointer gets updated.
- `root = delete(root, key)` handles all the root cases automatically: the root can become null, its child, or keep its node with a new value.

---

## Time complexity

Delete walks one path from the root down (to find the node, then to find the predecessor), so it's **O(h)**:

| Tree shape | Height | Delete |
| --- | --- | --- |
| Balanced (or AVL) | log n | **O(log n)** |
| Skewed | n | **O(n)** worst case |

---

## Deleting from an AVL tree

If the tree is an AVL tree (Lecture 18), deleting can unbalance it:

1. Delete the node with the BST steps above.
2. Walk back **up** from where the node was removed, recalculating BFs.
3. At any node with BF = ±2, rotate using the same x, y, z rules from Lecture 18. y is the child on the **taller** side, which is the side you **didn't** delete from.
4. **Keep walking up to the root.** Unlike insertion, a rotation after a delete can shorten the subtree, which can unbalance an ancestor too. A delete may need a fix at more than one level.

**One new situation:** after a delete, y can have **BF = 0**. Treat that like "same sign" and use a **single** rotation.

**Example:** delete 30.

```
    40                         40 (−2)                   50
   /  \                          \                      /  \
  30   50          →              50 (−1)     →       40    60
         \                          \
          60                         60
```

x = 40, y = 50, same sign → Right-Right → single left rotation on 40.

---

## Common mistakes

- **Using the successor instead of the predecessor.** For the predecessor: go **left** once, then **right**.
- **Assuming the predecessor is a leaf.** It can have a left child (like 45 → 42 above). Then it's Case 2.
- **Copying the value but not deleting the old node.** That leaves a duplicate in the tree.
- **Forgetting the root pointer.** If the root is a leaf or has one child, the root itself changes.
- **Moving only the child, not its subtree.** In Case 2, the child's entire subtree comes with it.

---

## Practice

Use the original example tree for each question.

1. Delete **40**. Draw the result.

> [!example]- Answer
> 40 has two children. Predecessor: left to 35, which has no right child, so **35**. Copy 35 into 40's node, then delete the old 35 (a leaf, Case 1).
> ```
>             50
>           /    \
>         30      70
>        /  \    /  \
>      20   35  60   80
>     /       \
>    10        45
>             /
>            42
> ```

2. Delete **70**. Which case is it, and what replaces 70?

> [!example]- Answer
> Case 3 (two children). Predecessor: left to 60, which has no right child, so **60**. Copy 60 into 70's node, then delete the old 60 (a leaf). Result: 60 with a single right child, 80.

3. Delete **50**, then delete the **new root**. Draw the final tree.

> [!example]- Answer
> First delete: 45 becomes the root (worked above). Second delete: predecessor of 45 is left to 30, right to 40, right to 42, so **42**. It's a leaf, so just remove it.
> ```
>             42
>           /    \
>         30      70
>        /  \    /  \
>      20   40  60   80
>     /    /
>    10   35
> ```

4. Delete **45** (not the root). Which case is it?

> [!example]- Answer
> Case 2: 45 has one child (42). 42 moves up and becomes 40's right child.
