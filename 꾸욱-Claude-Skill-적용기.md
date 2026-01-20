<h2>1. Claude Skill이란?</h2>
<p>Claude Skill은 <strong>Claude에게 특정 작업을 잘하는 방법을 가르쳐주는 설명서</strong></p>
<p>마치 요리책처럼, Claude가 문서를 만들거나 코드를 짤 때 &quot;이렇게 하면 더 잘할 수 있어!&quot;라고 알려주는 가이드북이라고 생각하며 됨</p>
<p><strong>예시로 이해하기:</strong></p>
<ul>
<li>“a.txt를 파워포인트로 만들어줘”  → <code>pptx</code> skill을 읽고 전문가처럼 만듦</li>
<li>“a.png 디자인 시안을 참고해 랜딩 페이지 만들어줘” → <code>frontend-design</code> skill을 읽고 멋진 UI 생성</li>
</ul>
<hr>
<h2>2. 헷갈리는 부분 정리</h2>
<h3>🤔 Skill vs Commands vs MCP vs Rules</h3>

구분 | 뭐하는 건가요? | 예시 | 로드 방식
-- | -- | -- | --
Skill | Claude한테 "이렇게 하면 잘해!"라고 알려주는 가이드북 | 문서 작성 베스트 프랙티스, 디자인 원칙 | 필요시 자동
Commands | "이거 해줘!"하고 명령하는 단축키 | /debug, /summarize | 수동 실행
MCP | Claude가 외부 도구(API)를 사용할 수 있게 해주는 연결 플러그 | Google Drive 연결, Slack 연결 | 연결 후 상시
Rules | Claude가 절대 지켜야 하는 안전 규칙 | 개인정보 보호, 저작권 준수 | ‼️ 항상 필수(토큰 조심)


<p><strong>쉽게 비유하면:</strong></p>
<ul>
<li><strong>Skill</strong> = 요리 레시피북 📖</li>
<li><strong>Commands</strong> = 음성 명령 버튼 🎤</li>
<li><strong>MCP</strong> = 외부 앱 연동 🔌</li>
<li><strong>Rules</strong> = 반드시 지켜야 하는 규칙 ⚖️</li>
</ul>
<hr>
<h2>3. 왜 사용하는가?</h2>
<h3>✨ Skill을 사용하면 좋은 점</h3>
<ol>
<li><strong>품질 향상</strong>: 시행착오로 쌓인 노하우가 담겨있어서 처음부터 프로급 결과물</li>
<li><strong>시간 절약</strong>: 매번 &quot;이렇게 저렇게 해줘&quot;라고 길게 설명 안 해도 됨</li>
<li><strong>일관성</strong>: 팀원들이 모두 같은 수준의 결과물 생성 가능</li>
<li><strong>재사용성</strong>: 한 번 만들면 계속 써먹을 수 있음</li>
</ol>
<h3>💡 실제 사용 시나리오</h3>
<p><strong>Skill 없이:</strong></p>
<pre><code>&quot;파워포인트 만들어줘. 아 그리고 제목은 크게,
본문은 bullet point로, 색상은 통일감 있게,
폰트는 읽기 쉽게... (10줄 더 설명)&quot;

</code></pre>
<p><strong>Skill 사용:</strong></p>
<pre><code>&quot;팀 소개 파워포인트 만들어줘&quot;
→ Claude가 pptx skill을 자동으로 읽고 전문가처럼 제작!
</code></pre>
<hr>
<h2>4.  <code>frontend-design</code> Skill 사용 예시</h2>
<blockquote>
<p><em><strong>📍frontend-design.md란?</strong></em></p>
<ul>
<li>Anthropic이 자체적으로 제공하는 프론트엔드 디자인 skill 파일</li>
<li>이를 적용하면 Claude의 웹 UI 디자인 퀄리티를 크게 향상시킬 수 있음</li>
<li><code>.md</code> 파일 안에 디자인 베스트 프랙티스, 컬러 사용법, 레이아웃 원칙 등이 문서화되어 있음</li>
</ul>
</blockquote>
<h3>⚒️ How to start</h3>
<p><strong>1단계: Skill 파일 다운로드</strong></p>
<pre><code class="language-bash"># GitHub에서 skill 다운로드
git clone &lt;https://github.com/anthropics/claude-skills.git&gt;
cd claude-skills
</code></pre>
<p><strong>2단계: Skill 디렉토리에 배치</strong></p>
<pre><code class="language-bash"># Claude가 인식하는 경로로 이동
mkdir -p ~/.claude/skills
cp -r frontend-design ~/.claude/skills/
</code></pre>
<p><strong>3단계: Claude Code에서 확인</strong></p>
<pre><code class="language-bash"># Claude Code 실행
claude-code

# skill 목록 확인
/skills list
</code></pre>
<h3>📱 실전 예제: 로그인 페이지 만들기</h3>
<p><strong>요청:</strong></p>
<pre><code>&quot;카페 회원 로그인 페이지 만들어줘&quot;
</code></pre>
<p><strong>frontend-design skill이 하는 일:</strong></p>
<ol>
<li>✅ <strong>자동으로 모던한 디자인 적용</strong>
<ul>
<li>그라데이션, 그림자 효과</li>
<li>모바일 친화적 레이아웃</li>
<li>접근성 높은 색상 대비</li>
</ul>
</li>
<li>✅ <strong>실무 수준의 코드 작성</strong>
<ul>
<li>Tailwind CSS 사용</li>
<li>반응형 디자인</li>
<li>부드러운 애니메이션</li>
</ul>
</li>
<li>✅ <strong>사용자 경험(UX) 고려</strong>
<ul>
<li>명확한 버튼 배치</li>
<li>에러 메시지 표시</li>
<li>로딩 상태 표현</li>
</ul>
</li>
</ol>
<h3>🎨 결과물 비교</h3>
<p><strong>Skill 없이 만든 것:</strong></p>
<ul>
<li>밋밋한 흰색 배경</li>
<li>기본 HTML 폼</li>
<li>투박한 버튼</li>
</ul>
<p><strong>Skill 사용한 것:</strong></p>
<ul>
<li>브랜드 컬러와 조화로운 디자인</li>
<li>세련된 UI 컴포넌트</li>
<li>프로덕션 레벨의 완성도</li>
</ul>
<hr>
<h2>🎯 핵심 정리</h2>
<ol>
<li><strong>Skill = Claude의 전문 능력을 업그레이드하는 가이드북</strong></li>
<li><strong>Commands/MCP/Rules와는 완전히 다른 개념</strong></li>
<li><strong>한 번 설정으로 계속 고품질 결과물 생성</strong></li>
<li><strong>특히 디자인/문서 작업에서 엄청난 효율 향상</strong></li>
</ol>
<!-- notionvc: 49c3491c-219d-4253-90ce-be6920f0598a -->