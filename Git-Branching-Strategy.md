<h2>Github Repository</h2>
<p><a href="https://github.com/woowacourse-teams/2024-pengcook">https://github.com/woowacourse-teams/2024-pengcook</a></p>
<h2>커밋 컨벤션</h2>
<ul>
<li>커밋 타입은 깃모지를 사용해요</li>
<li>커밋 메시지, PR title, PR description은 영어로 통일해요</li>
<li>PR comment는 한글로 작성해요</li>
<li>PR주기는 기능 단위로 해요 (분야별로 권한 위임)</li>
<li>커밋 메시지 title은 50자 이하로 작성해요</li>
<li>커밋 스코프는 생략해요</li>
</ul>
<h2>브랜칭 전략</h2>
<h3>브랜치명 양식</h3>
<blockquote>
<p>*은 항상 유지되는 브랜치이며, 해당 브랜치에서는 커밋을 하지 않는다.</p>
</blockquote>
<ul>
<li>**<code>main</code> ***</li>
<li>**<code>an/prod</code> ***</li>
<li>**<code>be/prod</code> ***</li>
<li><code>an/release</code></li>
<li><code>be/release</code></li>
<li>**<code>an/dev</code> ***</li>
<li>**<code>be/dev</code> ***</li>
<li><code>an/feat/[issue-number]</code></li>
<li><code>be/feat/[issue-number]</code></li>
</ul>
<h3>브랜치 생성 및 활용 과정</h3>
<ol>
<li>
<p>각자 Task에 따른 Issue를 생성한다. → 이슈 번호가 숫자로 생성됨</p>
</li>
<li>
<p><strong><code>dev</code></strong> 브랜치로부터 <strong><code>feat</code></strong> 브랜치를 생성하여 개발을 진행한다.</p>
<p>브랜치 생성 시, 생성된 이슈 번호를 토대로 브랜치 이름을 설정한다.</p>
<p><code>[position]/feat/[issue-number]</code></p>
<blockquote>
<p>git checkout an/dev
git fetch origin an/dev
git rebase origin/an/dev
git checkout -b an/feat/126</p>
</blockquote>
</li>
<li>
<p>각자 기능 개발을 마친 후 PR을 아래 브랜치 방향대로 작성한다.
an/dev ← an/feat/123</p>
<p>PR 작성 이전 로컬에서 dev 브랜치를 pull한다.</p>
<p>&lt;aside&gt;
💡 이때 pull은 rebase가 아닌 merge 형태로 한다 (git config pull.rebase false)</p>
<p>&lt;/aside&gt;</p>
</li>
<li>
<p>해당 PR에 대해 코드 리뷰를 완료한 뒤 PR을 reabse한다. (<code>Merge</code> 나 <code>Squash</code> 는 적용하지 않는다.)</p>
<p><strong>이 과정에서, rebase를 적용한다.</strong></p>
<p><strong>Rebase되면, 해당 브랜치는 삭제한다.</strong></p>
</li>
<li>
<p>목표 단위까지의 개발이 완료되면 배포 준비를 위해 <code>release</code> 브랜치를 생성한다.
<code>git checkout -b an/release</code></p>
</li>
<li>
<p>릴리스에서 전체 테스트를 진행하는 동안 문제 발생 시, Hotfix로 수정 사항을 반영한 후 <code>dev</code> 브랜치로 병합한다.
Commit message 🚑 <code>:ambulance: resolve some problem</code></p>
</li>
<li>
<p><code>release</code> 브랜치에서 모든 테스트를 통과하여 배포 준비가 완료되면 PR을 아래 브랜치 방향대로 작성한다.
<code>an/prod</code> ← <code>an/release</code></p>
<ol>
<li>
<p>PR 병합 시 <code>Squash</code> 를 통해 커밋 이력을 하나로 통합한다.</p>
</li>
<li>
<p>만약 <code>prod</code> 브랜치에서 문제가 발생하면 6번 과정으로 돌아간다.</p>
</li>
<li>
<p>수정된 release 브랜치 상에서 문제를 해결하면, 아래와 같이 다시 <strong><code>dev</code></strong> 브랜치에 병합한다.</p>
<p><code>an/dev</code> ← <code>an/release</code></p>
</li>
</ol>
</li>
<li>
<p><strong><code>prod</code></strong> 브랜치에서 모든 준비가 완료되면, PR을 아래 브랜치 방향대로 작성한다.</p>
<p><strong><code>main</code></strong> ← <strong><code>an/prod</code></strong></p>
<ol>
<li>
<p><strong><code>main</code></strong> 브랜치에 PR을 진행할 때는, 아래와 같은 PR명 컨벤션을 따른다.</p>
<p><strong><code>release v1.0.0</code></strong></p>
</li>
</ol>
<p>b. PR 병합 시 <code>rebase</code> 으로 머지한다.</p>
</li>
<li>
<p>이후 새로운 기능 개발 시, 1번 과정으로 돌아간다.</p>
</li>
</ol>
<h3>브랜치명 컨벤션</h3>
<ul>
<li>feature : 새로운 기능 추가</li>
<li>fix : 버그 수정</li>
<li>refactor : 코드 리팩토링</li>
<li>build : 빌드 관련 파일 수정</li>
<li>ci : CI 설정 파일 수정</li>
<li>cd : CD 설정 파일 수정</li>
<li>perf : 성능 개선</li>
<li>chore : 그 외 자잘한 수정</li>
</ul>
<h1>깃모지</h1>
<p><a href="https://gitmoji.dev/">https://gitmoji.dev/</a></p>

아이콘 | 코드 | 설명 | 원문
-- | -- | -- | --
✨ | :sparkles: | 새 기능 | Introduce new features.
♻️ | :recycle: | 코드 리팩토링 | Refactor code.
🔥 | :fire: | 코드/파일 삭제 | Remove code or files.
🐛 | :bug: | 버그 수정 | Fix a bug.
✅ | :white_check_mark: | 테스트 추가/수정 | Add or update tests.
📝 | :memo: | 문서 추가/수정 | Add or update documentation.
💄 | :lipstick: | UI/스타일 파일 추가/수정 | Add or update the UI and style files.
➕ | :heavy_plus_sign: | 의존성 추가 | Add a dependency.
➖ | :heavy_minus_sign: | 의존성 제거 | Remove a dependency.
🔧 | :wrench: | 구성 파일 추가/삭제 | Add or update configuration files.
⏪ | :rewind: | 변경 내용 되돌리기 | Revert changes.
🚚 | :truck: | 리소스 이동, 이름 변경 | Move or rename resources (e.g.: files paths routes).
💡 | :bulb: | 주석 추가/수정 | Add or update comments in source code.
🎉 | :tada: | 프로젝트 시작 | Begin a project.
💩 | :poop: | 똥싼 코드 | Write bad code that needs to be improved.
🍻 | :beers: | 술 취해서 쓴 코드 | Write code drunkenly.


<!-- notionvc: 4bea4a44-dcc3-4ed9-8730-3f6b78e64538 -->