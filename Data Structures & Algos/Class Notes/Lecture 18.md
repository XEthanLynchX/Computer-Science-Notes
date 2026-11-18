[[Data Structures & Algos/Class Notes/Lectures|← All lectures]]

# Lecture 18: AVL Trees

Builds on [[Data Structures & Algos/Class Notes/Lecture 13|Lecture 13]] (height, height-balanced trees) and [[Data Structures & Algos/Class Notes/Lecture 14|Lecture 14]] (BST insert).

**Drawing out the balancing steps of an AVL tree is commonly a question on the final.** ⭐

---

## What an AVL tree is

- An AVL tree is a **self-balancing BST**. It follows every BST rule from Lecture 14 (left < node < right).
- **AVL rule:** at every node, the left and right subtree heights differ by **at most 1**.
- The tree is **always balanced before** an insertion or deletion. One insert or delete can only push a node's balance off by one step (to ±2), and you fix it right away with **rotations**.
- **Why bother:** BST operations are O(h). A plain BST can become a skewed "linked list" with h = n (Lecture 14). An AVL tree keeps h = **O(log n)**, so search, insert, and delete stay O(log n).

---

## Balance Factor (BF)

Each node has a balance factor:

**BF = LH − RH** (height of the **left** subtree minus height of the **right** subtree)

Heights follow Lecture 13: a leaf has height 0, an empty subtree has height −1.

| BF | Meaning |
| --- | --- |
| **+1** | Left side is one taller (**left-heavy**), still OK |
| **0** | Both sides equal, OK |
| **−1** | Right side is one taller (**right-heavy**), still OK |
| **+2 or −2** | **Out of balance**: rotate |

**The sign tells you the heavy side:** + means left-heavy, − means right-heavy.

**Example** (every node is balanced, so this is a valid AVL tree):

```
              50 (+1)
             /      \
        30 (+1)     70 (−1)
        /    \          \
    20 (+1)  40 (0)     80 (0)
     /
  10 (0)
```

