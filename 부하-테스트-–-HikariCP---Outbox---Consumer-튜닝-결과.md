<h2>HikariCP Pool Size 비교 (가상 스레드 ON, VU 50, sleep 1s)</h2>

pool size | TPS | avg | median | p(95) | p(99) | 에러율 | 결과
-- | -- | -- | -- | -- | -- | -- | --
10 | 40/s | 230ms | 45ms | 1070ms | 4670ms | 0% | ❌
20 | 41/s | 189ms | 49ms | 809ms | 3040ms | 0% | ❌
30 | 42/s | 170ms | 72ms | 405ms | 3390ms | 0% | ❌
50 | 46/s | 59ms | 51ms | 108ms | 434ms | 0% | ✅


<p>> Consumer batch-size 10에서 HTTP 지표와 LAG 수렴 시간이 가장 균형 있게 나왔다.</p>
<h3>정리</h3>
<ul>
<li><p>batch-size 5는 LAG는 빨리 털리지만, p(99)가 3초대로 올라가면서 HTTP 쪽이 너무 느려진다.</p>
</li>
<li><p>batch-size를 과하게 키우면 한 번에 몰아서 처리하는 시간이 길어져, 오히려 LAG가 늘어질 수 있다.</p>
</li>
<li><p>전체적으로 보면 HTTP 응답성과 LAG 수렴을 같이 봤을 때 <strong>batch-size 10</strong> 정도가 타협점으로 적당하다.</p>
</li>
</ul>
<h2>HikariCP Pool Size 비교 (가상 스레드 ON, VU 50, sleep 1s)</h2>

pool size | TPS | avg | median | p(95) | p(99) | 에러율 | 결과
-- | -- | -- | -- | -- | -- | -- | --
10 | 40/s | 230ms | 45ms | 1070ms | 4670ms | 0% | ❌
20 | 41/s | 189ms | 49ms | 809ms | 3040ms | 0% | ❌
30 | 42/s | 170ms | 72ms | 405ms | 3390ms | 0% | ❌
50 | 46/s | 59ms | 51ms | 108ms | 434ms | 0% | ✅


<p>> Consumer batch-size 10에서 HTTP 지표와 LAG 수렴 시간이 가장 균형 있게 나왔다.</p>
<h3>정리</h3>
<ul>
<li><p>batch-size 5는 LAG는 빨리 털리지만, p(99)가 3초대로 올라가면서 HTTP 쪽이 너무 느려진다.</p>
</li>
<li><p>batch-size를 과하게 키우면 한 번에 몰아서 처리하는 시간이 길어져, 오히려 LAG가 늘어질 수 있다.</p>
</li>
<li><p>전체적으로 보면 HTTP 응답성과 LAG 수렴을 같이 봤을 때 <strong>batch-size 10</strong> 정도가 타협점으로 적당하다.</p>
</li>
</ul>
