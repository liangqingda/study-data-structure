## 概述

```markdown
# 数据结构分为线性结构和非线性结构

# 线性结构
- 数据元素之间存在一对一的线性关系
- 线性结构有两种不同的存储结构，即顺序存储结构和链式存储结构
- 顺序存储的线性表称为顺序表，顺序表中的存储元素是连续的，如数组
- 链式存储的线性表称为链表，链表中的存储元素不一定是连续的，元素结点中存放数据元素以及相邻元素的地址信息，如链表
- 线性结构常见的有数组、队列、栈、链表等。

# 非线性结构
- 非线性结构包括：多维数组、广义表、数结构、图结构
```

## 线性结构

### 1. 数组

- JS里数组就是API的调用

### 1. 稀疏数组

- 通常用于压缩程序的大小，用于优化；
- 实现原理：稀疏数组用来记录原数组中有效数据的坐标或位置
- 示例

  ```javascript
  // 原始数组
  const arr = [
    [0, 0, 0, 22, 0, 0, 15],
    [0, 11, 0, 0, 0, 17, 0],
    [0, 0, 0, -6, 0, 0, 0],
    [0, 0, 0, 0, 0, 39, 0],
    [91, 0, 0, 0, 0, 0, 0],
    [0, 0, 28, 0, 0, 0, 0],
  ];
  // 以上为一个六行七列的二维数组，假设对我们有意义的数值为除0之外的数值，并且0占据大部分，那么就可以利用稀疏数组来进行优化，从而降低程序的大小；

  // 稀疏数组代替：
  const sparseArr = [
    [6, 7, 8],
    [0, 3, 22],
    [0, 6, 15],
    [1, 1, 11],
    [1, 5, 17],
    [2, 3, -6],
    [3, 5, 39],
    [4, 0, 91],
    [5, 2, 28],
  ];
  // 释：稀疏数组用一个三列多行的二维数组，优化并代替了六行七列的二维数组。其中，第一行的第一列的数值代表行数、第二列代表列数，第三列代表有效数值的个数（即除0之外的数值），所以第一行[6, 7, 8]，的含义为：六行七列8个有效值；后面的每一行存放的是有效值的位置以及值，第一列指定了有效值所在行，第二列指定了有效值所在列，第三列指定了有效值的值；

  // 优化之前六行七列存放了42个数据元素，优化之后九行三列存放了27个数据元素
  ```

### 2. 栈

- 受限的线性结构，元素的插入和删除只能在同一端进行操作。允许插入和删除的一端为变化的一端，称为栈顶，另一端为固定的一端，称为栈底。
- 后进先出

### 3. 队列

- 受限的线性结构
- 先进先出

### 4. 链表

- 类似火车的一种线性数据结构，每一节车厢存放着数据和指向下一个车厢的引用；而火车头指向第一节车厢（即第一个数据元素）
- 链表不会按照线性的顺序存储数据，而是在每一个结点里存放了下一个结点的指针（引用）；由于不必须按照顺序存储，链表在插入的时候可以达到O(1)的复杂度，比另一种线性表顺序表快得多

### 5. 双向链表

- 指每一节车厢，存放的自己的数据、指向下一车厢的引用，指向前一车厢的引用；车头指向第一节车厢，车尾指向最后一节车厢；

## 非线性结构

### 1. 二叉树

#### 基础

```markdown
# 数组、链表、数三种数据结构存储方式分析
1. 数组
- 优点：通过下标方式访问元素，查询速度快。对于有序数组，还可以通过二分查找提高检索速度
- 缺点：如果要删除或插入某个值，会使整体移动，效率较低
2. 链表
- 优点：在一定程度上对数组存储方式有所优化，插入和删除某个结点效率较好
- 缺点：查询效率较低
3. 树
- 能提高数据存储、读取效率，比如利用二叉排序树，既可以保证数据的检索速度，同时也可以保证数据的插入、删除、修改的速度。

- 二叉排序树即大的放右边，小的放左边；比如：[7, 3, 5, 19, 22]，根结点为7，3比7小，所以放在7的左边作为7的左子结点，5比7小，而比3大，所以放在3的右边作为3的右子结点，19比7大，所以放在7的右边作为7的右子结点，22比7大且比19大，所以放在19的右边作为19的右子结点

# 树的常见术语
1. 结点：即数据项
2. 根结点：没有父结点的结点
3. 父结点
4. 子结点
5. 叶子结点：没有子结点的结点
6. 结点的权：即结点的值
7. 路径：从根结点找到某个结点的路线
8. 层：比如，根结点为1层，根结点的所有子结点也是1层
9. 子树：即结点A以及它的左右子结点可以看作一个小整体，这个小整体可以说是A的父结点的子树，也可以说是A的父结点的父结点的子树等等
10. 树的高度：即最大的层数，一共有多少层
11. 森林：多颗子树构成森林

# 二叉树介绍
- 树有很多种，每个结点最多只能有两个子结点的一种形式称为二叉树
- 二叉树的子结点分为左结点和右结点
- 满二叉树：如果某二叉树的所有叶子结点都在最后一层，并且结点总数=2^n - 1，n为层数，则我们成为满二叉树；图示：image/满二叉树.png
- 完全二叉树：如果某二叉树的所有叶子结点都在最后一层或者倒数第二层，并且最后一层的叶子结点在左边连续，倒数第二层的叶子结点在右边连续，则称之为完全二叉树；图示：image/完全二叉树.png
```

#### 前序、中序、后序遍历二叉树

```markdown
# 介绍
- 前序：先输出父结点，在输出左子树和右子树
- 中序：先遍历左子树，再输出父结点，最后遍历有子树
- 后序：先遍历左子树，再遍历右子树，最后输出父结点
```

代码：

```javascript
// 英雄结点
class HeroNode {
  no; // 英雄编号
  name; // 英雄名称
  left; // 左子结点
  right; // 右子结点

  constructor(no, name) {
    this.no = no;
    this.name = name;
  }

  // 前序遍历结点
  preOrder() {
    // 先输出父结点
    console.log(this);
    // 递归前序遍历左子树
    this.left && this.left.preOrder();
    // 递归前序遍历右子数
    this.right && this.right.preOrder();
  }

  // 中序遍历结点
  midOrder() {
    // 先递归左子树中序遍历
    this.left && this.left.midOrder();
    // 输出父结点
    console.log(this);
    // 递归右子数中序遍历
    this.right && this.right.midOrder();
  }

  // 后续遍历结点
  afterOrder() {
    // 递归左子树后续遍历
    this.left && this.left.afterOrder();
    // 先递归右子数后续遍历
    this.right && this.right.afterOrder();
    // 输出父结点
    console.log(this);
  }
}

// 二叉树
class BinaryTree {
  root;

  constructor(root) {
    this.root = root;
  }

  // 前序遍历二叉树
  preOrder() {
    this.root && this.root.preOrder();
  }

  // 中序遍历二叉树
  midOrder() {
    this.root && this.root.midOrder(); 
  }

  // 后续遍历二叉树
  afterOrder() {
    this.root && this.root.afterOrder();
  }
}

/*------------------测试代码--------------*/
const root = new HeroNode(1, '宋江');
const binaryTree = new BinaryTree(root);
const node2 = new HeroNode(2, '吴用');
const node3 = new HeroNode(3, '卢俊义');
const node4 = new HeroNode(4, '林冲');
const node5 = new HeroNode(5, '关胜');
// 向root挂载结点
root.left = node2;
root.right = node3;
node3.right = node4;
node3.left = node5;
console.log('前序：')
binaryTree.preOrder();
console.log('中序：');
binaryTree.midOrder();
console.log('后续：');
binaryTree.afterOrder();
```

#### 二叉树查找指定结点

```markdown
> 要求：
1. 编写前序查找、中序查找、后续查找的方法
2. 使用三种查找方式，查找heroNo=5的结点
3. 分析各种查找方式，分别比较了多少次

> 分析：
经比较，前序查找比较了4次，中序比较了3次，后续比较了2次（这里指this.no === no的比较次数，而不是方法运行的次数）
```

代码：

```javascript
/* 代码延用前一章节 */

// 基于前一章节HeroNode类新增方法
class HeroNode {
  // 前序查找
  preOrderSearch(no) {
    if (this.no === no) {
 			return this;   
    }
 
    let resNode = null;
		if (this.left) {
      resNode = this.left.preOrderSearch(no);
      if (resNode) return resNode;
    }
  
    if (this.right) {
      resNode = this.right.preOrderSearch(no);
    }
  
    return resNode;
  }
  
  // 中序查找
  midOrderSearch(no) {
    let resNode = null;
    if (this.left) {
      resNode = this.left.midOrderSearch(no);
      if (resNode) return resNode;
    }
  
    if (this.no === no) {
      return this;
    }
  
    if (this.right) {
      resNode = this.right.midOrderSearch(no);
    }
  
    return resNode;
  }
  
  // 后续查找
  afterOrderSearch(no) {
    let resNode = null;
    if (this.left) {
      resNode = this.left.afterOrderSearch(no);
      if (resNode) return resNode;
    }
  
    if (this.right) {
      resNode = this.right.afterOrderSearch(no);
      if (resNode) return resNode;
    }
  
    if (this.no === no) {
      return this;
    }
  
    return resNode;
  }
}

// 基于前一章节BinaryTree类新增方法
class BinaryTree {
  preOrderSearch(no) {
    if (this.root) {
      return this.root.preOrderSearch(no);
    }

    return null;
  }

  midOrderSearch(no) {
    if (this.root) {
      return this.root.midOrderSearch(no);
    }

    return null;
  }

  afterOrderSearch(no) {
    if (this.root) {
      return this.root.afterOrderSearch(no);
    }

    return null;
  }
}
```

#### 二叉树-删除结点

```markdown
> 如下：
1. 如果删除的结点是叶子结点，则直接删除该结点
2. 如果删除的结点时非叶子结点，则应该删除子树
3. 删除5号结点和3号子树
```

代码：

