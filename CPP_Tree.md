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

