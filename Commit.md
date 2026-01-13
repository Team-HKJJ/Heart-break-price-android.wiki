<html>
<body>
<!--StartFragment--><h2>1. 커밋의 기본 철학</h2>
<blockquote>
<p>커밋은 “무엇을 했는지”가 아니라
“왜 이 변화가 생겼는지”를 기록한다</p>
</blockquote>
<ul>
<li>커밋 로그만 봐도 <strong>프로젝트 흐름이 보이도록</strong></li>
<li>AI가 만든 코드라도 <strong>사람이 책임지고 설명 가능해야 커밋</strong></li>
<li>작은 기능 단위로 자주 커밋한다</li>
</ul>
<hr>
<h2>2. 커밋 타이밍 규칙</h2>
<h3>✅ 언제 커밋하는가</h3>
<ul>
<li>하나의 <strong>작은 기능 단위가 완료되었을 때</strong></li>
<li><strong>페어 교대 직전</strong></li>
<li>테스트가 있다면 <strong>테스트 통과 후</strong></li>
</ul>
<h3>❌ 커밋하면 안 되는 경우</h3>
<ul>
<li>컴파일 안 되는 상태</li>
<li>주석만 바꾼 상태 (의미 없는 변경)</li>
<li>“일단 저장용” 커밋</li>
</ul>
<hr>
<h2>3. 커밋 메시지 포맷 (필수)</h2>
<pre><code>&lt;type&gt;(&lt;scope&gt;): &lt;summary&gt;

- &lt;reason / context&gt;
- &lt;important decision or trade-off&gt;
- &lt;note if needed&gt;
</code></pre>
<h3>예시 형태</h3>
<pre><code>feat(recipe): add saved recipe list state

- 저장된 레시피 목록을 화면 상태로 관리하기 위해 추가
- ViewModel에서만 상태를 소유하도록 책임 분리
</code></pre>
<hr>
<h2>4. 커밋 타입 (type)</h2>

타입 | 의미 | 사용 예
-- | -- | --
feat | 새로운 기능 | 새로운 화면, 기능 추가
fix | 버그 수정 | 크래시, 잘못된 동작
refactor | 리팩토링 | 동작 변화 없음
test | 테스트 코드 | 단위/통합 테스트
docs | 문서 | Wiki, README
chore | 잡무 | 설정, 빌드, 포맷
style | 스타일 | 공백, 포맷팅
perf | 성능 개선 | 로딩, 메모리


<hr>
<h2>5. Scope 규칙</h2>
<ul>
<li><strong>변경의 중심이 되는 영역</strong>을 작성</li>
<li>너무 넓게 쓰지 않는다</li>
</ul>
<h3>예시</h3>
<ul>
<li><code>ui</code></li>
<li><code>recipe</code></li>
<li><code>network</code></li>
<li><code>auth</code></li>
<li><code>navigation</code></li>
<li><code>build</code></li>
<li><code>core</code></li>
</ul>
<pre><code>feat(navigation): add recipe detail route
fix(network): handle timeout exception
</code></pre>
<!-- notionvc: cdbb40dd-83aa-4dd4-a89d-648ff0399478 --><!--EndFragment-->
</body>
</html>