```javascript
/* 代码延用前一章节 */

// 基于HeroNode新增方法：
class HeroNode {
  delNode(no) {
    // 判断当前结点的左子树是不是要删除的结点
    if (this.left && this.left.no === no) {
      this.left = null;
      return true;
    }
  
    // 判断当前结点的右子树是不是要删除的结点
    if (this.right && this.right.no === no) {
      this.right = null;
      return true;
    }
  
    let isDel = false;
    // 左子树递归进行删除
    if (this.left) {
      isDel = this.left.delNode(no);
    }
  
    // 右子树递归进行删除
    if (!isDel && this.right) {
      isDel = this.right.delNode(no);
    }
  
    return isDel;
  }
}

// 基于BinaryTree新增方法
class BinaryTree {
  delNode(no) {
    if (this.root) {
      if (this.root.no === no) {
        this.root = null;
      } else {
        this.root.delNode(no);
      }
    }
  }
}
```

#### 顺序存储二叉树

```markdown
# 概念
> 从数据存储来看，数组存储方式和树的存储方式可以相互转换；
> 图示：image/顺序存储二叉树.png
> 树以数组的方式存放的时候仍可以进行二叉树的相关操作，如前序遍历、中序遍历、后续遍历
> 特点：
1. 顺序二叉树通常只考虑完全二叉树
2. 第n个元素的左子结点在数组中的下标为：2*n + 1
3. 第n个元素的右子结点在数组中的下标为：2*n + 2
> 说明：
1. n：表示二叉树中第几个元素（从0开始编号，即0代表第一个）
2. 比如二叉树中第0个元素的左子结点即是根结点的左子结点，所以它的左子结点在数组中的位置为：2*0+1；第二个元素的左子结点即为根结点的右子结点，所以它的左子结点在数组中的位置为：2*2+1；
3. 根据特点可知树与数组的转换逻辑：先将树的根结点存放至数组下标为0的位置，再将左子结点和右子结点依次放入1和2的位置，再将左子结点的左右依次放入3和4，再将右子结点的左右依次放入5和6，依次类推，即同一层级，先存左，再存右。
```

#### 线索二叉树

```markdown
# 介绍
> n个结点的二叉链表中含有n+1个空指针域。利用二叉链表中的空指针域，存放指向该结点在某种遍历次序下的前驱和后继结点的指针（这种附加的指针称为“线索”）
> 这种加上了线索的二叉链表称为线索链表，相应的二叉树称为线索二叉树。根据线索性质的不同，线索二叉树可分为前序线索二叉树、中序线索二叉树和后续线索二叉树三种。
> 一个结点的前一个结点，称为前驱结点
> 一个结点的后一个结点，称为后继结点
> 如图image/线索化二叉树.png，含有七个空指针域；对该二叉树进行中序遍历得到的数列为：[8, 3, 10, 1, 14, 6]，即在中序遍历时，结点3的前驱结点为8，后继结点为10。

# 案例
> 将图image/线索化二叉树.png中的二叉树进行中序线索二叉树；（中序遍历的结果为：[8, 3, 10, 1, 14, 6]）。
1. 含有空指针域的结点分别是：8，10，14，6，其中8，10，14的左右都是空指针域，6的右为空指针域。
2. 根据结果，8没有前驱结点，有后继结点3，所以让8的右子结点指向3；10的左子结点指向3，10的右子结点指向1；14的左子结点指向1，右子3. 结点指向6；6的前驱结点是14，由于本身的左子结点就是指向14的，所以不用动。 
> 当线索化二叉树后，Node结点的属性left和right右如下两种情况：
1. left指向的是左子树，也可能是前驱结点。比如1结点的left指向的左子树，而10结点的left指向的就是前驱结点；
2. right指向的是右子树，也可能是后继结点。比如1结点的right指向的右子树，而10结点的right指向的是后继结点； 
```

代码：

```javascript
/* 代码延用前一章节 */

// 基于HeroNode类新增属性：
leftType = 0; // 如果值为0，说明指向的是左子树，如果值为1，说明指向的是前驱结点
rightType = 0; // 如果值为0，说明指向的是右子树，如果值为1，说明指向的是后继结点

// 基于BinaryTree新增属性和方法：
// 存放上一个处理的结点
pre = null; 
/**
 * 用于对二叉树进行中序线索化
 * @param node 当前需要线索化的结点 
 */
threadedMid(node) {
  if (!node) return; 
  // 线索化左子树
  this.threadedMid(node.left);
  /**
   * 线索化当前结点
   * 1. 处理当前结点的前驱结点
   * 2. 处理当前结点的后继结点
   */
  if (!node.left) {
    node.left = this.pre;
    node.leftType = 1;
  }

  if (this.pre && !this.pre.right) {
    this.pre.right = node;
    this.pre.rightType = 1;
  }

  // 每处理一个结点后，让当前结点是下一个结点的前驱结点
  this.pre = node;
  // 线索化右子树
  this.threadedMid(node.right); 
}

// 测试
const root = new HeroNode(1, 'tom');
const node1 = new HeroNode(3, 'jack');
const node2 = new HeroNode(6, 'smith');
const node3 = new HeroNode(8, 'mary');
const node4 = new HeroNode(10, 'king');
const node5 = new HeroNode(14, 'dim');
root.left = node1;
root.right = node2;
node1.left = node3;
node1.right = node4;
node2.left = node5;

const binaryTree = new BinaryTree();
binaryTree.root = root;
binaryTree.threadedMid(root);
console.log(node5.left);

```

#### 遍历线索化二叉树

```markdown
# 说明
> 当线索化二叉树后，Node结点的left和right右如下变化：
1. left指向的是左子树，也可能指向的是前驱结点。
2. right指向的是右子树，也可能指向的是后继结点。
所以再用以往的遍历方式得到的结果会是不准确的，甚至会运行报错。
此时需要使用新的方式遍历线索化二叉树，各个结点可以通过线性方式遍历。因此无需使用递归的方式，这样也提高了效率。遍历的次序应当和对应的遍历方式保持一致。比如经过中序线性化的二叉树适用于中序遍历。
```

代码：

```javascript
/* 代码延用前一章节 */

// 基于BinaryTree新增方法：
threadedMidList() {
  let node = this.root;
  while (node) {
    // 循环找到第一个leftType值为1的结点，该结点即为中序遍历拿到的第一个结点
    while (node.leftType === 0) {
      node = node.left;
    }
    console.log(node);
    // 如果当前结点的右指针指向的是后继结点，就一直输出
    while (node.rightType === 1) {
      node = node.right;
      console.log(node);
    }
    // 替换遍历的结点
    node = node.right;
  }
}
```

#### 二叉排序树

```markdown
# 介绍
对于二叉排序树的任何一个非叶子节点，要求左子节点的值小等于当前节点的值，右子节点的值大等于当前节点的值。
```

代码：

```javascript
// 基础节点
class Node {
  value = null;
  left = null;
  right = null;

  constructor(value) {
    this.value = value;
  }

  /**
   * 用于添加节点，递归形式添加节点，满足二叉排序树
   */
  addNode(node) {
    if (node === null) return;
    // 判断传入节点的值与当前子树的根节点（即当前节点）的值关系
    if (node.value < this.value) {
      if (!this.left) {
        // 没有左子节点，则把传入的节点挂在左子节点
        this.left = node;
      } else {
        // 有左子节点，则向左递归
        this.left.addNode(node);
      }
    } else {
      if (!this.right) {
        this.right = node;
      } else {
        this.right.addNode(node);
      }
    }
  }

  /**
   * 中序遍历
   */
  midOrder() {
    this.left && this.left.midOrder();
    console.log(this.value);
    this.right && this.right.midOrder();
  }
}


// 二叉排序树
class BinarySortTree {
  rootNode = null; // 根节点
  
  /**
   * 向二叉排序树添加节点的方法
   */
  addNode(node) {
    if (this.rootNode === null) {
      this.rootNode = node;
    } else {
      this.rootNode.addNode(node);
    }
  }

  /**
   * 中序遍历二叉排序树
   */
  midOrder() {
    this.rootNode && this.rootNode.midOrder();
  }
}

// 测试，这组数据中的叶子节点为 2、5、9、12
const arr = [7, 3, 10, 12, 5, 1, 9, 2];
const binarySortTree = new BinarySortTree();
arr.forEach((item) => {
  binarySortTree.addNode(new Node(item));
});
// 中序遍历二叉树，会将数据从小到大有序输出
binarySortTree.midOrder();

```

#### 二叉排序树-删除节点