- BF(30) = height(20's subtree) − height(40) = 1 − 0 = **+1**
- BF(70) = height(empty) − height(80) = −1 − 0 = **−1**

_Careful:_ some websites define BF as RH − LH, which flips every sign. Use **LH − RH** for this class.

---

## Terminology: x, y, z

```
{x: pointer to critical node }
{y: pointer to the child of x on the heavy side}
{z: pointer to the child of y on the side of x}
```

- **x (critical node):** after inserting, walk back **up** from the new node toward the root. The **first** node you reach with BF = ±2 is x. This is the **lowest** unbalanced node, not necessarily the root.
- **y:** the child of x on its heavy side. BF(x) = +2 → y = x.left. BF(x) = −2 → y = x.right.
- **z:** the child of y that points back **toward x** (the "inner" grandchild). If y is a left child, z = y.right. If y is a right child, z = y.left.

**The z pointer is only needed when x and y have different signs** (the double-rotation cases).

---

## How to insert into an AVL tree

1. **Insert** the value like a normal BST (Lecture 14). It becomes a leaf.
2. **Walk back up** from the new node, recalculating BFs.
3. The first node with BF = ±2 is **x**. If no node hits ±2, you're done.
4. Find **y** (x's child on the heavy side).
5. **Compare the signs of BF(x) and BF(y):**
    - **Same sign** → **single rotation** on x.
    - **Different signs** → **double rotation**. Find z, rotate on y, then rotate on x.
6. Reattach the rotated subtree to x's old parent (or make it the new root).

After an insertion, one fix (single or double) is always enough. The rotation brings the subtree back to the height it had **before** the insert, so every node above it is balanced again.

---

## What throws a tree out of balance: the 4 cases

The case name describes the path from x down toward the new node.

| Case | BF(x) | BF(y) | Signs | Solution |
| --- | --- | --- | --- | --- |
| **1. Left-Left (LL)** | +2 | +1 | same | Single **right** rotation on x |
| **2. Right-Right (RR)** | −2 | −1 | same | Single **left** rotation on x |
| **3. Left-Right (LR)** | +2 | −1 | different | Single **left** rotation on y, then single **right** rotation on x |
| **4. Right-Left (RL)** | −2 | +1 | different | Single **right** rotation on y, then single **left** rotation on x |

**Memory tricks:**

- **Rotate away from the heavy side.** Left-heavy → rotate right. Right-heavy → rotate left.
- **Straight line** (LL or RR) → one rotation. **Zig-zag** (LR or RL) → two rotations.

---

## Single rotations

### Single right rotation on x (fixes Left-Left)

```
          x                  y
         / \               /   \
        y   T3     →     T1     x
       / \                     / \
      T1  T2                 T2   T3
```

1. **y moves up** into x's spot.
2. **x becomes y's right child.**
3. **y's old right subtree (T2) becomes x's left subtree.**

T2 can move there because every value in T2 is greater than y and less than x.

**Example:** insert 30, 20, 10.

```
      30            BF(30) = +2 → x = 30
     /              BF(20) = +1 → y = 20
    20              same sign → LL
   /
  10
```

Single right rotation on 30:

```
    20
   /  \
  10   30
```

### Single left rotation on x (fixes Right-Right)

The mirror image:

```
      x                       y
     / \                    /   \
    T1  y          →       x     T3
       / \                / \
      T2  T3            T1   T2
```

1. **y moves up** into x's spot.
2. **x becomes y's left child.**
3. **y's old left subtree (T2) becomes x's right subtree.**

**Example:** insert 10, 20, 30.

```
  10                BF(10) = −2 → x = 10
    \               BF(20) = −1 → y = 20
     20             same sign → RR
       \
        30
```

Single left rotation on 10:

```
    20
   /  \
  10   30
```

---

## Double rotations

### Left-Right: left rotation on y, then right rotation on x

**Start** (x is left-heavy, y is right-heavy, z = y.right):

```
          x
         / \
        y   T4
       / \
      T1  z
         / \
        T2  T3
```

**Step 1: single left rotation on y.** z moves up into y's spot. This turns the zig-zag into a straight Left-Left line:

```
            x
           / \
          z   T4
         / \
        y   T3
       / \
      T1  T2
```

**Step 2: single right rotation on x.** z moves up into x's spot:

```
          z
        /   \
       y     x
      / \   / \
     T1 T2 T3  T4
```

z's left subtree (T2) ends up under y. z's right subtree (T3) ends up under x.

**Example:** insert 30, 10, 20.

```
    30              BF(30) = +2 → x = 30
   /                BF(10) = −1 → y = 10
  10                different signs → LR, z = 20
    \
     20
```

Left rotation on y (10):

```
      30
     /
    20
   /
  10
```

Right rotation on x (30):

```
    20
   /  \
  10   30
```

**Why a single rotation fails here:** a single right rotation on 30 gives

```
  10
    \
     30
    /
   20
```

BF(10) is now −2. The tree is still a zig-zag, just mirrored. The middle value (20) needs to end up on top, and only the double rotation puts it there.

### Right-Left: right rotation on y, then left rotation on x

The mirror image. **Start** (x is right-heavy, y is left-heavy, z = y.left):

```
      x
     / \
    T1  y
       / \
      z   T4
     / \
    T2  T3
```

**Step 1: single right rotation on y** (now a straight Right-Right line):

```
      x
     / \
    T1  z
       / \
      T2  y
         / \
        T3  T4
```

**Step 2: single left rotation on x:**

```
          z
        /   \
       x     y
      / \   / \
     T1 T2 T3  T4
```

**Example:** insert 10, 30, 20.

```
  10                BF(10) = −2 → x = 10
    \               BF(30) = +1 → y = 30
     30             different signs → RL, z = 20
    /
   20
```

Right rotation on y (30), then left rotation on x (10):

```
  10                    20
    \                  /  \
     20       →      10    30
       \
        30
```

### Shortcut to check your answer

After any rotation, sort the three nodes (x, y, and z, or just x and y for single rotations) by value. The **middle value becomes the subtree's root**, the smallest goes on its left, and the largest on its right. In a double rotation, **z always ends up on top**.

---

## Full worked example ⭐ _(on the final)_

**Insert in order: 50, 40, 30, 60, 70, 55, 35**

| Insert | x (BF) | y (BF) | Signs | Case | Fix |
| --- | --- | --- | --- | --- | --- |
| 50 | n/a | | | | none |
| 40 | n/a | | | | none |
| 30 | 50 (+2) | 40 (+1) | same | LL | Right rotation on 50 |
| 60 | n/a | | | | none |
| 70 | 50 (−2) | 60 (−1) | same | RR | Left rotation on 50 |
| 55 | 40 (−2) | 60 (+1) | different | RL, z = 50 | Right rotation on 60, then left rotation on 40 |
| 35 | 40 (+2) | 30 (−1) | different | LR, z = 35 | Left rotation on 30, then right rotation on 40 |

### Insert 50, 40, 30

```
      50
     /
    40
   /
  30
```

BF(40) = +1, BF(50) = +2. x = 50, y = 40, same sign → **LL**. Single right rotation on 50:

```
    40
   /  \
  30   50
```

### Insert 60, 70

After 60, BF(50) = −1 and BF(40) = −1, so the tree is still balanced. Then insert 70:

```
    40
   /  \
  30   50
         \
          60
            \
             70
```

BF(60) = −1, BF(50) = −2, BF(40) = −2. **Both 50 and 40 are unbalanced.** x is the **lowest** one, so x = 50, y = 60. Same sign → **RR**. Single left rotation on 50:

```
    40
   /  \
  30   60
      /  \
     50   70
```

Fixing 50 also fixed 40 (BF(40) is now −1).

### Insert 55

```
     40
    /  \
   30   60
       /  \
      50   70
        \
         55
```

BF(50) = −1, BF(60) = +1, BF(40) = −2. x = 40, y = 60 (right-heavy side). Signs are **different** (− and +) → **RL**. z = 50 (y's child on x's side).

Step 1: single right rotation on y (60). 50 moves up, and 55 (50's old right subtree) becomes 60's left child:

```
     40
    /  \
   30   50
          \
           60
          /  \
        55    70
```

Step 2: single left rotation on x (40). 50 moves up to the root:

```
        50
       /  \
     40    60
    /     /  \
   30    55   70
```

### Insert 35

```
        50
       /  \
     40    60
    /     /  \
   30    55   70
     \
      35
```

BF(30) = −1, BF(40) = +2, BF(50) = +1. x = 40, y = 30. Signs are **different** (+ and −) → **LR**. z = 35.

Step 1: single left rotation on y (30):

```
        50
       /  \
     40    60
    /     /  \
   35    55   70
  /
 30
```

Step 2: single right rotation on x (40):

```
         50
       /    \
     35      60
    /  \    /  \
   30  40  55   70
```

Final tree: perfectly balanced, every BF = 0.

---

## Code (Java)

```java
class Node {
    int key, height;              // a new node is a leaf: height 0
    Node left, right;
    Node(int key) { this.key = key; }
}

int height(Node n) { return n == null ? -1 : n.height; }
int bf(Node n)     { return height(n.left) - height(n.right); }   // LH − RH
void update(Node n) { n.height = 1 + Math.max(height(n.left), height(n.right)); }

Node rotateRight(Node x) {        // fixes Left-Left
    Node y = x.left;
    x.left = y.right;             // T2 moves from y to x
    y.right = x;
    update(x);                    // x is lower now, so update it first
    update(y);
    return y;                     // y is the new root of this subtree
}

Node rotateLeft(Node x) {         // fixes Right-Right
    Node y = x.right;
    x.right = y.left;             // T2 moves from y to x
    y.left = x;
    update(x);
    update(y);
    return y;
}

Node insert(Node n, int key) {
    if (n == null) return new Node(key);            // normal BST insert (Lecture 14)
    if (key < n.key)      n.left  = insert(n.left, key);
    else if (key > n.key) n.right = insert(n.right, key);
    else return n;                                   // no duplicates

    update(n);                                       // runs on the way back up
    if (bf(n) == 2) {                                // n is x, left-heavy; y = n.left
        if (bf(n.left) < 0)                          // signs differ → Left-Right
            n.left = rotateLeft(n.left);             //   rotate on y first
        return rotateRight(n);                       // rotate on x
    }
    if (bf(n) == -2) {                               // n is x, right-heavy; y = n.right
        if (bf(n.right) > 0)                         // signs differ → Right-Left
            n.right = rotateRight(n.right);          //   rotate on y first
        return rotateLeft(n);                        // rotate on x
    }
    return n;
}
// usage: root = insert(root, key);
```

- The recursion checks balance as it **unwinds from the bottom**, so the first node with ±2 it finds is automatically the lowest one (x).
- Each rotation **returns** the subtree's new root, and the caller stores it (`n.left = ...`, `root = ...`). That's how the rotated subtree gets reattached to x's old parent.

---

## Time complexity

| Operation | Time | Why |
| --- | --- | --- |
| One rotation | **O(1)** | Only a few pointers change |
| Search | **O(log n)** | Height is always O(log n) |
| Insert | **O(log n)** | Walk down, walk back up, at most one fix (single or double) |
| Delete | **O(log n)** | Walk down, walk back up, may need a fix at several ancestors |

An AVL tree's height is never more than about **1.44 log₂ n**, so it is always close to a perfectly balanced tree.

**AVL vs. plain BST:** inserting 1, 2, 3, 4, 5, 6, 7 in order into a plain BST makes a right-leaning chain of height 6 (O(n) search). The AVL tree rotates as it goes and ends up perfectly balanced with height 2 (see Practice #2).

---

## Common mistakes

- **Choosing the wrong x.** Pick the **lowest** unbalanced node (the first one you hit walking up from the new node), not the root.
- **Losing the middle subtree.** During a rotation, the subtree between y and x (T2) **switches parents**. Don't drop it.
- **Forgetting to reattach.** The new subtree root must be linked to x's old parent, or become the tree's root.
- **Single rotation on a zig-zag.** LR and RL **always** need two rotations. A single rotation just mirrors the problem.
- **Rotating the wrong way.** Left-heavy → rotate **right**. Right-heavy → rotate **left**.
- **Mixing up BF signs.** This class uses **LH − RH**: positive means left-heavy.

---

## Practice

1. Insert **20, 10, 30, 5, 15, 12** into an empty AVL tree. Show each rotation.

> [!example]- Answer
> No rotations until 12. After inserting 12 (as 15's left child): BF(15) = +1, BF(10) = −1, BF(20) = +2.
> x = 20, y = 10, signs differ → **LR**, z = 15.
> Left rotation on 10 (12 moves from 15 over to 10's right), then right rotation on 20:
> ```
>        15
>       /  \
>     10    20
>    /  \     \
>   5   12     30
> ```

2. Insert **1, 2, 3, 4, 5, 6, 7** in order. What does the final tree look like? Compare it to a plain BST.

> [!example]- Answer
> Four single left rotations (all RR): at 3 (x = 1), at 5 (x = 3), at 6 (x = 2), at 7 (x = 5).
> ```
>         4
>       /   \
>      2     6
>     / \   / \
>    1   3 5   7
> ```
> A plain BST would be a chain 1 → 2 → … → 7 of height 6.

3. After an insert, BF(x) = −2 and BF(y) = +1. Which case is it, where is z, and which rotations do you do?

> [!example]- Answer
> Different signs → **Right-Left**. y = x.right and z = y.left. Single right rotation on y, then single left rotation on x. z ends up as the subtree's root.

4. Insert **40, 20, 60, 10, 30, 25**. Name x, y, z and draw the result.

> [!example]- Answer
> After 25 (30's left child): BF(30) = +1, BF(20) = −1, BF(40) = +2.
> x = 40, y = 20, signs differ → **LR**, z = 30.
> Left rotation on 20, then right rotation on 40:
> ```
>         30
>        /  \
>      20    40
>     /  \     \
>    10   25    60
> ```

---

### Lecture Notes:
![[F96832F3-C671-42B3-9781-D9581DFD89D8_1_105_c.jpeg]]
![[3D14E007-A3D7-4CF4-A72E-28ADE83BDAF5_1_105_c.jpeg]]
![[2D187099-9B06-4689-A94C-22CD21581F0F_1_105_c.jpeg]]
![[D30706ED-70F3-4B50-8EF0-86D2392A4696_1_105_c.jpeg]]
