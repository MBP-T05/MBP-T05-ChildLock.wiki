# 프로젝트 협업을 위한 GitHub 핵심 기능 (Issue, Wiki, PR(Pull Request), Action)에 대해 파악

<html>
<body>
<!--StartFragment--><p><strong>GitHub 주요 기능 명세 (Feature Research)</strong></p>
<p>프로젝트의 체계적인 관리와 협업을 위해 활용되는 GitHub의 4가지 핵심 기능을 정의합니다.</p>
<p><strong>1. GitHub Issues (작업 및 요구사항 관리)</strong></p>
<ul>
<li><strong>정의:</strong> 프로젝트의 버그, 개선 사항, 새로운 아이디어 등을 티켓(Ticket) 형태로 등록하고 추적하는 도구입니다.</li>
<li><strong>주요 기능:</strong>
<ul>
<li><strong>상태 추적:</strong> Open(진행 중) 및 Closed(완료) 상태 구분을 통해 전체적인 작업 진척도를 시각화합니다.</li>
<li><strong>속성 부여:</strong> 담당자(Assignee), 라벨(Label), 마일스톤(Milestone)을 지정하여 작업의 성격과 기한을 명시합니다.</li>
<li><strong>이력 관리:</strong> 각 이슈 내에서 발생하는 논의 과정을 기록하여 의사결정의 근거로 활용합니다.</li>
</ul>
</li>
<li><strong>활용 예시:</strong>
<ul>
<li>로그인 중 앱이 다운되는 버그</li>
<li>전자식 Child Lock 상태 표시 UI 개선 제안</li>
<li>작업 히스토리 관리</li>
<li>PR 및 커밋과 링킹하여 변경 이력 추적</li>
<li>개선 사항 추적</li>
</ul>
</li>
</ul>
<p><strong>2. GitHub Wiki (지식 및 문서화 관리)</strong></p>
<ul>
<li><strong>정의:</strong> 소스 코드와 분리된 저장소를 사용하여 프로젝트의 설계도, 설치 방법, 협업 규칙 등을 정리하는 지식 저장소입니다.</li>
<li><strong>핵심 특징:</strong>
<ul>
<li><strong>독립적 형상 관리:</strong> 소스 코드의 커밋 이력과는 별개로 문서 전용의 버전 관리를 수행합니다.</li>
<li><strong>네비게이션 구축:</strong> 사이드바(Sidebar)와 푸터(Footer) 편집을 통해 문서 간 계층 구조와 이동 경로를 설계할 수 있습니다.</li>
<li><strong>정보 접근성:</strong> 프로젝트 참여자가 코드 외부의 상세 명세와 표준 가이드라인을 쉽게 열람하도록 돕습니다.</li>
<li><strong>형식:</strong> Markdown 기반 문서 작성</li>
</ul>
</li>
<li><strong>활용 예시</strong>
<ul>
<li>API 명세서</li>
<li>프로젝트 개요 및 아키텍처 Description</li>
<li>Base Rule 설정, 개발 가이드</li>
<li>Error 대응 및 Trouble Shooting History</li>
<li>Code convention</li>
<li>배포 방법</li>
</ul>
</li>
<li><strong>README와 Wiki 차이</strong>
<ul>
<li><strong>README</strong>: 프로젝트를 개략적으로 소개하는 요약 문서</li>
<li><strong>Wiki</strong>: Manual, 설계서 수준의 상세 문서</li>
</ul>
</li>
</ul>
<p><strong>3. GitHub Actions (자동화 및 검증)</strong></p>
<ul>
<li><strong>정의:</strong> 코드 빌드, 테스트, 배포 등 반복적으로 발생하는 개발 주기를 자동화하여 소프트웨어 품질을 유지하는 도구입니다.</li>
<li><strong>핵심 특징:</strong>
<ul>
<li><strong>이벤트 트리거:</strong> 코드 푸시(Push), 풀 리퀘스트(PR) 생성 등 설정된 조건에 따라 자동 작업을 시작합니다.</li>
<li><strong>워크플로우 정의:</strong> YAML 파일을 사용하여 자동화할 실행 단계(Steps)와 가상 환경을 코드로 관리합니다.</li>
<li><strong>신뢰성 보장:</strong> 정량적 수치 검증이나 코드 품질 확인을 기계가 일관되게 수행하여 인적 오류를 방지합니다.</li>
</ul>
</li>
</ul>
<p><strong>4. GitHub PR (Pull Request, 리뷰 및 합의)</strong></p>
<ul>
<li><strong>정의:</strong> 변경 사항을 메인 저장소에 반영하기 전 <strong>검토와 승인을 거치는 최종 절차</strong>입니다.</li>
<li><strong>PR Basic Flow</strong>
<ul>
<li>브랜치 생성 → 기능 개발 → 커밋 및 푸시 → PR 생성 → 코드 리뷰 → 수정 → Merge</li>
</ul>
</li>
<li><strong>핵심 특징:</strong>
<ul>
<li><strong>코드 비교(Diff):</strong> 수정된 코드의 이전과 이후 차이점을 시각적으로 비교하여 변경의 타당성을 검토합니다.</li>
<li><strong>피어 리뷰(Peer Review):</strong> 코드 라인별로 의견을 남겨 오류를 조기에 발견하고 전체적인 코드 품질을 개선합니다.</li>
<li><strong>병합 제어:</strong> 자동화된 테스트 통과 및 리뷰어의 승인 등 특정 조건을 만족해야만 최종 병합이 가능하도록 설정할 수 있습니다.</li>
<li><strong>연결성:</strong> 특정 Issue와 연결 가능하여, Linking된 방식으로 Project를 관리할 수 있습니다.</li>
</ul>
</li>
<li><strong>활용 예시</strong>
<ul>
<li>Child Lock 제어 로직 추가</li>
<li>UI 수정 후 메인 브랜치 반영 요청</li>
</ul>
</li>
</ul>
<hr>
<p><strong>기능 요약 및 역할 비교</strong></p>

기능 | 목적 | 관리 대상 | 데이터 성격
-- | -- | -- | --
Issues | 작업 효율화 | 할 일, 버그, 요구사항 | 동적 (상태 변화)
Wiki | 정보 표준화 | 설계서, 가이드라인, 규칙 | 정적 (지식 축적)
Actions | 검증 자동화 | 빌드, 테스트, 배포 환경 | 자동 (이벤트 반응)
PR | 코드 무결성 | 코드 병합, 동료 검토 | 합의 (최종 승인)


<hr>
<p><strong>전체 흐름 정리</strong></p>
<p>(1) Issue Generating</p>
<p>(2) Branch Generating</p>
<p>(3) Development</p>
<p>(4) Pull Request Generating</p>
<p>(5) Code Review</p>
<p>(6) Merge</p>
<p>(7) Actions Excute</p>
<p>(8) Wiki Document Update</p>
<hr>
<p><strong>V-Model 기반 Github 활용</strong></p>
<p>(1) 요구사항 : Issue 등록</p>
<p>(2) 설계 : Wiki 문서화</p>
<p>(3) 구현 : Branch 작업</p>
<p>(4) 검토 : Pull Request</p>
<p>(5) 검증 : Github Action 자동 테스트</p>
<!-- notionvc: 70cc540a-ffa5-4967-9228-45eab9239e39 --><!--EndFragment-->
</body>
</html>