[[Data Structures & Algos/Class Notes/Lectures|← All lectures]]

# Lecture 20: Hash Tables

Builds on [[Data Structures & Algos/Class Notes/Lecture 12|Lecture 12]] (linear search vs. binary search). Hashing is a third way to search, and the fastest on average.

> [!important] On the final
> Expect a question like the [[#Final exam example]]: you get a hash function, a collision resolution method, and a list of keys to insert. Know how to trace all three probing methods by hand.

---

## What hashing is

**Hashing** maps each key to a slot (address) in a table using a **hash function**.

```
Key  →  Hash function  →  Hash address (table index)
```

- The hash function takes the **key** as its argument and returns an index from 0 to m − 1, where **m** is the table size.
- Each key is a **unique** value (like an ID number), so it belongs in exactly one slot.
- The most common hash function is the **division method**: **H(k) = k mod m**.

**Example:** m = 11, so H(k) = k mod 11.

| Key | k mod 11 | Slot |
| --- | --- | --- |
| 13 | 13 mod 11 | 2 |
| 30 | 30 mod 11 | 8 |
| 55 | 55 mod 11 | 0 |

A good hash function:

- is **fast** to compute,
- always gives the **same** slot for the same key,
- **spreads keys evenly** across the table, so collisions are rare.

Table sizes are usually **prime** numbers, because k mod (a prime) spreads keys out better.

---

## Collisions

A **collision** happens when a key hashes to a slot that **already holds data**.

**Example:** with m = 11, both 13 and 24 hash to slot 2 (13 mod 11 = 2 and 24 mod 11 = 2).

Collisions can't be avoided completely (there are far more possible keys than slots), so every hash table needs a **collision resolution** method that decides where the second key goes.

---

## Hashing issues

Two main design decisions:

### 1. Table size

| | Static hashing | Dynamic hashing |
| --- | --- | --- |
| Table size | **Fixed**, chosen up front | **Can grow** as keys are added |
| When it fills up | New keys can't be inserted | A bigger table is made and every key is **rehashed** into it |

Every key has to be rehashed when the table grows because H(k) = k mod m depends on m. A new m means new slots.

**Load factor:** λ = n / m (keys stored ÷ table size). The fuller the table, the more collisions. Open addressing works best when the table stays **about half full or less**.

### 2. Collision resolution for static hashing (open addressing)

With **open addressing**, every key is stored **directly in the table**. On a collision, you **probe** (check) other slots in a fixed order until you find an empty one.

Let **d = H(k)** be the key's **home slot** and **j = 1, 2, 3, …** the probe number. Every probe is taken **mod m**, so it **wraps around** past the end of the table.

| Method | j-th probe | Idea |
| --- | --- | --- |
| Linear probing | (d + j) mod m | Check the next slot, then the next, … |
| Quadratic probing | (d + j²) mod m | Jump 1, 4, 9, 16, … away from the home slot |
| Double hashing | (d + j · H′(k)) mod m | A second hash function sets each key's step size |

**Running example for all three:** m = 11, H(k) = k mod 11. Insert **13, 24, 35**. All three hash to slot **2**.

#### Linear probing

Check d + 1, d + 2, d + 3, … and wrap around all the way to d − 1. That covers every slot in the table.

- 13 → 2 ✓
- 24 → 2 ✗, 3 ✓
- 35 → 2 ✗, 3 ✗, 4 ✓

```
index:  0   1   2   3   4   5   6   7   8   9   10
        -   -   13  24  35  -   -   -   -   -   -
```

**Problem: primary clustering.** Keys pile up into one solid block (slots 2–4). Any new key that lands anywhere in the block has to walk to the end of it, and the block keeps growing.

#### Quadratic probing

Check d + 1², d + 2², d + 3², … which is d + 1, d + 4, d + 9, … The jumps get **bigger** each time, so colliding keys get **spread out** instead of piling up next to each other.

- 13 → 2 ✓
- 24 → 2 ✗, 2 + 1 = 3 ✓
- 35 → 2 ✗, 2 + 1 = 3 ✗, 2 + 4 = 6 ✓

```
index:  0   1   2   3   4   5   6   7   8   9   10
        -   -   13  24  -   -   35  -   -   -   -
```

Always add j² to the **home slot d**, not to the last slot you checked.

**Problem: secondary clustering.** Keys with the same home slot still follow the **same** probe path (from slot 2 here: 2 → 3 → 6 → 0 → 7 → …). Fewer pile-ups than linear probing, but not zero.

> [!important] Only probe half the table
> With quadratic probing, stop after about **m / 2** probes. If you still haven't found an empty slot, the key **can't be hashed** (overflow).
> **Why:** after j = m/2, the probes start **repeating** slots you already checked, because (m − j)² mod m = j² mod m. Probing further can't find anything new.
> If m is **prime** and the table is **at most half full**, quadratic probing is guaranteed to find an empty slot.

#### Double hashing

Use a **second hash function H′(k)** to give each key its own **step size**. Probe d + 1·H′(k), d + 2·H′(k), d + 3·H′(k), …

For this example, H′(k) = 7 − (k mod 7), which always gives a step from 1 to 7.

- 13 → 2 ✓
- 24: H′(24) = 7 − 3 = **4** → 2 ✗, 2 + 4 = 6 ✓
- 35: H′(35) = 7 − 0 = **7** → 2 ✗, 2 + 7 = 9 ✓

```
index:  0   1   2   3   4   5   6   7   8   9   10
        -   -   13  -   -   -   24  -   -   35  -
```

24 and 35 have the **same home slot but different step sizes**, so they follow **different paths**. That's what gets rid of clustering.

Rules for H′:

- H′(k) must **never be 0**, or you'd probe the same slot forever.
- With a prime m, any step from 1 to m − 1 eventually reaches every slot.
- If a problem gives you H′, use that one.

#### Side-by-side

| | Linear | Quadratic | Double hashing |
| --- | --- | --- | --- |
| j-th probe | d + j | d + j² | d + j · H′(k) |
| Running example (13, 24, 35) | slots 2, 3, 4 | slots 2, 3, 6 | slots 2, 6, 9 |
| Clustering | **Primary** (solid blocks) | **Secondary** (same home → same path) | Almost none |
| Can reach every slot? | Yes | No, only about half | Yes, if m is prime |
| Extra work | None | None | Computing a second hash |

> [!note] Another approach: separate chaining
> Instead of probing, each slot holds a **linked list** of every key that hashed there, and a collision just adds to the list. You may see it in other courses; this lecture uses open addressing.

---

## Searching a hash table

To find a key, follow the **same probe sequence** you used to insert it:

1. Compute d = H(k) and check slot d.
2. Slot holds the key → **found**.
3. Slot holds a **different** key → keep probing (next j).
4. Slot is **empty** → **not found**. If the key were in the table, it would have been placed here.

> [!warning] Deleting
> Because a search stops at an empty slot, you can't just empty a slot to delete a key. Keys further along that probe path would become unreachable. Hash tables mark the slot as **deleted** instead, so searches keep probing past it.

---

## Speed: hashing vs. the other searches

| Method | Time | Needs |
| --- | --- | --- |
| Linear search | O(n) | Nothing |
| Binary search | O(log₂ n) | A **sorted** array |
| Hashing | **O(1)** average | A good hash function and a table that isn't too full |

Hashing's O(1) is the **average** case. In the **worst** case (every key collides along the same path), a search is **O(n)**.

---

## Code (Java)

Open addressing with quadratic probing, following the "probe half the table" rule:

```java
class HashTable {
    private Integer[] table;   // null = empty slot
    private int m;             // table size

    HashTable(int size) { m = size; table = new Integer[m]; }

    int hash(int key) { return Math.floorMod(key, m); }   // key mod m, never negative

    boolean insert(int key) {
        int d = hash(key);
        for (int j = 0; j <= m / 2; j++) {          // j = 0 is the home slot
            int slot = (d + j * j) % m;             // quadratic: d + j²
            if (table[slot] == null) {
                table[slot] = key;
                return true;
            }
        }
        return false;                               // no empty slot in half the table: can't hash
    }

    int search(int key) {
        int d = hash(key);
        for (int j = 0; j <= m / 2; j++) {
            int slot = (d + j * j) % m;
            if (table[slot] == null) return -1;     // empty slot: not in the table
            if (table[slot] == key)  return slot;   // found
        }
        return -1;
    }
}
```

- Only the probe line changes between methods. Linear probing: `(d + j) % m`, and loop `j < m` to cover the whole table. Double hashing: `(d + j * hash2(key)) % m`.
- `% m` on every probe is what makes the search wrap around.

---

## Final exam example

> **H(k) = k mod 20**, collision resolution: **quadratic probing**
> Insert, in order: **7, 15, 27, 35, 65, 47, 67**

Try it before opening the answer. Draw slots 0 to 19 and insert one key at a time.

> [!tip]- Hint
> 27, 47 and 67 all hash to slot 7. Their probes are 7 + 1, 7 + 4, 7 + 9, 7 + 16, … and anything past 19 wraps around with mod 20.

> [!example]- Answer
> | Key | Home slot (k mod 20) | Slots probed | Placed at |
> | --- | --- | --- | --- |
> | 7 | 7 | 7 ✓ | **7** |
> | 15 | 15 | 15 ✓ | **15** |
> | 27 | 7 | 7 ✗, 8 ✓ | **8** |
> | 35 | 15 | 15 ✗, 16 ✓ | **16** |
> | 65 | 5 | 5 ✓ | **5** |
> | 47 | 7 | 7 ✗, 8 ✗, 11 ✓ | **11** |
> | 67 | 7 | 7 ✗, 8 ✗, 11 ✗, 16 ✗, 3 ✓ | **3** |
>
> ```
> index:  0   1   2   3   4   5   6   7   8   9   10  11  12  13  14  15  16  17  18  19
>         -   -   -   67  -   65  -   7   27  -   -   47  -   -   -   15  35  -   -   -
> ```
>
> **Watch 67:** it collides 4 times. The 4th probe is 7 + 4² = 23, which wraps to 23 mod 20 = **3**. It also hits 16, which 35 took even though 35's home slot was 15.

---

## Common mistakes

- **Forgetting to wrap around.** Every probe is mod m. In the exam example, 7 + 16 = 23 → slot **3**, not 23.
- **Jumping from the wrong place in quadratic probing.** Add j² to the **home slot**: d + 1, d + 4, d + 9. Don't add it to the last slot you checked.
- **Thinking quadratic probing keeps values next to each other.** It's the opposite: the growing jumps spread colliding keys apart. Linear probing is the one that bunches them up.
- **Using the wrong value for H′.** The double hashing step is H′ of the **key**, computed once, then multiplied by j.
- **Stopping a search at a different key.** A different key means keep probing. Only an **empty** slot means "not found."
- **Saying hashing is always O(1).** It's O(1) on **average**. The worst case is O(n).

---

## Practice

1. Redo the [[#Final exam example]] with **linear probing**. Where does each key go, and where is the cluster?

> [!example]- Answer
> 7 → 7, 15 → 15, 27 → 8, 35 → 16, 65 → 5, 47 → 7 ✗, 8 ✗, **9**, 67 → 7 ✗, 8 ✗, 9 ✗, **10**.
> ```
> index:  0   1   2   3   4   5   6   7   8   9   10  11  12  13  14  15  16  17  18  19
>         -   -   -   -   -   65  -   7   27  47  67  -   -   -   -   15  35  -   -   -
> ```
> Slots 7–10 form a solid cluster (primary clustering). Quadratic probing sent 67 all the way to slot 3 instead.

2. Start from the **quadratic probing** answer to the final exam example. Insert **87**. Where does it go, and how many slots do you check?

> [!example]- Answer
> 87 mod 20 = 7. Probes: 7 ✗, 8 ✗, 11 ✗, 16 ✗, 3 ✗ (67 is there now), then 7 + 5² = 32 → 32 mod 20 = **12** ✓. It takes **6** probes.

3. Same starting table (without 87). Search for **55**. Is it found?

> [!example]- Answer
> 55 mod 20 = 15. Slot 15 holds 15 (keep going), slot 16 holds 35 (keep going), slot 15 + 4 = 19 is **empty** → **not found** after checking 3 slots.

4. Double hashing: m = 11, H(k) = k mod 11, H′(k) = 7 − (k mod 7). Insert **22, 33, 44, 110**.

> [!example]- Answer
> - 22 → 0 ✓
> - 33 → 0 ✗. H′(33) = 7 − 5 = 2 → slot 2 ✓
> - 44 → 0 ✗. H′(44) = 7 − 2 = 5 → slot 5 ✓
> - 110 → 0 ✗. H′(110) = 7 − 5 = 2 → slot 2 ✗, slot 4 ✓
> ```
> index:  0   1   2   3   4    5   6   7   8   9   10
>         22  -   33  -   110  44  -   -   -   -   -
> ```
> 110 has the same step size as 33, so it follows 33's path. 44 has a different step and skips straight to 5.

5. Why is m = 20 a weak table size for quadratic probing? Hint: list the slots probed from home slot 7 for j = 0 to 10.

> [!example]- Answer
> The probes from slot 7 are 7, 8, 11, 16, 3, 12, **3, 16, 11, 8, 7**. After j = 5 they only repeat, so from slot 7 quadratic probing can reach just **6 of the 20 slots**. 20 isn't prime. With a prime size like 19 or 23, the first half of the probes all hit different slots.

# Lecture Notes
![[F71898D7-B5D0-45CE-98E3-B026984E2291_1_102_o.jpeg]]
![[F0E84026-FC36-4B47-9584-DA6B2B6DBA84_1_102_o.jpeg]]
![[68F31FD8-C345-4357-AE8C-D5486BEE772E_1_102_o.jpeg]]