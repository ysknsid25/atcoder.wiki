進めるだけ進み行き詰まったら一歩戻る戦略。以下のようなイメージ。

![image](https://github.com/user-attachments/assets/78cdff0f-5f30-4a19-acb1-daa76b3a6920)

底までいったので一歩戻って底まで行く。

![image](https://github.com/user-attachments/assets/19a2c36c-e112-4176-ad5c-6b4355e03c30)

あとは例題と実装を見るのが早い。

# 例題: ABC126 D

[D - Even Relation](https://atcoder.jp/contests/abc126/tasks/abc126_d)

頂点から始めて下にあるものが奇数なら色を変える。そうして全ての頂点を塗っていけば良い。シンプルにDFSが使えるパターン。僕は以下のように実装した。

```python
n=int(input())
con=[[] for i in range(n)]
v=set()
for i in range(n-1):
  fr,to,w=map(int,input().split())
  fr-=1
  to-=1
  con[fr].append([to,w])
  con[to].append([fr,w])
  v.add(fr)
  v.add(to)
seen=[-1 for i in range(len(list(v)))]

def dfs(seen,g,v,c):
    seen[v]=c
    for to,w in g[v]:
        if seen[to]!=-1:
            continue
        if w%2==1:
          c=1-c
        #! [再帰](https://d.hatena.ne.jp/keyword/%BA%C6%B5%A2)的に探索
        dfs(seen,g,to,c)
    return seen

seen=dfs(seen,con,0,0)
for c in seen:
  print(c)
```

DFSは再帰によって次を探していく。