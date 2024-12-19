# 트리 Tree

계층적 구조를 나타내기 위해 사용되는 자료구조, 각 노드가 자식 노드를 가질 수 있는 형태.
루트(root)라 불리는 하나의 최상위 노드에서 시작하여, 각 노드는 자신보다 한 단계 아래인 노드를 가리킬 수 있음.
비선형 자료구조로, 그래프의 특수한 형태로 볼수 있으며, 계층 구조를 표현하기 적합함

### 트리의 기본 용어
* 루트 노드(Root Node) : 트리의 최상위 노드로, 부모가 업는 유일한 노드임.
* 자식 노드(Child Node) : 특정 노드의 하위에 연결된 노드임.
* 부모 노드(Parent Node) : 자식 노드를 가리키는 상위 노드임.
* 형제 노드(Sibling Node) : 동일한 부모 노드를 공유하는 노드들임.
* 잎(Leaf) 노드 : 자식 노드가 없는 노드로, 트리의 최하위 레벨에 위치함.
* 깊이(Depth) : 트리의 최대 깊이로, 트리의 루트 노드에서 가장 먼 잎 노드까지의 거리임.
* 서브트리(subtree) : 특정 노드를 루트로 하는 트리의 부분 구조임.

### 종류
* 이진트리(Binary Tree) : 각 노드가 최대 두 개의 자식(왼쪽, 오른쪽)을 가질 수 있는 트리임.
>* 포화 이진 트리 : 모든 레벨이 꽉 찬 이진 트리
>* 완전 이진 트리 : 마지막 레벨을 제외한 모든 레벨이 꽉 차 있고, 마직막 레벨의 노드들은 왼쪽부터 순서대로 채워져 있는 트리.

* 이진 탐색 트리(Binary Search Tree, BST) : 왼쪽 자식은 부모보다 작은 값, 오른쪽 자식은 부모보다 큰 값을 가지도록 정렬된 이진 트리
* 균형 트리(Balanced Tree) : 모든 노드의 서브트리가 균형을 이루는 트리. AVL트리와 레드-블랙 트리가 있음.
* 힙(Heap) : 최대 힙과 최소 힙이 있으며, 이진 트리 구조를 가지며 우선순위 큐 구현에 주로 사용됨.
* N-진 트리(N-ary Tree) : 각 노드가 최대 N개의 자식을 가질 수 있는 트리

### 주요 연산
1. 삽입(Insertion) : 트리에 새로운 노드를 추가함.
2. 삭제(Deletion) : 트리에서 특정 노드를 제거함.
3. 탐색(Search) : 트리에서 특정 값을 찾음.
4. 순회(Traversal) : 트리의 모든 노드를 방문하는 과정으로, 대표적인 방법은 다음과 같습니다.


### 트리 순회 방법
트리 순회는 트리의 노드를 특정한 순서대로 방문하는 방식임. 대표적인 방법으로 깊이 우선 순회(DFS) 와 너비 우선 순회(BFS)가 있음.
* 깊이 우선 순회 DFS 
>* 전위 순회(Pre-order) : 현재 노드 -> 왼쪽 서브트리 -> 오른쪽 서브트리
>* 중위 순회(In-order) : 왼쪽 서브트리 -> 현재 노드 -> 오른쪽 서브트리(이진 탐색 트리에서 오름차순으로 출력됨)
>* 후위 순회(Post-order) : 왼쪽 서브트리 -> 오른쪽 서브트리 -> 현재노드

*너비 우선 순회(BFS)
>* 레벨 순서 순회(Level-order Traversal) : 각 레벨의 노드를 왼쪽에서 오른쪽으로 방문


## 구현
```cpp
#include <iostream>
#include <queue>

class Node {
public:
    int data;
    Node* left;
    Node* right;

    Node(int value) : data(value), left(nullptr), right(nullptr) {}
};

class BinaryTree {
public:
    Node* root;

    BinaryTree() : root(nullptr) {}

    // 노드 삽입 (이진 탐색 트리로 가정)
    Node* insert(Node* node, int value) {
        if (node == nullptr) {
            return new Node(value);
        }
        if (value < node->data) {
            node->left = insert(node->left, value);
        } else if (value > node->data) {
            node->right = insert(node->right, value);
        }
        return node;
    }

    // 전위 순회
    void preOrder(Node* node) {
        if (node == nullptr) return;
        std::cout << node->data << " ";
        preOrder(node->left);
        preOrder(node->right);
    }

    // 중위 순회
    void inOrder(Node* node) {
        if (node == nullptr) return;
        inOrder(node->left);
        std::cout << node->data << " ";
        inOrder(node->right);
    }

    // 후위 순회
    void postOrder(Node* node) {
        if (node == nullptr) return;
        postOrder(node->left);
        postOrder(node->right);
        std::cout << node->data << " ";
    }
};

int main() {
    BinaryTree tree;
    tree.root = tree.insert(tree.root, 50);
    tree.insert(tree.root, 30);
    tree.insert(tree.root, 20);
    tree.insert(tree.root, 40);
    tree.insert(tree.root, 70);
    tree.insert(tree.root, 60);
    tree.insert(tree.root, 80);

    std::cout << "Pre-order traversal: ";
    tree.preOrder(tree.root);

    std::cout << "\nIn-order traversal: ";
    tree.inOrder(tree.root);

    std::cout << "\nPost-order traversal: ";
    tree.postOrder(tree.root);

    return 0;
}
```

