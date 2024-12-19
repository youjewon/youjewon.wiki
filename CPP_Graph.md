# 그래프

객체들(노드 또는 정점) 간의 관계를 나타내는 구조임. 그래프는 정범(Vertex)과 이들을 연결하는 간선(Edge)으로 이루어져 있으며, 다양한 관계나 연결 구조를 표현할 때 사용됨. 예를 들어 소셜 내트워크에서 사람들과 관계를 연결하거나, 지도에서 도시 간의 길을 나타낼 때 그래프가 활용됨.

### 구성 요소
* 정점(Vertex) : 그래프의 기본 요소로, 객체나 위치 등을 나타냄.
* 간선(Edge) : 두 정점을 연결하는 선으로, 정점 간의 관계를 나타냄. 

### 종류
* 무방향 그래프(Undirected Graph) : 간선이 방향성을 가지지 않는 그래프로, 간선의 연결 순서와 관계없이 양방향 연결이 가능함. 
* 방향 그래프(Directed Graph) : 간선이 방향성을 가지는 그래프로, 간선이 연결된 순서에 따라 일방향 관계만 가능하도록 구성.
* 가중치 그래프(Weigthted Graph) : 간선에 가중치가 있는 그래프로, 간선마다 특정한 비용이나 거리, 시간 등 값이 부여됨
* 사이클 그래프(Cyclic Graph) : 그래프에서 시작한 정점으로 되돌아올 수 있는 경로(사이클)가 존재하는 그래프
* 비순환 그래프(DAG, Directed Acyclic Graph) : 방향 그래프 중 사이클이 없는 그래프임.

### 표현 방법
* 인접 행렬(Adjacency Matrix)
>* 그래프를 2차원 배열로 표현
>* 두 정점 간에 간선이 있으면 1 또는 가중치를 기록하고, 없으면 0으로 표현
>* 공간 복잡도는 O(V^2)로 간선이 적은 희소 그래프에서는 비효율적임.

* 인접 리스트(Adjacency List)
>* 그래프를 연결 리스트 또는 벡터의 배열로 표현
>* 각 정점에 대해 해당 정점과 인접한 정점들의 리스트를 저장
>* 공간 복잡도가 O(V+E)로, 간선이 적은 그래프에서 더 효율적

### 순회 방법
그래프에서는 정점과 간선을 따라가면서 각 정점을 방문하는 순회(Traversal)가 가장 중요함

* 너비 우선 탐색(BFS, Breadth-First Search)
>* 시작 정점에서 가까운 정점부터 순차적으로 방문
>* 큐(Queue) 자료구조를 사용해 구현하며, 최단 경로 탐색에 유용함.
>* 방문 순서는 계층적으로 이루어짐.

* 깊이 우선 탐색(DFS, Depth-First Search)
>* 한 정점에서 시작하여 끝까지 탐색한 후, 다른 경로를 탐색함.
>* 스택(Stack) 자료구조를 사용하여 구현하며, 재귀로도 구현가능
>* 경로의 깊이를 우선으로 탐색



### 응용
* 소셜 네트워크 분석 : 사용자 간 친구 관계를 나타낼 때, 그래프를 통해 연결성을 분석함.
* 경로 탐색 : 네비게이션 시스템에서 최단 경로나 최적의 경로를 찾을 때 그래프 알고리즘을 사용함.
* 네트워크 흐름 : 네트워크에서 패킷 흐름, 전송 대역폭을 분석할 때 그래프 활용됨.
* 프로젝트 관리 : 작업 간의 의존 관계를 그래프(DAG)로 표현해 일정 관리에 활용됨.

### 장점 
* 복잡한 관계 표현 가능 : 정점 간의 다양한 관계를 간선으로 표현해 복잡한 구조도 쉽게 관리할 수 있음.
* 경로와 연결성 분석 : 최단 경로, 연결성 등을 분석하기 위한 다양한 알고리즘을 제공.

### 단점
* 공간 복잡도 : 모든 정점을 저장하고 관리해야 하므로 큰 그래프에서는 메모리를 많이 차지할 수 있음.
* 복잡한 구현 : 탐색, 경로 찾기 알고리즘이 복잡해 구현이 까다로움

## 구현
```cpp
#include <iostream>
#include <vector>
#include <unordered_map>
using namespace std;

class Graph {
private:
    unordered_map<int, vector<int>> adjList; // 인접 리스트 표현

public:
    // 간선 추가 (무방향 그래프)
    void addEdge(int u, int v) {
        adjList[u].push_back(v);
        adjList[v].push_back(u); // 방향 그래프의 경우 제거
    }

    // 그래프 출력
    void printGraph() {
        for (const auto& pair : adjList) {
            cout << pair.first << ": ";
            for (int neighbor : pair.second) {
                cout << neighbor << " ";
            }
            cout << endl;
        }
    }

    // DFS 탐색
    void dfs(int start) {
        unordered_map<int, bool> visited;
        dfsHelper(start, visited);
        cout << endl;
    }

private:
    void dfsHelper(int node, unordered_map<int, bool>& visited) {
        if (visited[node]) return;
        visited[node] = true;
        cout << node << " ";

        for (int neighbor : adjList[node]) {
            if (!visited[neighbor]) {
                dfsHelper(neighbor, visited);
            }
        }
    }
};

int main() {
    Graph g;
    g.addEdge(1, 2);
    g.addEdge(1, 3);
    g.addEdge(2, 4);
    g.addEdge(3, 4);
    g.addEdge(4, 5);

    cout << "Graph Representation:" << endl;
    g.printGraph();

    cout << "\nDFS from node 1: ";
    g.dfs(1);

    return 0;
}

```