頂点に近いところから順番に進んでいく戦略。以下のイメージ。

![image](https://github.com/user-attachments/assets/dd8694fa-3716-4cbe-96e2-22c45194d590)

一つ下の段を見切ったら、次の段を見切る。

![image](https://github.com/user-attachments/assets/2d782c63-42cc-4a13-b4eb-607631ed76c8)

同じく、あとは例題と実装を見るのが早い。

# 例題: ABC204 C

[C - Tour](https://atcoder.jp/contests/abc204/tasks/abc204_c)

つまり出発地点を1~Nの都市として、その都市から行ける都市をまずは見ていく。行った都市には印をつける。まだ行ってない都市が見つからなくなったら出発地点を次にする。要はスタートを固定して、[幅優先探索](https://d.hatena.ne.jp/keyword/%C9%FD%CD%A5%C0%E8%C3%B5%BA%F7)して行き着いた都市をゴールとして数を数えれば答えになる。

以下のように実装した。

```python
from collections import deque

n, m = map(int, input().split())
con = [[] for i in range(n+1)]
for i in range(m):
  a, b = map(int, input().split())
  con[a].append(b)

def bfs(start, n, con):
  count = 1
  visited = [False for i in range(n+1)]
  visited[start] = True
  visit = deque()
  visit.append(start)
  while 0 < len(visit):
    city = visit.popleft()
    for tocity in con[city]:
      if not visited[tocity]:
        visited[tocity] = True
        count += 1
        visit.append(tocity)
  return count

ans = 0
for i in range(1, n+1):
  ans += bfs(i, n, con)

print(ans)
```

BFSはキューによって次の行き先を探していく。