### 활용
* 파일 시스템 관리 : 파일 디렉토리 구조를 계층적으로 나타냄
* 데이터베이스 인덱스 : B-트리와 같은 트리 구조로 데이터베이스 검색을 최적화 함.
* 우선 순위 큐 : 힙 구조를 사용하여 구현됩니다.
* 그래프 탐색 : 그래프 탐색 시 트리 구조를 사용하여 최단 경로 등을 찾습니다.

### 장점
* 빠른 탐색 : 이진 트리에서는 평균적으로 O(log n) 시간에 데이터 탐색이 가능
* 계층적 구조 표현 : 데이터의 상하 관계를 나타내기에 적합함.

### 단점
* 균형 유지 필요 : 트리의 균형이 깨지면 최악의 경우 O(n) 시간 복잡도로 느려질 수 있음.
* 복잡한 구현 : 삽입, 삭제 등의 연산을 구현할 때 고려해야 할 점이 많음.


# B-Tree & B+Tree
균형잡힌 다진 트리로 데이터 베이스 및 파일 시스템에서 효율적으로 데이터를 저장하고 검색하기 위해 사용됨
B-Tree는 데이터를 정렬된 방식으로 저장하며, 빠른 검색, 삽입, 삭제를 보장함

## B-Tree 특징
1. 균형 유지
    * 루트에서 리프 노드까지의 경로는 항상 같은 길이로 유지
    * 이는 트리가 한쪽으로 치우치지 않도록 보장하여, 검색/삽입/삭제 시 시간 복잡도를 줄임
2. 노드의 키(Key)
    * 각 노드는 여러 키(데이터)를 포함하며, 키는 오름차순으로 정렬됨
    * 노드에는 최대 M - 1개의 키가 있을 수 있음 (M은 차수)
3. 차수(Order)
    * B-Tree의 차수 M은 각 노드가 가질 수 있는 최대 자식 수를 나타냄
    * 노드는 최소 [ M/2 ] - 1 개의 키와 [ M/2 ] 개의 자식을 가져야함
4. 노드의 자식
    * 노드에 있는 키와 자식은 특정 관계를 만족함
    * k1 k2 k3 가 키라면
        * 왼쪽 자식은 k1 보다 작고
        * 가운데 자식 k1 보다 크거나 같고 k2보단 작다
        * 오른쪽 자식은 k3 보다 크다
5. 삽입 / 삭제 시 균형
    * 삽입 또는 삭제 시 트리가 자동으로 균형을 유지하도록 조정함

# 구현
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

class BTreeNode {
public:
    vector<int> keys;
    vector<BTreeNode*> children;
    bool isLeaf;

    BTreeNode(bool isLeaf) : isLeaf(isLeaf) {}

    void traverse() {
        int i;
        for (i = 0; i < keys.size(); i++) {
            if (!isLeaf) {
                children[i]->traverse();
            }
            cout << keys[i] << " ";
        }
        if (!isLeaf) {
            children[i]->traverse();
        }
    }
};

class BTree {
    BTreeNode* root;
    int t;  // 최소 차수
public:
    BTree(int t) : root(nullptr), t(t) {}

    void traverse() {
        if (root) {
            root->traverse();
        }
    }

    void insert(int key) {
        // 간단한 삽입 구현 예제
        if (!root) {
            root = new BTreeNode(true);
            root->keys.push_back(key);
        } else {
            // 루트에 공간이 있는 경우
            root->keys.push_back(key);
            sort(root->keys.begin(), root->keys.end());
        }
    }
};

int main() {
    BTree btree(3); // 최소 차수 3
    btree.insert(10);
    btree.insert(20);
    btree.insert(5);
    btree.insert(6);

    cout << "Traversal of B-Tree: ";
    btree.traverse(); // 5 6 10 20
    return 0;
}