```javascript
/* 代码延用前一章节 */

// 基于二叉排序树-基础节点类增加方法
class Node {
  /**
   * 查找要删除的节点并返回
   */
  findDelNode(value) {
    if (value === this.value) {
      return this;
    } else if (value < this.value) {
      return this.left ? this.left.findDelNode(value) : null;
    } else {
      return this.right ? this.right.findDelNode(value) : null;
    }
  }

  /**
   * 查找要删除的节点的父结点并返回
   * @param value 传入要删除的节点值
   */
  findParentNode(value) {
    if (this.left?.value === value || this.right?.value === value) {
      // 如果当前节点的左子节点或右子节点的值和要删除的节点值相等，那么当前节点就是要找的节点
      return this;
    }

    if (value < this.value && this.left !== null) {
      return this.left.findParentNode(value);
    } else if (value >= this.value && this.right !== null) {
      return this.right.findParentNode(value);
    } else {
      // 没有找到父结点，即要删除的节点没有父结点
      return null;
    }
  }
}

// 基于二叉排序树-二叉排序树类BinarySortTree新增方法
class BinarySortTree {
  /**
   * 查找要删除的节点并返回
   */
  findDelNode(value) {
    return this.rootNode ? this.rootNode.findDelNode(value) : null;
  }

  /**
   * 查找要删除的节点的父结点并返回
   * @param value 传入要删除的节点值
   */
  findParentNode(value) {
    return this.rootNode ? this.rootNode.findParentNode(value) : null;
  }
  
  /**
   * 删除以传入的节点为根节点的二叉排序树的最小值的节点
   * @param node 传入一个节点
   * @return 返回删除的节点的值 
   */
  delTreeMinNode(node) {
    let target = node;
    while (target.left) {
      // 向左找到最小的
      target = target.left;
    }
  
    // 该节点(target)一定是一个叶子节点
    this.delNodeByValue(target.value);
    return target.value;
  }

  /**
   * 根据值删除节点
   * @param value 传入要删除的节点值
   */
  delNodeByValue(value) {
    if (!this.rootNode) return;
    // 如果这棵二叉树只有一个节点，即只有一个根节点，则直接将根节点置空即可
    if (!this.rootNode.left && !this.rootNode.right) {
      this.rootNode = null;
      return true;
    }

    const targetNode = this.findDelNode(value);
    if (!targetNode) return;
    const targetParentNode = this.findParentNode(value);
    // 删除的节点是一个叶子节点
    if (!targetNode.left && !targetNode.right) {
      if (targetParentNode.left?.value === value) {
        targetParentNode.left = null;
        return true;
      }

      if (targetParentNode.right?.value === value) {
        targetParentNode.right = null;
        return true;
      }

      return;
    }

    // 删除的是有两棵子节点的节点
    if (targetNode.left && targetNode.right) {
      // 找到targetNode右子树下最小的节点删除并拿到删除的节点值
      const minVal = this.delTreeMinNode(targetNode.right);
      targetNode.value = minVal;
      return;
    }

    // 删除的是有一棵子节点的节点
    if (targetNode.left) {
      if (targetParentNode.left?.value === value) {
        targetParentNode.left = targetNode.left;
      } else {
        targetParentNode.right = targetNode.left;
      }
    } else {
      if (targetParentNode.left?.value === value) {
        targetParentNode.left = targetNode.right;
      } else {
        targetParentNode.right = targetNode.right;
      }
    }
  }
}

/* 以下3个测试用例不可同时执行 */

// 1.测试删除叶子节点
binarySortTree.delNodeByValue(2);
binarySortTree.delNodeByValue(5);
binarySortTree.delNodeByValue(9);
binarySortTree.delNodeByValue(12);

// 2.测试删除有一个子节点的节点
binarySortTree.delNodeByValue(1);

// 3.测试删除有两个子节点的节点
binarySortTree.delNodeByValue(7);
```

#### 平衡二叉树（AVL树）

```markdown
# 介绍
1. 平衡二叉树也叫平衡二叉搜索树，又被称为AVL树，可以保证查询效率较高
2. 特点：所有两棵子树的高度差的绝对值不超过1，并且左右两棵子树都是一棵平衡二叉树
3. 平衡二叉树的常用实现方法有：红黑树、AVL算法、替罪羊树、Treap、伸展树等

# 案例
根据数列：[1, 2, 3, 4, 5, 6]，创建一棵二叉排序树，并分析问题所在；
1. 左子树全部为空，从形式上看更像一个单链表
2. 插入速度没有受影响
3. 查询速度明显降低，不能发挥二叉排序树的优势；由于每次还要比较/判断左子树，其查询速度比单链表还要慢
解决方案：平衡二叉树
```

代码：

```javascript
/**
 * 代码延用前一章节
 * 创建平衡二叉树
 * 基于二叉排序树实现一棵平衡二叉树，需要让不平衡变平衡，方法就是左旋转、右旋转（见代码）
 * 当根节点的右子树高度大于左子树高度时，使用左旋转，降低右子树高度，提升左子树高度
 * 当根节点的右子树高度小于左子树高度时，使用右旋转，提升右子树高度，降低左子树高度
 * 最终目的就是让这棵树满足平衡二叉树特点
 */
 
// 基于二叉排序树章节Node类新增方法
class Node {
	/**
   * 获取以当前节点为根节点的树的高度
   */
  getHeight() {
    return Math.max(this.left?.getHeight() || 0, this.right?.getHeight() || 0) + 1;
  }

  /**
   * 获取以当前节点为根节点的左子树的高度
   */
  getLeftHeight() {
    return this.left.getHeight() || 0;
  }

  /**
   * 获取以当前节点为根节点的右子树的高度
   */
  getRightHeight() {
    return this.right.getHeight() || 0;
  }
  
  /**
   * 左旋转方法
   * 当左子树高度小于右子树高度，并且差值大于1时，使用该方法来使二叉排序树变平衡
   * 测试数据：[4, 3, 6, 5, 7, 8]
   */
  leftRotate() {
    // 1. 以当前节点的值作为权值创建一个节点
    const newNode = new Node(this.value);
    // 2. 把新的节点的左子节点设置为当前节点的左子节点
    newNode.left = this.left;
    // 3. 把新的节点的右子节点设置为当前节点的右子节点的左子节点
    newNode.right = this.right?.left;
    // 4. 把当前节点的值替换为右子节点的值
    this.value = this.right?.value;
    // 5. 把当前节点的右子节点设置为右子节点的右子节点
    this.right = this.right?.right;
    // 6. 把当前节点的左子节点设置为新的节点
    this.left = newNode;
  }
  
  /**
   * 右旋转方法
   * 当左子树高度大于右子树高度，并且差值大于1时，使用该方法来使二叉排序树变平衡
   * 测试数据：[10, 12, 9, 8, 7, 6]
   */
  rightRotate() {
    const newNode = new Node(this.value);
    newNode.right = this.right;
    newNode.left = this.left?.right;
    this.value = this.left?.value;
    this.left = this.left?.left;
    this.right = newNode;
  }
  
  /**
   * addNode方法追加代码
   * 每次添加节点后，都判断下当前树是否还满足平衡二叉树，不满足则调用对应方法使其平衡
   */
  addNode() {
    // ...

    if (this.getRightHeight() - this.getLeftHeight() > 1) {
      // 调用左旋转方法，使用二叉树趋于平衡
      this.leftRotate();
    }

    if (this.getLeftHeight() - this.getRightHeight() > 1) {
      // 调用右旋转方法，使用二叉树趋于平衡
      this.rightRotate();
    }
  }
}

// 测试
const arr = [4, 3, 6, 5, 7, 8];
const tree = new BinarySortTree();
arr.forEach((item) => {
  tree.addNode(new Node(item));
});
tree.midOrder();
// 树的高度，输出4（addNode方法追加平衡处理的代码后，输出3）
console.log(tree.rootNode.getHeight());
// 左子树的高度，输出1（addNode方法追加平衡处理的代码后，输出2）
console.log(tree.rootNode.getLeftHeight());
// 右子树的高度，输出3（addNode方法追加平衡处理的代码后，输出2）
console.log(tree.rootNode.getRightHeight());
  
/* 还有双旋转，代码有些啰嗦 */
```

#### 赫夫曼树

```markdown
# 介绍
1. 给定n个权值作为n个叶子结点，构造一颗二叉树，若该树的带权路径长度（wpl）达到最小，称这样的二叉树为最优二叉树，也称为赫夫曼树
2. 赫夫曼树是带权路径长度最小的树，权值较大的结点离根较近

# 概念
1. 路径和路径长度：在一棵树中，从一个结点往下可以达到的孩子或孙子结点之间的通路，称为路径。通路中分支的数目（或者说是走了几层）称为路径长度。若规定根结点的层数为1，则从根结点到第L层结点的路径长度为L-1
2. 结点的权及带权路径长度：若将树中结点赋给一个有着某种含义的数值，则这个数值称为该结点的权；从根结点都某结点之间的路径长度与该结点的权的乘积为带权路径长度
3. 树的带权路径长度：树的带权路径长度规定为所有叶子结点的带权路径长度之和，记为：WPL（weighted path length），权值越大的结点离根结点越近的二叉树才是最优二叉树。
4. WPL最小的就是赫夫曼树

# 构成赫夫曼树步骤
1. 从小到大进行排序，每一个数据都是一个结点，每一个结点可以看成是一颗最简单的二叉树
2. 取出最小的两个数据
3. 组成一颗新的二叉树，新的二叉树的根结点的权值是取出的两个数据之和
4. 再将这颗新的二叉树，以根结点的权值大小再次排序，不断重复这四个步骤，直到数列中所有的数据都被处理，就得到一颗赫夫曼树

# 构建赫夫曼树示例
> 现有数列：13, 7, 8, 3, 29, 6, 1，执行步骤1，从小到大排序后为：1, 3, 6, 7, 8, 13, 29
> 执行步骤2，取出1和3
> 执行步骤3，组成新的二叉树，这颗二叉树的父结点权值为4，左子结点权值为3，右子结点权值为1
> 执行步骤4，此时数列为：4, 6, 7, 8, 13, 29
> 重复执行步骤2，取出4和6
> 重复执行步骤3，组成新的二叉树，这颗二叉树的父结点的权值为10，左子结点权值为6，右子结点为第一次组成的二叉树的父结点，即权值为4
> 重复执行步骤4，此时数列为：7, 8, 10, 13, 29
> ......
> 所有的数据都被处理后，即可得到一颗赫夫曼树：image/赫夫曼树.png
> 每次组成新的二叉树时，通常将权值较大的放在左子树，较小的放在右子树，当然这个不是必须。
```

代码：

```javascript
const arr = [13, 7, 8, 3, 29, 6, 1];

// 结点类
class Node {
  value = null; // 结点权值
  left = null; // 指向左子结点
  right = null; // 指向右子结点

  constructor(value) {
    this.value = value;
  }
}

/**
 * 创建赫夫曼树
 * @param arr 传入数组
 * @return 返回赫夫曼树
 */
function createHuffmanTree(arr) {
  if (!Array.isArray(arr)) return;
  const nodeList = [];
  arr.forEach((item) => {
    nodeList.push(new Node(item));
  });
  // 根据结点权值从小到大排序
  nodeList.sort((a, b) => a.value - b.value);
  // 循环构建赫夫曼树
  while (nodeList.length > 1) {
    // 取出最小的两个数，分别作为左子结点和右子结点（左 + 右 的权值作为父子结点的权值）
    const leftNode = nodeList[0];
    const rightNode = nodeList[1];
    // 创建父子结点，并构建二叉树
    const parent = new Node(leftNode.value + rightNode.value);
    parent.left = leftNode;
    parent.right = rightNode;
    // 从nodeList中删除leftNode和rightNode这两个数据
    nodeList.splice(nodeList.indexOf(leftNode), 1);
    nodeList.splice(nodeList.indexOf(rightNode), 1);
    // 将构建的二叉树parent放到nodeList中
    nodeList.push(parent);
    // 再次排序
    nodeList.sort((a, b) => a.value - b.value);
  }
  
  return nodeList[0];
}

console.log(createHuffmanTree(arr));
```

