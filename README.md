# LARC 임상 패턴 시뮬레이터

**국소 진행성 직장암(LARC) DM/LR 이중 축 위험도 분류 기반 치료 패턴 시뮬레이터**

순천향대학교 부천병원 MDT — Modified Delphi Study Ver 3.2

---

## 개요

LARC 치료전략을 **DM(원격전이) 위험**과 **LR(국소재발) 위험**의 이중 축으로 분류하여 최적 치료 패턴(P1–P6)과 Patient-centered Modifier를 실시간으로 도출하는 임상 의사결정 지원 도구입니다.

본 시뮬레이터는 연구 프로토콜 **섹션 9.1**의 예비 알고리즘 프레임워크를 인터랙티브하게 구현합니다.

---

## 기능

- **DM-risk / LR-risk 인자 체크** → 실시간 위험 수준 계산
- **3×3 이론적 매트릭스** → 6개 임상 Phenotype(P1–P6)으로 압축
- **치료 패턴 상세 설명** + 근거 문헌 제시
- **Patient-centered Modifier** (A, B1-B3, C1-C3) 적용
- **cCR / W&W 추적 기준** 표시 (Modifier A 선택 시)
- 3개 탭: 치료 패턴 / 3×3 매트릭스 / Phenotype 압축 논리

---

## 임상 패턴 (P1–P6)

| 패턴 | DM-risk | LR-risk | 치료 전략 |
|------|---------|---------|-----------|
| **P1** | High | High | TNT 강화 (mFOLFIRINOX 또는 SCRT 기반) |
| **P2** | High | Int. | Systemic-first TNT 후 CRT |
| **P3** | High | Low | Systemic-first + selective RT de-escalation |
| **P4** | Int./Low | High | CRT 중심 국소 제어 우선 |
| **P5** | Int. | Int./Low | 표준 TNT |
| **P6** | Low | Low | Upfront TME 또는 제한적 neoadjuvant |

---

## GitHub Pages 배포 방법

### 1. Repository 생성

```bash
# GitHub에서 새 저장소 생성 후
git clone https://github.com/<username>/larc-simulator.git
cd larc-simulator
```

### 2. 파일 복사 및 push

```bash
cp index.html larc-simulator/
cd larc-simulator
git add index.html README.md
git commit -m "Initial: LARC clinical pattern simulator v3.2"
git push origin main
```

### 3. GitHub Pages 활성화

1. Repository → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` / `/ (root)`
4. Save → 배포 URL 확인: `https://<username>.github.io/larc-simulator/`

---

## 로컬 실행

외부 의존성 없음 (Google Fonts만 CDN 사용). 브라우저에서 `index.html`을 직접 열면 바로 동작합니다.

---

## 근거 문헌

1. Conroy T et al. PRODIGE 23 long-term results. *Ann Oncol* 2024. PMID:38986769
2. Bahadoer RR et al. RAPIDO trial. *Lancet Oncol* 2021. PMID:33301740
3. Schrag D et al. PROSPECT trial. *N Engl J Med* 2023. PMID:37272534
4. Verheij FS et al. OPRA Trial long-term results. *J Clin Oncol* 2024. PMID:37883738
5. Diefenhardt M et al. CAO/ARO/AIO-12 5-year results. *ESMO Open* 2025. PMID:40056849
6. Cercek A et al. Nonoperative management of dMMR tumors. *N Engl J Med* 2025. PMID:40293177
7. Hofheinz RD et al. ESMO Clinical Practice Guideline 2025. *Ann Oncol* 2025;36(9):1007–1024. PMID:40412553
8. Scott AJ et al. ASCO Guideline for LARC. *J Clin Oncol* 2024;42:3355–3375.
9. NCCN Rectal Cancer Guidelines Version 3.2025.

---

## 주의사항

> 본 도구는 임상 의사결정 **지원** 도구입니다. 개별 환자에 대한 최종 치료 결정은 반드시 다학제 팀(MDT) 논의를 통해 이루어져야 합니다.

---

## 버전 이력

| 버전 | 날짜 | 변경 사항 |
|------|------|-----------|
| Ver 3.2 | 2026-03 | 섹션 9.1 알고리즘 프레임워크 초안 구현, 3탭 UI, Phenotype 압축 테이블 추가 |

---

**순천향대학교 부천병원 MDT** | IRB No. 2026-03-010
