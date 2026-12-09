<div align="center">

<a href="https://payeelock.krako.xyz/"><img src="assets/payeelock-banner.webp" alt="PayeeLock — Approved-Invoice Settlement Control on Solana" width="100%" /></a>

<h1 align="center">PayeeLock</h1>

<h2 align="center">거래처 대금, 확인한 그대로.</h2>

Solana 기반 기업 간 청구서 승인·지급 검증 프로토타입

**한국어 | [English →](README.en.md)**

<a href="https://payeelock.krako.xyz/"><img alt="Live sample" src="https://img.shields.io/badge/LIVE_SAMPLE-Try_PayeeLock-087F5B?style=for-the-badge"></a>
<a href="https://hkalbertkim.github.io/payeelock-proof/devnet/"><img alt="Devnet proof" src="https://img.shields.io/badge/DEVNET-View_Proof-9945FF?style=for-the-badge"></a>
<a href="https://explorer.solana.com/tx/4pzZWYcjwYKXonipXTEPxxgQttmmUzKyi5QJLicTA6JdzmizHHd2ztk9ueP9vVLFcrhoykZs8iDd6QQKudB3hu1W?cluster=devnet"><img alt="Explorer finalized" src="https://img.shields.io/badge/EXPLORER-Finalized-14A085?style=for-the-badge"></a>

![Solana](https://img.shields.io/badge/Solana-Devnet-9945FF?logo=solana&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-Program-CE422B?logo=rust&logoColor=white)
![React](https://img.shields.io/badge/React-Web-087EA4?logo=react&logoColor=white)
![Tests](https://img.shields.io/badge/v7_integration-59%2F59-238636)
![Hackathon](https://img.shields.io/badge/Busan-Solana_Hackathon-F59E0B)
![Mainnet](https://img.shields.io/badge/Mainnet-Not_enabled-64748B)

<a href="https://payeelock.krako.xyz/"><img src="assets/hero.jpg" width="100%" alt="PayeeLock public sample homepage — fictional invoice"></a>

[서비스 체험](https://payeelock.krako.xyz/) · [Devnet 실증](https://hkalbertkim.github.io/payeelock-proof/devnet/) · [거래 검증](https://explorer.solana.com/tx/4pzZWYcjwYKXonipXTEPxxgQttmmUzKyi5QJLicTA6JdzmizHHd2ztk9ueP9vVLFcrhoykZs8iDd6QQKudB3hu1W?cluster=devnet)

</div>

<br />

## 목차

- [문제와 해결책](#문제와-해결책)
- [제품 체험](#제품-체험)
- [Devnet 실증](#devnet-실증)
- [개발 현황](#개발-현황)
- [증거와 검증 범위](#증거와-검증-범위)

<br />

## 문제와 해결책

청구서 승인 이후 지급 금액이나 수취 정보가 변경되면, 이전 승인이 잘못된 지급으로 이어질 수 있습니다. PayeeLock은 승인된 청구서의 개정 번호, 수취인, 토큰 mint, 정확한 금액 및 문서 해시를 지급 조건과 연결합니다.

| 위험 | PayeeLock |
| --- | --- |
| 승인 이후 조건 변경 | 이전 승인 무효화 및 재승인 |
| 잘못된 지급 조건 | 승인 조건 일치 확인 |
| 동일 청구서 중복 지급 | 이미 지급된 청구서 차단 |

<br />

## 제품 체험

<a href="https://payeelock.krako.xyz/app"><img src="assets/workflow.jpg" alt="PayeeLock sample invoice workspace" width="100%"></a>

청구서 확인 → 승인 → 개정 → 이전 요청 거절 → 재승인 → 지급 결과 및 영수증. 공개 웹은 실제 자금 이동 없이 업무 흐름을 체험하는 샘플입니다.

<img src="assets/use-cases.jpg" alt="Illustrative use cases: logistics, operations and finance" width="100%">

물류 정산, 외주 대금, 회계·재무팀을 위한 활용 예시입니다. 실제 고객 사례가 아닙니다.

<br />

## Devnet 실증

**2026년 12월 9일 — 실제 Solana Devnet 거래 7건 Finalized**

| 검증 항목 | 결과 |
| --- | --- |
| 최초 청구서 | 1,250 TEST |
| 개정 청구서 | 1,255 TEST |
| 이전 승인으로 지급 시도 | StaleTerms (RPC 시뮬레이션) |
| 최종 지급 | 1,255 TEST — Finalized |
| 금고 / 수취인 잔액 변화 | −1,255 / +1,255 TEST |
| 중복 지급 시도 | AlreadyPaid (RPC 시뮬레이션) |

[실제 Devnet 거래 전체](https://hkalbertkim.github.io/payeelock-proof/devnet/) · [확정 영수증](devnet/finalized-receipt.html) · [Solana Explorer 거래](https://explorer.solana.com/tx/4pzZWYcjwYKXonipXTEPxxgQttmmUzKyi5QJLicTA6JdzmizHHd2ztk9ueP9vVLFcrhoykZs8iDd6QQKudB3hu1W?cluster=devnet) · [검증 JSON](devnet/verification.json)

두 거절 검사는 Devnet RPC 시뮬레이션이며 전송되지 않았습니다. 테스트 토큰을 사용한 통제 실증으로, 실제 USDC나 Mainnet 상업 지급이 아닙니다.

<br />

## 개발 현황

| 항목 | 기록된 검증 결과 |
| --- | --- |
| 공개 서비스 v7 빌드·통합 | 59/59 |
| 읽기 전용 지갑 조회 독립 검사 | 11/11 |
| 공개 샘플 업무 흐름 | 13/13 |
| 공개 샘플 PDF·JSON 다운로드 | 검증 완료 |
| Devnet 통제 실증 | 7 finalized transactions |
| 공개 웹 실거래 연동 | 미연동 |
| Mainnet | 미실행 |

<br />

## 증거와 검증 범위

<a href="https://hkalbertkim.github.io/payeelock-proof/"><img src="assets/local-proof.jpg" alt="Recorded local LiteSVM evidence viewer" width="100%"></a>

- [로컬 LiteSVM 실증](index.html) — 1.000000 → 1.255000 TEST.
- [무역 서류 PDF](trade-documents.pdf)
- [로컬 증거 체크섬](SHA256SUMS.txt)
- [Devnet 개정 증거](devnet/revision-proof.json)
- [읽기 전용 지갑 기능 조회](https://payeelock.krako.xyz/wallet-check)

이 저장소는 검증 자료를 공개합니다. 앱 원본 소스 코드는 포함하지 않습니다. 실제 고객 거래, 모든 거래처 신원 확인, 서비스 외부 지급 보호 및 Mainnet 준비 완료를 주장하지 않습니다. 기록의 주소로 자금을 보내지 마십시오.

<br />

<div align="center">

**PayeeLock · Built for Busan Solana Hackathon**

한국어 | [English →](README.en.md)

</div>