### 2. 堆

```markdown
# 说明
堆是具有以下性质的完全二叉树：
1. 每个结点的值都大于或等于其左右孩子结点的值，称为大顶堆；对堆中的结点按层从左向右进行编号，存放到数组中后：
arr[i] >= arr[2*i+1] && arr[i] >= arr[2*i+2]
如图：image/小顶堆
2. 每个结点的值都小于或等于其左右孩子结点的值，称为小顶堆；对堆中的结点按层从左向右进行编号，存放到数组中后：
arr[i] <= arr[2*i+1] && arr[i] <= arr[2*i+2]

# 其他
1. 以堆为原理实现的排序算法为堆排序
2. 基于堆实现的数据结构称为优先队列
```

### 3. 多叉树

```markdown
# 介绍
1. 在二叉树中，每个节点有一个数据项，且最多有两个子节点，如果允许每个节点可以有更多的数据项和更多的子节点，就是多叉树
2. 多叉树通过重新组织节点，降低树的高度能对二叉树进行优化

# B树介绍
B是balanced的缩写，平衡的意思；平衡树的前提是这棵树是满足二叉排序树特点的
1. B树的阶：节点的最多子节点个数就是B树的阶，比如2-3树的阶是3，2-3-4树的阶是4
2. B树的搜索：从根结点开始，对节点内的数据项进行二分查找，如果命中则结束，否则进入搜索目标（数据项）所属范围的子节点；重复操作，直到叶子节点为止还没找到，就结束
3. 搜索性能等价于在所有的数据项中做一次二分查找


# 2-3树介绍
2-3树是最简单的B树结构，具有如下特点：
1. 所有叶子节点都在同一层（B树都满足这个条件）
2. 有两个子节点的节点叫二节点，二节点要么没有节点，要么有两个子节点；二节点有一个数据项
3. 有三个子节点的节点叫三节点，三节点要么没有节点，要么有三个子节点；三节点有三个数据项
4. 2-3树是由二节点和三节点构成的树

# 2-3树案例
将数列 [16, 24, 12, 32, 14, 26, 34, 10, 8, 28, 38, 20] 构建成2-3树，并且满足二叉排序树（如果是三节点树，左子节点的数据项小于当前节点的两个数据项，中间子节点的数据项介于当前节点的两个数据项之间，右子节点的数据项大于当前节点的两个数据项）

# 2-3-4树介绍
与2-3树类似，也是B树，只不过多了一个四节点，即有四个子节点，四节点有三个数据项，要么有四个子节点，要么没有子节点

# B+树介绍
1. 与B树类似，是B树的变体，区别是B+树在查找数据时只有在叶子节点才能命中，性能也等价于在所有数据中做一次二分查找
2. 所有数据都出现在叶子节点中，并且每一个叶子节点都是一个链表，且这个链表是有序的
3. 非叶子节点相当于是叶子节点的索引（稀疏索引，既可以通过索引可以找到目标数据所在的叶子节点），而叶子节点相当于是存储数据的数据层
4. 更适合文件索引系统

# B*树介绍
1. B*树是B+树的变体，在B+树的非根和非叶子节点的节点在追加指向兄弟的指针，即兄弟之间有了指针的连接
2. B*树非叶子节点存储的数据项个数至少为：(2/3)*M，即节点的最低使用率为2/3，而B+树节点的最低使用率为1/2
```

未完待续......

### 4. 图

```markdown
# 介绍
1. 结点可以具有零个或多个相邻的元素，两个结点之间的连接成为边。结点也可以成为顶点；

# 常用概念
1. 顶点：就是结点 
2. 边：结点之间的连线就是边
3. 路径：就是从某个结点到另一个结点可达的路线
4. 无向图：结点之间连接没有方向，就是无向图 
5. 有向图：结点之间连接有方向，就是有向图；比如结点A指向了结点B，那么路径只能从A到B，不能从B到A
6. 带权图：边有权值的图叫做带权图，也叫网

# 图的表示方式
1. 二维数组（邻接矩阵），邻接矩阵是表示图形中顶点之间相邻关系的矩阵，对于n个顶点的图而言，矩阵是n行和n列表示的一个矩阵，如图：image/邻接矩阵，1表示行和列代表的数据是相邻节点，0代表不是；
2. 链表（邻接表），邻接矩阵会把很多不存在的边也表示出来（即0代表的），这样会造成空间浪费；而邻接表只关心存在的边，因此没有空间浪费；邻接表由数组+链表组成；如图：image/邻接表
```

未完待续......

### 5. 哈希表

```markdown
# 介绍
- 又称为散列表，是根据关键码值而直接进行访问的数据结构，也就是说，它通过把关键码值映射到表中的一个位置来访问记录，以加快查找的速度。这个映射函数叫做散列函数，存放记录的数组叫做散列表

# 相对于数组的优势
1. 非常快速的插入、删除、查找操作
2. 无论多少数据，插入和删除值需要接近常量的时间，即O(1)的时间级。实际上，只需要几个机器指令即可完成。
3. 在查找上，比数还要快，基本可以瞬间查找到想要的元素
4. 相对于数来说编码要容易很多

# 相对于数组的不足之处
1. 哈希表数据时没有顺序的，所以不能以一种固定的方式（如从小到大）来遍历其中的元素
2. 通常情况下，哈希表中的key是不允许重复的，不能放置相同的key

# 哈希表常见结构
- 数组 + 链表 （即数据类型为：Array<链表>）
- 数组 + 二叉树 （即数据类型为：Array<二叉树>）

# 题
- 有一个公司，当有新员工来报道时，要求将该员工的信息加入（id，姓名），当输入该员工的id时，要求查找到该员工的所有信息
- 要求：
1. 使用哈希表实现，即不使用数据库
2. 添加时，保证按照id从低到高插入
```

## 巴拉

## 算法

### 算法时间复杂度

#### 度量一个程序（算法）执行时间的两种方法

```markdown
1. 事后统计的方法
这种方法可行，但是有两个问题：一是要想对设计的算法的运行性能进行评测，需要实际运行该程序；而是所得时间的统计量依赖于计算机的硬件、软件等环境因素，这种方式，要在同一台计算的相同状态下运行，才能哪个算法比较快
2. 事前估算的方法
通过分析某个算法的时间复杂度来判断哪个算法更优
```

#### 时间频度

```markdown
# 简介
一个算法花费的时间与算法中语句的执行次数成正比例，哪个算法中语句执行次数多，它花费时间就多。一个算法中的语句执行次数称为语句频度或时间频度。记为：T(n)

# 示例：计算1-100所有数字之和，设计两种算法：
const total = 0;
const n = 100;
1. 使用for循环计算
for (let i = 1; i <= n; i += 1) {
  total += 1;
}
时间频度为：T(n) = n + 1;
其中，n指：total += 1要执行的次数，1指最后要执行下判断：i <= n
2. 直接计算
total = (1 + n) * n / 2;
时间频度为：T(n) = 1;

# 忽略常数项
1. 2n + 20 和 2n 随着n变大，结果会无限接近，20可以忽略
2. 3n + 10 和 3n 随着n变大，结果会无限接近，10可以忽略

# 忽略低次项
1. 2n^2 + 3n + 10 和 2n^2 随着n变大，结果会无限接近，可以忽略3n + 10
2. n^2 + 5n + 20 和 n^2 随着n变大，结果会无限接近，可以忽略5n + 20

# 忽略系数
1. 5n^2 + 7n 和 3n^2 + 2n，随着n变大，结果无限接近，可以忽略5和3
2. 而n^3 + 5n 和 6n^3 + 4n，随着n变大，两个结果的比例无限接近6
- 说明多少次方是关键
```

#### 时间复杂度

```markdown
# 简介
1. 一般情况下，算法中的基本操作语句的重复执行次数是问题规模n的某个函数，用T(n)表示，若有某个辅助函数f(n)，使得当n趋近于无穷大时，T(n)/f(n)的极限值为不等于0的常数，则称f(n)是T(n)的同数量级函数。记作T(n)=O(f(n))，成O(f(n))为算法的渐进时间复杂度，简称时间复杂度
例如：
T(n) = n + 1
f(n) = n
此时当n趋近于无穷大时，T(n)/f(n)无限接近于常数1，那么就可以称f(n)是T(n)的同等量级函数；
2. T(n)不同，但时间复杂度可能相同。如：T(n)=n^2+7n+6与T(n)=3n^2+2n+2，它们的T(n)不同，但时间复杂度相同，都为：O(n^2)

# 计算时间复杂度的方法
1. 用常数1代替运行时间中的所有加法常数
2. 修改后的运行次数函数中，只保留最高项
3. 去除最高阶项的系数

# 常见时间复杂度
1. 常数阶O(1)
2. 对数阶O(log2n) log以2为底的n的对数
3. 线性阶O(n)
4. 线性对数阶O(nlog2n)
5. 平方阶O(n^2)
例如两层for循环
6. 立方阶O(n^3)
例如三层for循环
7. k次方阶O(n^k)
8. 指数阶O(2^n)
以上算法时间复杂度由小到大依次为：1 - 8，随着问题规模n的不断增大，上述时间复杂度不断增大，算法的执行效率越低
```

#### 常见时间复杂度示例

- 常数阶

  ```javascript
  let i = 1;
  let j = 2;
  ++i;
  j++;
  const m = i + j;
  // 无论代码执行了多少行，只要没有循环等复杂结构，那这个代码的时间复杂度就是常数阶
  // 即代码在执行的时候，其时间频度并不随着某个变量的增长而增长；
  ```