```

## B+Tree
B-Tree의 확장판으로 데이터는 리프 노드에만 저장되며, 내부 노드는 데이터 키만 포함함

### 구성 
1. 리프 노드
    * 데이터 키와 실제 데이터를 저장하며, 순서대로 정렬
    * 리프 노드끼리는 연결 리스트로 연결되어 범위 탐색에 용이함
2. 내부 노드
    * 데이터 키만 저장하여 경로 탐색을 빠르게 함
3. 특징
    * 리프 노드에서만 데이터를 저장하므로 트리의 깊이가 얕음
    * 범위 탐색이 쉽도록 리프노드가 연결 리스트로 연결되어 있습니다.

## 구현
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <queue>
using namespace std;

// Node 구조체 정의
class BPTreeNode {
public:
    vector<int> keys;                // 키 목록
    vector<BPTreeNode*> children;    // 자식 노드 목록
    BPTreeNode* next;                // 리프 노드의 다음 노드 포인터
    bool isLeaf;                     // 리프 노드 여부

    BPTreeNode(bool leaf) : isLeaf(leaf), next(nullptr) {}
};

class BPTree {
private:
    int t;  // 최소 차수
    BPTreeNode* root;

    // 노드 탐색
    BPTreeNode* searchNode(BPTreeNode* node, int key) {
        if (node == nullptr) return nullptr;
        int i = 0;
        while (i < node->keys.size() && key > node->keys[i]) i++;
        if (node->isLeaf) return node;
        return searchNode(node->children[i], key);
    }

    // 리프 노드 삽입
    void insertIntoLeaf(BPTreeNode* leaf, int key) {
        auto it = lower_bound(leaf->keys.begin(), leaf->keys.end(), key);
        leaf->keys.insert(it, key);
    }

    // 노드 분할
    void splitNode(BPTreeNode* parent, BPTreeNode* node, int index) {
        int mid = node->keys.size() / 2;
        BPTreeNode* newNode = new BPTreeNode(node->isLeaf);
        newNode->keys.assign(node->keys.begin() + mid, node->keys.end());
        node->keys.resize(mid);

        if (!node->isLeaf) { // 내부 노드
            newNode->children.assign(node->children.begin() + mid + 1, node->children.end());
            node->children.resize(mid + 1);
        } else { // 리프 노드
            newNode->next = node->next;
            node->next = newNode;
        }

        parent->children.insert(parent->children.begin() + index + 1, newNode);
        parent->keys.insert(parent->keys.begin() + index, newNode->keys[0]);
    }

    // 삽입 재귀 함수
    void insertNonFull(BPTreeNode* node, int key) {
        if (node->isLeaf) {
            insertIntoLeaf(node, key);
        } else {
            int i = node->keys.size() - 1;
            while (i >= 0 && key < node->keys[i]) i--;
            i++;
            if (node->children[i]->keys.size() == 2 * t - 1) {
                splitNode(node, node->children[i], i);
                if (key > node->keys[i]) i++;
            }
            insertNonFull(node->children[i], key);
        }
    }

    // 루트 분할
    void splitRoot() {
        BPTreeNode* newRoot = new BPTreeNode(false);
        BPTreeNode* oldRoot = root;
        int mid = oldRoot->keys.size() / 2;

        BPTreeNode* newNode = new BPTreeNode(oldRoot->isLeaf);
        newNode->keys.assign(oldRoot->keys.begin() + mid, oldRoot->keys.end());
        oldRoot->keys.resize(mid);

        if (!oldRoot->isLeaf) {
            newNode->children.assign(oldRoot->children.begin() + mid + 1, oldRoot->children.end());
            oldRoot->children.resize(mid + 1);
        } else {
            newNode->next = oldRoot->next;
            oldRoot->next = newNode;
        }

        newRoot->keys.push_back(newNode->keys[0]);
        newRoot->children.push_back(oldRoot);
        newRoot->children.push_back(newNode);

        root = newRoot;
    }

public:
    BPTree(int t) : t(t), root(nullptr) {}

    // 삽입
    void insert(int key) {
        if (!root) {
            root = new BPTreeNode(true);
            root->keys.push_back(key);
            return;
        }
        if (root->keys.size() == 2 * t - 1) {
            splitRoot();
        }
        insertNonFull(root, key);
    }

    // 데이터 검색
    bool search(int key) {
        BPTreeNode* node = searchNode(root, key);
        if (!node) return false;
        return find(node->keys.begin(), node->keys.end(), key) != node->keys.end();
    }

    // 리프 노드 출력
    void printLeaves() {
        BPTreeNode* node = root;
        while (node && !node->isLeaf) {
            node = node->children[0];
        }
        while (node) {
            for (int key : node->keys) {
                cout << key << " ";
            }
            node = node->next;
        }
        cout << endl;
    }
};

int main() {
    BPTree bpt(3); // 최소 차수 3
    bpt.insert(10);
    bpt.insert(20);
    bpt.insert(5);
    bpt.insert(6);
    bpt.insert(12);
    bpt.insert(30);
    bpt.insert(7);
    bpt.insert(17);

    cout << "Leaf nodes: ";
    bpt.printLeaves(); // 리프 노드 출력: 5 6 7 10 12 17 20 30

    cout << "Search 12: " << (bpt.search(12) ? "Found" : "Not Found") << endl;
    cout << "Search 15: " << (bpt.search(15) ? "Found" : "Not Found") << endl;

    return 0;
}

```

