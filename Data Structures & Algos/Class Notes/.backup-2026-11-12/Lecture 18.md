# AVL Tree: 
- AVL is a self-balancing BST 
- AVL is always blanced before node insertion / deletion 
- Each Node has a balance factor BF = LH - RH 
## What throws a tree out of balance 
1. Left-Left Imbalance
	- Solution: Single Right Rotation on X
2. Right-Right Imbalance
	- Solution: Single left rotation on X
3. Left-Right Imbalance 
	- Solution: Single left Rotation on y followed by single right rotation on X
4. Right-Left Imbalance
	- Solution: Single right rotation on y followed by single left rotation on X

Note: The Z pointer is only needed when x and y have different signs 
## Terminology: 
```
{x: pointer to critical node }
{y: pointer to the child of x on the heavy side}
{z: pointer to the child of y on the side of x}
```

**Drawing out the balance steps of an AVL Tree is commonly a question on the final**
### Lecture Notes:
![[F96832F3-C671-42B3-9781-D9581DFD89D8_1_105_c.jpeg]]
![[3D14E007-A3D7-4CF4-A72E-28ADE83BDAF5_1_105_c.jpeg]]
![[2D187099-9B06-4689-A94C-22CD21581F0F_1_105_c.jpeg]]
![[D30706ED-70F3-4B50-8EF0-86D2392A4696_1_105_c.jpeg]]