- 对数阶

  ```javascript
  let i = 0;
  const n = 100;
  while (i < n) {
    i = i * 2;
  }
  // 在while循环里面，每次都将i*2，使得i离n越来越近。假设循环x次后，i就大于n，此时循环退出，也就是说2的x次方等于n，那么x=log2n，也就是说当循环log2n次后，这个代码就结束了；
  // 因此这个代码的时间复杂度为：O(log2n)。O(log2n)的这个2是根据代码变化的；如果是：i = i*3；则是O(log3n)

  数学：如果N=a^x(a>0,a!=1)，即a的x次方等于N，那么数x叫做以a为底N的对数，记作：
  x = logaN；其中，a叫做对数的底数，N叫做真数，x叫做以a为底N的对数
  ```
- 线性阶

  ```javascript
  for (let i = 0; i < n; i += 1) {
    console.log('巴拉巴拉');
  }
  // 这段代码，for循环里的代码就会执行n遍，因此它消耗的时间是随着n的变化而变化的，因此这类代码都可以用O(n)来表示它的时间复杂度
  ```
- 线性对数阶

  ```javascript
  for (let i = 0; i < n; i += 1) {
    let j = 1;
    while (j < n) {
      j = j * 2;
    }
  }
  // 线性对数阶就是将时间复杂度为对数阶的代码循环，即是线性对数阶
  ```
- 平方阶

  ```javascript
  for (let i = 0; i < n; i += 1) {
    for (let j = 0; j < n; j += 1) {
      console.log('巴拉');
    }
  }

  // 即嵌套了两层规模为n的for循环，所以时间复杂度为：O(n*n)，即O(n^2)，如果把其中一个n改为m，那么则是O(m*n)
  ```

#### 平均时间复杂度和最坏时间复杂度

```markdown
1. 平均时间复杂度是指所有有可能的输入实例均以等概率出现的情况下，该算法的运行时间
2. 最坏情况下的时间复杂度称为最坏时间复杂度。一般讨论的时间复杂度也是最坏情况下的时间复杂度。这样做的原因是：最坏情况下的时间复杂度是算法在任何输入实例上运行时间的界限，这就保证了算法的运行时间不会比最坏情况更长
```

### 1. 前缀、中缀、后缀表达式

#### 简介

```markdown
- 四则运算的表达方式，用以四则运算表达式求值，即数学表达式的求值
- 用到的数据结构：栈
```

#### 前缀表达式

```markdown
# 简介
- 又称为波兰表达式
- 前缀表达式的运算符位于操作符之前
- 比如：（3 + 4）* 5 - 6 对应的前缀表达式就是：- * + 3 4 5 6
- 从右至左扫描表达式，遇到数字时，将数字压入堆栈，遇到运算符时，弹出栈顶的两个数，用运算符对它们做相应的计算，并将结果入栈，重复这个过程直到表达式最左端，最后运算得到的值即为表达式的结果

# 例如前缀表达式：- * + 3 4 5 6 的求值步骤如下：
1. 从右至左扫描，将6、5、4、3依次入栈
2. 继续扫描遇到运算符+，因此弹出3和4，计算3+4的值，得7，并将7入栈
3. 接下来遇到运算符*，弹出7和5，计算出7*5的值，得35，并入栈
4. 最后是运算符-，计算出35-6的值，即29，得到最终结果；
```

#### 中缀表达式

```markdown
# 简介
- 中缀表达式就是最常见的运算表达式，如：（3 + 4）* 5 - 6 ；从左至右运算
- 中缀表达式的求值是我们人最熟悉的，但是对计算机来说却不好操作，因为需要去判断扫描到的操作符的优先级；因此，在计算结果时，往往会将中缀表达式转成其它表达式来操作（一般为后缀表达式）
```

#### 后缀表达式

```markdown
# 简介
- 又称为逆波兰表达式
- 与前缀表达式相似，只是运算符位于操作数之后
- 例如：（3 + 4）* 5 - 6 对应的后缀表达式就是：3 4 + 5 * 6 -
- 从左至右扫描表达式，遇到数字时，将数字入栈，遇到运算符时，弹出栈顶的两个数，用运算符对它们做相应的计算，并将结果入栈，重复该过程直到最右端，最后运算得出的值即为表达式的结果

# 示例后缀表达式 3 4 + 5 * 6 - 的计算步骤
1. 从左至右扫描，将3和4入栈
2. 遇到运算符+，弹出4和3，计算3+4，得7，并将7入栈
3. 将5入栈
4. 遇到运算符*，弹出5和7，计算7*5，得35，并将35入栈
5. 将6入栈
6. 最后是运算符-，弹出35和6，计算35-6，得出最终结果：29

# 中缀表达式转后缀表达式
1. 初始化两个栈：运算符栈s1和存储中间结果的栈s2（注：s2只有最后获取结果时弹出所有元素，并且弹出的元素的逆序才是结果，所以可以用队列代替）
2. 从左至右扫描中缀表达式
3. 遇到操作数时，将其压入s2
4. 遇到运算符时，比较其与s1栈顶运算符的优先级：
	1）如果s1为空，或栈顶为左括号，则直接将此运算符入栈
	2）否则，若优先级比栈顶的第一个运算符高（如果顶部第一个是小括号，而第二个是运算符，那么第二个就是栈顶第一个运算符），也将运算符压入s1
	3）否则，将s1栈顶的第一个运算符弹出并压入到s2中，再次重复4，与s1中新的栈顶运算符相比较
5. 遇到括号时：
	1）如果是左括号，则直接压入s1
	2）如果是右括号，则依次弹出s1栈顶的运算符，并压入s2，直到遇到左括号为止，此时将这一对括号丢弃（即将遇到的右括号和s1里遇到的第一个左括号丢弃）
6. 重复步骤2-5，直到表达式的最右边
7. 将s1中剩余的运算符依次弹出并压入s2
8. 依次弹出s2中的元素并输出，结果的逆序即为中缀表达式对应的后缀表达式
```

示例中缀表达式：1 + ( ( 2 + 3 ) * 4 ) - 5 转后缀表达式详细步骤：

| 扫描到的元素 |  s2栈底->栈顶  | s1栈底->栈顶 |          说明          |
| :----------: | :-------------: | :----------: | :--------------------: |
|      1      |        1        |      空      |    数字，直接入栈s2    |
|      +      |        1        |      +      | s1为空，运算符直接入栈 |
|      (      |        1        |     + (     |   左括号，直接入栈s1   |
|      (      |        1        |    + ( (    |   左括号，直接入栈s1   |
|      2      |       1 2       |    + ( (    |    数字，直接入栈s2    |
|      +      |       1 2       |   + ( ( +   |      符合条件4.1      |
|      3      |      1 2 3      |   + ( ( +   |    数字，直接入栈s2    |
|      )      |     1 2 3 +     |     + (     |      符合条件5.2      |
|      *      |     1 2 3 +     |    + ( *    |      符合条件4.3      |
|      4      |    1 2 3 + 4    |    + ( *    |    数字，直接入栈s2    |
|      )      |   1 2 3 + 4 *   |      +      |      符合条件5.2      |
|      -      |  1 2 3 + 4 * +  |      -      |      符合条件4.3      |
|      5      | 1 2 3 + 4 * + 5 |      -      |    数字，直接入栈s2    |

最后依次执行步骤7、8，得出最终结果：1 2 3 + 4 * + 5 -

### 2. 递归

```markdown
# 简介
- 递归就是方法自己调用自己，每次传入不同的参数，i并且有停止递归的条件；递归有助于编程者解决复杂的问题，同时可以让代码变的简洁
- 用到的底层数据结构：栈
```

代码示例，阶乘：

```javascript
function factorial(num) {
	if (n === 1) {
    return 1;
  } else {
    return factorial(n - 1) * n;
  }
}
```

### 3. 回溯

```markdown
# 简介
- 回溯算法实际上是一个类似枚举的搜索尝试过程，主要是在搜索尝试过程中寻找问题的解，当发现已不满足求解条件时，就“回溯”返回，尝试别的路径，没找到一个正确解，就将该解加入到解集中；

# 与递归的区别
- 递归是一种算法结构，递归会出现在子程序中，形式上表现为直接或间接的自己调用自己；
- 回溯是一种算法思想，是用递归实现的。过程类似于穷举法，且有“剪枝”功能，即自我判断过程；

# 案例：八皇后
- 案例介绍：八皇后问题是一个古老而著名的问题，是回溯算法的经典案例。在8 X 8格的国际象棋上摆放八个皇后，使其不能互相攻击，即：任意两个皇后都不能处于同一行、同一列或同一斜线上；问有多少种摆法

# 案例思路分析
1. 第一个皇后先放第一行第一列
2. 第二个皇后放在第二行第一列、判断是否OK，如果不OK，继续放在第二列、第三列、直到找到OK的位置
3. 继续第三个皇后，还是第一列、第二列...直到第八个皇后也能放到一个OK的位置，此时找到了一个正确解
4. 当得到一个正确解后，在栈回退到上一个栈时，就会开始回溯，即将第一个皇后放到第一列的所有正确解，全部得到
5. 然后回头继续第一个皇后放第二列，后面继续循环执行步骤1、2、3
说明：理论上应该创建一个二维数组来表示棋盘，但是实际上可以通过算法，用一个一维数组即可解决问题
```

代码实现：

```javascript
// 共有多少个皇后
  const max = 8;
  /**
   * 数组arr，用于存放皇后放置的结果
   * 比如：[0, 4, 7, 5, 2, 6, 1, 3]
 * 数组里每一个元素代表一个皇后，下标代表行，值代表列
   */
const arr = new Array(max);

  // 记录所有的方案总数
  let count = 0;
  
  // 用于放置第n个皇后
  function check(n) {
    if (n === max) {
      // 递归退出条件，n === max时表示将要放置第9个皇后，此时8个皇后已经放好，即拿到了一种方案
      console.log(arr.join(' '));
      count++;
      return;
    }
  
    // 依次放入皇后并判断是否冲突 - 回溯
    for (let i = 0; i < max; i += 1) {
      // 先把当前这个皇后放在该行的第 1 列
      arr[n] = i;
      if (isJudge(n)) {
        // 不冲突，继续放第n + 1个皇后
        check(n + 1);
      }
      // 如果冲突，则进入下一波循环，将这个皇后放在该行的第 2 列；......
    }
  }
  
  // 查看当放置第n个皇后，就去检测该皇后是否和前面已经放置的皇后冲突
  const isJudge = (n) => {
    for (let i = 0; i < n; i += 1) {
      /**
       * arr[i] === arr[n] 同一列
       * Math.abs(n - i) === Math.abs(arr[n] - arr[i]) 同一斜线
       * 同一行无需判断，因为n在递增
       */
      if (arr[i] === arr[n] || Math.abs(n - i) === Math.abs(arr[n] - arr[i])) {
        return false;
      }
    }
    return true;
  }
  
  
  // 测试
  check(0);
```

### 4. 排序算法

```markdown
# 分类
- 内部排序：指将需要处理的所有数据都加载到内部存储器中进行排序
1. 插入排序：直接插入排序、希尔排序
2. 选择排序：简单选择排序、堆排序
3. 交换排序：冒泡排序、快速排序
4. 归并排序
5. 基数排序
- 外部排序：数据量过大，无法全部加载到内存中，需要借助外部存储进行排序时间

- 排序算法的时间复杂度和空间复杂度图示：image/排序算法时间复杂度.png

# 常见术语
- 稳定：如果a原本在b前面，而a=b，排序之后a仍然在b的前面
- 不稳定：如果a原本在b前面，而a=b，排序之后a可能会出现在b的后面
- 内排序：所有排序操作都在内存中完成
- 外排序：由于数据太大，因此把数据放在磁盘中，而排序通过磁盘和内存的数据传输才能完成
- 时间复杂度：一个算法执行所耗费的时间
- 空间复杂度：运行完一个程序所需内存的大小
```

#### 1. 冒泡排序

```markdown
# 稳定性
- 稳定
```

代码：

```javascript
const arr = [4, 3, 6, 2, 77, 44, 99, 1];
const len = arr.length - 1;
let temp = 0;
for (let j = 0; j < len; j += 1) {
  for (let i = 0; i < len - j; i += 1) {
    if (arr[i] > arr[i+1]) {
      temp = arr[i+1];
      arr[i+1] = arr[i];
      arr[i] = temp;
    }
  }
}
// 时间复杂度：O(n^2)
// 事后统计法对八万条数据排序，本机电脑用了大约14s左右
```

#### 2. 选择排序

```markdown
# 算法思想
第一次从arr[0]~arr[len - 1]中选取最小值，与arr[0]交换，第二次从arr[1]~arr[len - 1]中选取最小值，与arr[1]交换，......。总共通过len-1次，得到一个从小到大的有序序列

# 稳定性
- 不稳定

- 事后统计法对八万条数据排序，本机电脑用了3s
```

代码：

```javascript
const arr = [4, 3, 6, 2, 77, 44, 99, 1];
const len = arr.length - 1;
for (let j = 0; j < len; j += 1) {
  let min = arr[j];
  let minIndex = j;
  for (let i = j+1; i <= len; i += 1) {
    if (arr[i] < min) {
      min = arr[i];
      minIndex = i;
    }
  }
  arr[minIndex] = arr[j];
  arr[j] = min;
}
```

#### 3. 插入排序

```markdown
# 算法思想
把n个待排序的元素看成为一个有序表和一个无序表，开始时有序表中只包含一个元素，无序表中包含有n-1个元素，排序过程中每次从无序表中取出第一个元素，把它的排序码依次与有序表元素的排序码进行比较，将它插入到有序表中的适当位置，使之成为新的有序表

# 稳定性
- 稳定

- 事后统计法对八万条数据排序，本机电脑用了2s
```

代码：

```javascript
for (let i = 1; i < arr.length; i += 1) {
  let insertVal = arr[i];
  let insertIndex = i - 1;
  while (insertIndex >= 0 && insertVal < arr[insertIndex]) {
    arr[insertIndex + 1] = arr[insertIndex];
    insertIndex--;
  }
  arr[insertIndex + 1] = insertVal;
}
```

#### 4. 希尔排序

```markdown
# 介绍
- 也是一种插入排序，它是简单插入排序经过改进之后的一个更高效版本，也称为缩小增量排序
- 希尔排序是基于插入排序的以下两点性质而提出改进方法的
	1. 插入排序在对几乎已经排好序的数据操作时，效率高，既可以达到线性排序的效率
	2. 但插入排序一般来说是低效的，因为插入排序每次只能将数据移动一位

# 算法思想
- 把数据按下标的一定增量进行分组，对每组使用直接插入排序算法排序，随着增量逐渐减少，每组的数据越来越多，当增量减至1时，所有数据正好被分成一组，算法便终止；
- 先取一个小于n的整数d1作为第一个增量，把所有数据进行分组，所有距离为d1的倍数的数据作为一组数据，先在各组内进行直接插入排序，然后取第二个增量d2，重复操作，直到增量减至1；
- 实质上是一个分组插入方法
- 通常初次取数据的一般作为首次增量，以后每次减半并向下取整，直至增量为1；

# 理解
- 例如一组数据：[8, 9, 1, 7, 2, 3, 5, 4, 6, 0]，以从小到大排序为例

- 经过分组排序后的数据还原为原数据的方法为：第一次取每组的第一个数据，顺序摆放，第二次取每组数据的第二个数据，继续顺序摆放在后面...，直到取完为止

- 第一次分组增量为：10/2=5，按距离为5进行分组
- 第一次分组为：[[8, 3], [9, 5], [1, 4], [7, 6], [2, 0]]
- 各组经过直接插入排序后的结果为：[[3, 8], [5, 9], [1, 4], [6, 7], [0, 2]]
- 还原数据，故第一次经过分组排序后的结果为：[3, 5, 1, 6, 0, 8, 9, 4, 7, 2]

- 第二次分组增量为：5/2=2，按距离为2进行分组
- 第二次分组为：[[3, 1, 0, 9, 7], [5, 6, 8, 4, 2]]
- 各组经过直接插入排序后的结果为：[[0, 1, 3, 7, 9], [2, 4, 5, 6, 8]]
- 还原数据，故第二次经过分组排序后的结果为：[0, 2, 1, 4, 3, 5, 7, 6, 9, 8]

- 第三次分组增量为：2/2=1，此时所有数据作为一组
- 对所有数据进行最后一次直接插入排序
- 得到最终结果：[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

# 稳定性
- 不稳定

- 事后统计法对八万条数据排序，本机电脑用了不到1s，甚至对八百万条数据排序，仅用了4s
```

代码：

```javascript
const fn = val => Math.floor(val / 2);
for (let gap = fn(arr.length); gap > 0; gap = fn(gap)) {
  for (let i = gap; i < arr.length; i++) {
    let j = i;
    let temp = arr[j];
    if (arr[j] < arr[j - gap]) {
      while (j - gap >= 0 && temp < arr[j - gap]) {
        arr[j] = arr[j - gap];
        j -= gap;
      }
      arr[j] = temp;
    }
  }
}
```

#### 5. 快速排序

```markdown
# 简介
- 是对冒泡排序的一种改进

# 算法思想
- 通过一趟排序将要排序的数据分割成独立的两部分；其中一部分的所有数据都比另外一部分的所有数据都要小，然后按此方法对两部分分别再进行重复操作，整个排序过程可以递归进行，以此达到整个数据变成有序序列

# 排序流程
1. 首先设定一个分界值，通过该分界值将数据分成左右两部分
2. 将大于或等于分界值的数据集中到数组右边，小于分界值的数据集中到数组左边。此时，左右不分中各元素都小于或等于分界值，而右边部分中各元素都大于或等于分界值
3. 然后，左边和右边的数据可以独立排序，对于左侧的数组数据，又可以取一个分界值，将该部分数据分成左右两部分，同样在左边放较小值，右边放较大值。右侧同理；
4. 重复上述过程，可以看出，这是一个递归定义，通过递归将左侧排好序，再递归排好右侧，当左右两侧各部分数据排序完成后，整个数组排序就完成了。

- 事后统计法对八万条数据排序，本机电脑用了不到1s，甚至对八百万条数据排序，仅用了2s
```

代码：

```javascript
function quickSort(arr, left, right) {
  let l = left; // 左下标
  let r = right; // 右下标
  let pivotIndex = Math.floor((r + l) / 2);
  let pivot = arr[pivotIndex]// 中轴值
  let temp = 0; // i用于交换的临时变量
  while (l < r) {
    // 将比pivot小的放到左侧，大的放到右侧
    while (arr[l] < pivot) {
      l += 1;
    }

    while (arr[r] > pivot) {
      r -= 1;
    }

    if (l >= r) break;
    // 交换
    temp = arr[l];
    arr[l] = arr[r];
    arr[r] = temp;
    if (arr[l] === pivot) r -= 1;
    if (arr[r] === pivot) l += 1;
  }

  if (l === r) {
    l += 1;
    r -= 1;
  }

  if (left < r) quickSort(arr, left, r);
  if (right > l) quickSort(arr, l, right);
}

quickSort(arr, 0, arr.length - 1);
```

#### 6. 归并排序

```markdown
# 简介
- 归并排序是利用归并的思想实现的排序方法，该算法采用经典的分治策略（分治法将问题分成一些小的问题然后求解，而治的阶段则将分的阶段得到的答案“修补”在一起，即分而治之）。

# 图示
- image/归并排序图示.png

- 事后统计法对八百万条数据排序，仅用了2s
```

代码

```javascript
function mergeSort(arr, left, right, temp) {
  if (left < right) {
    let mid = Math.floor((left + right) / 2);
    // 向左递归进行分解
    mergeSort(arr, left, mid, temp);
    // 向右递归进行分解
    mergeSort(arr, mid + 1, right, temp);
    // 合并
    merge(arr, left, mid, right, temp);
  }
}

/**
 * 工具fn，用于合并
 * arr 排序的原始数组
 * left 左侧有序序列的初始索引
 * mid 中间索引
 * right 右边索引
 * temp 做中转的数组
 */
function merge(arr, left, mid, right, temp) {
  let i = left; // 左边有序序列的初始索引
  let j = mid + 1; // 右边有序序列的初始索引
  let t = 0; // 指向当前要向temp放入的位置

  while (i <= mid && j <= right) {
    if (arr[i] <= arr[j]) {
      temp[t] = arr[i];
      t += 1;
      i += 1;
    } else {
      temp[t] = arr[j];
      t += 1;
      j += 1;
    }
  }

  while (i <= mid) {
    // 左边有序序列还有剩余数据，全部填充到temp
    temp[t] = arr[i];
    t += 1;
    i += 1;
  }

  while (j <= right) {
    // 右边有序序列还有剩余数据，全部填充到temp
    temp[t] = arr[j];
    t += 1;
    j += 1;
  }

  // 将temp数组拷贝到原始数组arr
  t = 0;
  let tempLeft = left;
  while (tempLeft <= right) {
    arr[tempLeft] = temp[t];
    t += 1;
    tempLeft += 1;
  }
}

mergeSort(arr, 0, arr.length - 1, []);
```

#### 7. 基数排序

```markdown
# 原理
- 将所有待比较数值（正整数）统一为同样的数位长度，数位较短的前面补0，然后，从最低位开始，依次进行排序，直到最高位排序完成后，数列就变成了一个有序数列。

# 排序说明
1. 初始化一个二维数组，数组内存放十个桶（数组）
2. 依次取出各位数，比如第一个数值为42，各位数为2，那么就将42这个数放在下标为2的桶；所有数据都放在桶内后，再依次取出赋值给原数组
3. 同理，依次取出十位数，比如数值42，十位数位4，则将42这个数放在下标为4的桶；
4. 直到最高位按同理操作完成后，即可得到一个有序数列

- 适用于正整数排序
- 事后统计法对八百万条数据排序，仅用了2s
```

代码：

```javascript
// 拿到最大位的数字
let maxVal = arr[0];
for (let i = 0; i < arr.length; i += 1) {
  if (arr[i] > maxVal) {
    maxVal = arr[i];
  }
}
// 最大位
const maxLen = Math.floor(maxVal).toString().length;
// 记录每个桶存放的数据个数
const counts = new Array(10).fill(0);
// 桶
let bucket = [[], [], [], [], [], [], [], [], [], []];

for (let k = 0, n = 1; k < maxLen; k += 1, n *= 10) {
  // 遍历放在桶里
  for (let i = 0; i < arr.length; i += 1) {
    const val = Math.floor((arr[i] / n) % 10);
    bucket[val][counts[val]] = arr[i];
    counts[val]++;
  }

  let index = 0;
  // 从桶里取出赋值给原数组
  for (let j = 0; j < bucket.length; j += 1) {
    if (counts[j] !== 0) {
      for (let i = 0; i < counts[j]; i += 1) {
        arr[index++] = bucket[j][i];
      }
    }
    counts[j] = 0;
  }
}
```

#### 8. 堆排序

```markdown
# 介绍
> 堆排序是利用堆这种数据结构而设计的一种排序算法，堆排序是一种选择排序，它的最坏、最好、平均时间复杂度均为O(nlogn)
> 不稳定排序
> 一般升序采用大顶堆，降序采用小顶堆

# 堆排序基本步骤
1. 将待排序序列构造成一个堆，根绝升序降序需求选择大顶堆或小顶堆
2. 此时，整个序列的最大值就是堆顶的根结点
3. 将其与末尾元素进行交换，此时末尾元素就是最大值
4. 再将剩余的n-1个元素重新构造成一个堆，这样会得到n个元素的次小值。如此反复执行，就能得到一个有序序列。
调整时，从左至右，从下至上进行调整，按照这个顺序调整的第一个非叶子结点在数组中的索引为：arr.length/2 - 1;
```

代码：

```javascript
function heapSort(arr) {
  let temp = 0;
  // 实现堆排序步骤1
  for (let i = Math.floor(arr.length / 2) - 1; i >= 0; i--) {
    // 如果有两个非叶子结点，那么处理两次即可完成堆的构建；（非叶子结点的个数为第一个非叶子结点在数组中的索引值+1，即数组中arr.length/2-1以及前面的值在二叉树中都属于非叶子结点）
    adjustHeap(arr, i, arr.length);
  }
  // 实现堆排序步骤2、3、4
  for (let i = arr.length - 1; i > 0; i--) {
    temp = arr[i];
    arr[i] = arr[0];
    arr[0] = temp;
    adjustHeap(arr, 0, i); 
  }
}

/**
 * 完成将 i 对应的非叶子结点的子树调整成大顶堆
 * @param arr 待调整的数组
 * @param i 非叶子结点在数组中的索引
 * @param length 当前调整的元素个数，该值在逐渐减少
 */
function adjustHeap(arr, i, length) {
  // 取出值，存到临时变量
  let temp = arr[i];
  // 开始调整
  for (let k = i * 2 + 1; k < length; k = k * 2 + 1) {
    // k是i结点的左子结点
    if (k + 1 < length && arr[k] < arr[k+1]) {
      // 如果左子结点小于右子结点，就让k指向右子结点
      k += 1;
    }

    if (arr[k] > temp) {
      arr[i] = arr[k];
      i = k;
    } else {
      break; 
    }
  }

  // 当for循环结束后，已经将以i为父结点的子树的最大值放在了i的这个位置
  arr[i] = temp;
}

// 测试
const arr = [4, 6, 8, 5, 9];
heapSort(arr);
console.log(arr);
```

#### 9. 计数排序、堆排序

- 与基数排序思想相似

### 5. 查找算法

#### 1. 线性查找

```markdown
- 线性查找算法，又名BFPRT，对有序序列或无序序列逐一排查，寻找符合条件的值
- 通常一个for循环来逐一排查即可实现线性查找
```

#### 2. 二分查找

```markdown
# 介绍
- 二分查找需要线性表满足顺序存储结构，并且表中元素按关键字有序排列

# 示例
- 对有序数组：[1, 8, 10, 89, 1000, 1234]，进行二分查找，如果存在某个数值，则返回下标
```

递归版本代码实现：

```javascript
/**
  * @param arr 由小到大排序的原始数组
  * @param findVal 查找的值
  * @param left 左边索引
  * @param right 右边索引
  * @return 找到返回下标，没找到返回-1
  */
function binarySearch(arr, findVal, left, right) {
  if (left >= right) return -1;

  const mid = Math.floor((left + right) / 2);
  if (arr[mid] < findVal) {
    return binarySearch(arr, findVal, mid + 1, right);
  } else if (arr[mid] > findVal) {
    return binarySearch(arr, findVal, left, mid - 1);
  } else {
    return mid;
  }
}
```

非递归版本代码实现：

```javascript
/**
 * 二分查找，非递归版
 * @param {*} arr 升序排列的数组
 * @param {*} target 查找目标
 */
function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;
  while (left <= right) {
    const mid = Math.floor((left + right) / 2);
    if (arr[mid] === target) {
      return mid;
    } else if (arr[mid] > target) {
      right = mid - 1;
    } else {
      left = mid + 1;
    }
  }

  return -1;
}

// 测试
const arr = [1, 8, 10, 89, 1000, 1234];
console.log(binarySearch(arr, 1000));
```

#### 3. 插值查找

```markdown
# 介绍
- 插值查找算法类似于二分查找，不同的是插值查找每次从自适应mid处开始查找，即相对于二分查找，对于mid会有一个优化
- 二分查找中mid的计算公式：const mid = (left + right) / 2;
- 插值查找中mid的计算公式：const mid = left + (right - left) * (findVal - arr[left]) / (arr[right] - arr[left])

# 比较二分
- 对于数据量较大，数值分布比较均匀的查找表来说，采用插值速度较快
- 数值分布不均匀的情况下，不相上下，不均匀指相邻数值之间的差值比较大
```

递归版本代码实现：

```javascript
// 假设arr为从小到大排序的有序序列
function insertValSearch(arr, findVal, left, right) {
  if (arr[mid] >= findVal || arr[0] > findVal || arr[arr.length-1] < findVal) {
    return -1;
  }

  let mid = left + (right - left) * (findVal - arr[left]) / (arr[right] - arr[left])
  mid = Math.floor(mid);
  if (arr[mid] < findVal) {
    return binarySearch(arr, findVal, mid + 1, right);
  } else if (arr[mid] > findVal) {
    return binarySearch(arr, findVal, left, mid - 1);
  } else {
    return mid;
  }
}
```

#### 4. 斐波那契（黄金分割）

```markdown
# 介绍
- 黄金分割点值把一条线段分割成两部分，使其中一部分与全长之比等于另一部分与这部分之比。取其前三位数字的近似值是0.618.由于按此比例设计的造型十分美丽，因此成为黄金分割，也成为中外比。这是一个神奇的数字，会带来意想不到的效果。然而有人利用这个黄金分割的特点，设计了斐波那契查找算法。
- 斐波那契数列：[1, 1, 2, 3, 5, 8, 13, 21, 34, 55]，发现两个相邻数的比例，无限接近黄金分割值0.618，并且数列中的某个数值等于前两个数值之和

# 算法原理
- 查找原理与前两种相似，仅仅是改变了中间结点mid的位置，mid不再是中间或插值得到，而是位于黄金分割点附近，即：mid = low + F(k - 1) - 1;

# 公式理解
- low即为最左边索引，F为斐波那契数列，k为数列的第几个元素
- 所谓斐波那契数列：F(k) = F(k - 1) + F(k - 2)，即数列中的某个数值等于前两个数值之和
- 可以得到：F(k)-1 = (F(k-1)-1) + (F(k-2)-1) + 1
- 该式说明：只要顺序表的长度为F(k) - 1，则可以将该表分成长度为F(k-1)-1和F(k-2)-1的两段；从而中间位置为：mid = low + F(k - 1) - 1；即这两段满足黄金分割比例，而mid即为黄金分割点
- 类似的，每一子段也可以用相同的方式分割
- 但顺序表长度n不一定刚好等于F(k) - 1，所以需要将原来的顺序表长度n增加至F(k) - 1，这里的k值只要能使得F(k) - 1恰好大于或等于n即可，顺序表增长后，新增的位置的值都补充为原顺序表最后一个值即可；
while (n > F(k) - 1) k++; // k初始为0

# 示例
- 请对一个有序数组进行斐波那契查找，[1, 8, 10, 89, 1000, 1234]，输入一个数看看该数组是否存在
```

代码：

```javascript
// 获取一个斐波那契数列
function fbnqArr(maxSize) {
  const arr = [1, 1];
  for (let i = 2; i < maxSize; i += 1) {
    arr[i] = f[i - 1] + f[i - 2];
  }
  
  return arr;
}

// 斐波那契查找算法
function fbnqSearch(arr, target) {
  const low = 0;
  const high = arr.length - 1;
  // 满足黄金分割点的裴波那契公式里的k值，先假设为0
  let k = 0;
  let mid = 0;
  // 获取一个长度为20的斐波那契数列，长度要大于high
  const fArr = fbnqArr(high + 1);
  // 获取k值
  while (high > fArr[k] - 1) k += 1;
  // 此时已拿到k值，但fArr(k)的值可能大于high，因此要创建一个新数组，拷贝arr，并将不足的部分用原数组的最后一个数值补充
  const temp = [...arr];
  for (let i = high + 1; i < fArr[k]; i += 1) {
    temp[i] = arr[high];
  }
  // 通过while循环找到目标
  while (low <= high) {
    mid = low + fArr[k - 1] - 1;
    if (target < temp[mid]) {
      // 继续向左侧查找
      high = mid - 1;
      k -= 1;
    } else if (target > temp[mid]) {
      // 继续向右侧查找
      low = mid + 1;
      k -= 2;
    } else {
      return mid <= high ? mid : high;
    }
  }
  
  return -1;
}
```

### 6. 赫夫曼编码

```markdown
# 介绍
1. 赫夫曼编码也翻译为哈夫曼编码，又称霍夫曼编码，是一种编码方式，属于一种程序算法。
2. 赫夫曼编码是哈弗曼树在电讯通信中的经典应用之一。
3. 赫夫曼编码广泛的应用于数据文件压缩。其压缩率通常在 20% ~ 90% 之间。

# 示例数据
字符串："i like you"

# 前缀编码
字符的编码都不能是其他字符编码的前缀，符合此要求的编码叫做前缀编码，编码方式如果不符合前缀编码要求，那么在解码时很可能会拿到错误的数据

# 未使用赫夫曼编码进行压缩的数据通讯处理
1. 定长编码，即原原本本使用源数据转为二进制进行通讯
2. 变长编码，统计字符出现的个数，
	如：”i“出现了2次，” “出现了2次，”l”出现了1次，“k”出现了1次，“e”出现了1次，“y”出现了1次，“o”出现了1次，“u”出现了1次。
	那么我们让二进制数：0代表i，1代表空格，10代表l，11代表k，100代表e，101代表y，110代表o，111代表u；
	至此，对于字符串“i like you"的变长编码后的数据为：01100111001101110111，该数据即可作为这个字符串的二进制进行通讯，相对于源数据的二进制会有所缩小；
	但这种方式是不符合前缀编码的，比如在解码时遇到1，不能判断其是代表空格，还是字符k或l或e等的前缀

# 赫夫曼编码
是通讯数据处理的第3种方式，也是最佳方式。
1. 根据传输的字符串统计各个字符的个数
2. 按照字符出现的次数构建一颗赫夫曼树，次数作为权值；这棵赫夫曼树的特点是所有有数据（字符或字符的ASCII值）的结点都是叶子节点
3. 构建出来的赫夫曼树，规定每一条向左的路径都代表一个0，每一条向右的路径都代表一个1
4. 那么，每个结点的路径（从根结点出发到达该结点的路线）所经过的子路径代表值连起来，就作为该结点所代表的符号的二进制值；比如字符”a“在这颗赫夫曼树上的”二进制值“为100，那么字符串”aaa“编码后的二进制数据为”100100100“；也可以理解为这棵赫夫曼树就是赫夫曼编码的”字典“，即拿到了赫夫曼树就意味着拿到了这个数据的赫夫曼编码，拿到赫夫曼编码后就可以对数据进行编码了（就是使用树上的二进制值来替换字符串里的字符）。
5. 拿到赫夫曼编码后的二进制数据后，需要将其转为8位为一个数据的数组
5. 这种方式类似变长编码，并且符合前缀编码要求
```

代码：

```javascript
const str = 'i like like like java do you like a java';

class Node {
  data = null; // 存放数据（字符的ASCII值）
  weight = null; // 存放权值（字符重复的次数）
  left = null;
  right = null;

  constructor(data, weight) {
    this.data = data;
    this.weight = weight;
  }
}

/**
 *  获取用于构建赫夫曼树的Node数组
 * @param str 待编码的源数据字符串
 * @returns 返回根据这个字符串创建的一个Node数组
 */
function getNodeList(str) {
  // 统计字符在字符串中出现的次数
  const charNumObj = str
    .split('')
    .reduce((a, b) => (a[b]++ || (a[b] = 1), a), {});
  // 根据charNumObj数据创建Node对象，并存入nodeList中
  const nodeList = [];
  const keys = Object.keys(charNumObj);
  Object.values(charNumObj).forEach((item, index) => {
    const node = new Node(keys[index], item);
    nodeList.push(node);
  });
  return nodeList;
}

/**
 * 构建赫夫曼树
 * @param nodeList 传入根据源数据字符串拿到的Node数组
 * @returns 返回赫夫曼树
 */
function createHuffmanTree(nodeList) {
  const list = [...nodeList];
  list.sort((a, b) => a.weight - b.weight);
  while (list.length > 1) {
    const leftNode = list.splice(0, 1)[0];
    const rightNode = list.splice(0, 1)[0];
    const parentNode = new Node(null, leftNode.weight + rightNode.weight);
    parentNode.left = leftNode;
    parentNode.right = rightNode;
    list.push(parentNode);
    list.sort((a, b) => a.weight - b.weight);
  }
  return list[0];
}

/**
 * 根据赫夫曼树获取一个赫夫曼编码表对象
 * @param node 当前处理的节点，初始传入根结点
 * @param code 用于保存字符的赫夫曼编码值，初始传入空字符串
 * @param huffmanTableObj 赫夫曼编码表对象，初始传入空对象
 * @param value 标识左路径(0)还是右路径(1)
 */
function getHuffmanTable(node, code = '', huffmanTableObj = {}, value = '') {
  code += value;
  if (node !== null) {
    if (node.data === null) {
      getHuffmanTable(node.left, code, huffmanTableObj, '0');
      getHuffmanTable(node.right, code, huffmanTableObj, '1');
    } else {
      huffmanTableObj[node.data] = code;
    }
  }
}

/**
 * 根据赫夫曼编码表对数据进行编码
 * @param huffmanTable 赫夫曼编码表
 * @param data 源数据 
 * @return 返回编码后的数据
 */
function encodeByHuffmanTable(huffmanTable, data) {
  const arr = data.split('');
  arr.forEach((item, index) => {
    arr[index] = huffmanTable[item];
  });
  return arr.join('');
}

// 根据数据str获取其Node数组
const nodeList = getNodeList(str);
// 根据拿到的nodeList创建一棵赫夫曼树
const huffmanTree = createHuffmanTree(nodeList);
// 赫夫曼编码表对象
const huffmanTableObj = {};
// 根绝赫夫曼树初始化赫夫曼编码表对象
getHuffmanTable(huffmanTree, '', huffmanTableObj);
// 对数据进行编码并拿到结果
const result = encodeByHuffmanTable(huffmanTableObj, str);
console.log(result);

// （需要计算机组成原理二进制相关的知识）拿到编码后的数据，需要将其转为byte数组；即每8位作为一个数据并转为byte存入数组，例如：10101000，推导为byte的过程为：10101000(补码) => 第一位为符号位不变，10101000 - 1 => 10100111(反码) => 反码取反拿到原码，即11011000；=> 最后该二进制转为十进制结果为 -88。拿到这个数组后，就拿这个数组进行通讯

```

### 7. 分治算法

```markdown
# 介绍
分而治之，就是把一个复杂的问题分成两个或更多的相同或相似的子问题，再把子问题分成更小的子问题...直到最后子问题可以简单的直接求解。原问题的解即子问题的解的合并。是很多高效算法的基础，如快速排序、归并排序、二分查找等

# 基本步骤
分治法在每一层递归上都有三个步骤：
1. 分解：将原问题分解成若干个规模较小，相互独立，与原问题形式相同的子问题
2. 解决：若规模较小的子问题容易被解决则直接解决，否则递归解决各个子问题
3. 合并：将各个子问题的解合并为原问题的解

# 分支算法案例 - 汉诺塔
汉诺塔问题是源于印度一个古老传说的益智玩具。大梵天创造世界的时候做了三根金刚石柱子，在一根柱子从上往下按照从小到大的大小顺序摞着64片黄金圆盘，大梵天命令婆罗门把圆盘从下面开始按照大小顺序重新摆放在另一根柱子上。并且规定，在小圆盘上不能放大圆盘，在三根柱子之间一次只能移动一次圆盘。
```

汉诺塔案例代码：

```javascript
/**
 * 分治算法解决汉诺塔问题
 * @param {number} num 圆盘数量
 * @param {string} a 第一个金刚石柱子名称
 * @param {string} b 第二个金刚石柱子名称
 * @param {string} c 第三个金刚石柱子名称
 */
function hanoiTower(num, a, b, c) {
  if (num === 1) {
    // 如果只有一个盘，直接放到c盘即可
    console.log(`第1个盘从${a} -> ${c}`);
  } else {
    /**
     * 如果圆盘的数量不小于2，此时可以将问题应用分治算法思想：
     * 1. 分解：即总是看做有两个盘，最下边是一个盘，最上边所有盘整体作为一个盘
     * 2. 解决
     * 3. 将各个子问题的解决结果合并
     * 
     * 那么第 1 步，先把上面所有的盘从a放到b，移动过程中使用到c
     */
    hanoiTower(num - 1, a, c, b);
    console.log(`第${num}个盘从${a} -> ${c}`);
    // 第 2 步，把b上所有的盘从b放到c，移动过程中使用到a
    hanoiTower(num - 1, b, a, c);
  }
}

// 测试
hanoiTower(5, 'A', 'B', 'C');
```

### 8. 动态规划算法
