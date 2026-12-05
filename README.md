# Python Code Plagiarism Checker (SGWL)

**바이트코드 기반 파이썬 코드 도용 탐지 도구.**
`.py` 소스와 `.pyc` 바이트코드를 서로 교차 비교할 수 있어, 원본 소스가 없는 상황에서도 코드 유사도를 측정합니다.

> 📄 **한국컴퓨터정보학회논문지 Vol.30 No.11, pp.191-203 (2025.11) 게재**
> *Design and Implementation of an LCS and Weight-Based Birthmark System for Detecting Python Code Theft*
> 김성민 · **이원찬** · 박희완 — [DOI: 10.9708/jksci.2025.30.11.191](https://doi.org/10.9708/jksci.2025.30.11.191)

이 저장소는 공동 연구 저장소 [xorren/python-code-plagiarism-checker](https://github.com/xorren/python-code-plagiarism-checker)의 코드와 커밋 기록을 그대로 가져와, 논문 내용과 실험 결과를 정리한 것입니다. 라이선스(AGPLv3)는 원본을 따릅니다.

## 공동 연구와 역할
이 연구는 김성민·이원찬이 함께 개발했으며, 코드 저장소는 제1저자가 관리·업로드했습니다.

---

## 왜 바이트코드인가

파이썬은 같은 기능을 여러 방식으로 쓸 수 있어서, 글자 단위로 비교하면 변수 이름만 바꿔도 유사도가 크게 달라집니다. MOSS 같은 기존 도구는 **소스코드가 있어야만** 검사할 수 있습니다.
컴파일된 바이트코드의 **명령어(opname) 흐름**을 비교하면 이름 변경에 흔들리지 않고, 소스 없이 배포된 `.pyc` · `.exe`도 검사할 수 있습니다.

## 방법 — SGWL (s-gram + Weight + LCS)

![pipeline](docs/pipeline.png)

1. **변환:** `.py`는 `compileall`, `.exe`는 `pyinstxtractor`로 `.pyc`를 얻습니다.
2. **명령어 추출:** `marshal` · `dis`로 코드 객체를 읽어 opname 시퀀스를 뽑습니다.
3. **s-gram:** 고정 길이로 자르는 k-gram 대신, **같은 소스 줄(start line)에 속한 명령어끼리 묶습니다.** 코드의 문법·논리 단위를 그대로 반영합니다.
4. **가중치:** 묶음마다 명령어 수만큼 가중치를 줍니다. 긴 구문이 짧은 구문보다 더 큰 영향을 갖습니다.
5. **LCS:** 두 시퀀스의 최장 공통 부분 수열을 구해, 코드가 일부 삽입·삭제돼도 전체 흐름이 같으면 유사하다고 판단합니다.
6. **유사도:** LCS의 가중치 합 ÷ 두 파일 중 작은 쪽의 가중치 합.

## 결과 (논문 실험)

![result](docs/result_chart.png)

- GitHub API로 수집한 공개 프로젝트(미로 탐색기 · 2048 · 행맨)로 5가지 알고리즘과 MOSS를 비교했습니다.
- **다른 제작자 코드의 유사도는 기존 방식(s-gram) 대비 평균 15% 이상 낮아지고**, 같은 제작자 코드는 평균 8.5%만 낮아져 표절과 비표절의 구분력이 높아졌습니다.
- 예: 다른 제작자 코드 비교에서 s-gram 37.6% → SGWL **13.9%**
- MOSS와 비슷한 수준의 판단을 내리면서도, MOSS가 할 수 없는 **바이트코드 ↔ 소스코드 교차 비교**가 가능합니다.

그래프는 논문 표 3 · 4 · 6(미로 탐색기 샘플)의 수치로 다시 그린 것입니다.

---

## 지원 파일 형식

| 파일 A | 파일 B | 지원 |
|---|---|---|
| `.py` | `.py` | ✅ |
| `.pyc` | `.py` | ✅ |
| `.pyc` | `.pyc` | ✅ |
| `.exe` | `.py` / `.pyc` / `.exe` | ❌ — `pyinstxtractor`로 `.pyc`를 먼저 추출하세요 |

## 사용법

```bash
git clone https://github.com/LWC000316/python-code-plagiarism-checker.git
cd python-code-plagiarism-checker

python pycrosschecker.py fileA.py fileB.py
python pycrosschecker.py fileA.py fileB.pyc
python pycrosschecker.py fileA.pyc fileB.pyc
```

출력 예 (같은 파일끼리 비교):
```
pycrosschecker.py vs pycrosschecker.py - LCS Similarity: 1.0000 (LCS length: 656, file1: 656, file2: 656)
```

> `.pyc`는 만든 파이썬 버전과 같은 버전으로 읽어야 합니다 (바이트코드 형식이 버전마다 다릅니다).

---

## 관련 논문

1. 김성민, 이원찬, 박희완, "Design and Implementation of an LCS and Weight-Based Birthmark System for Detecting Python Code Theft," *한국컴퓨터정보학회논문지*, 30(11), pp. 191-203, 2025. [DOI](https://doi.org/10.9708/jksci.2025.30.11.191)
2. H. Park, J. Ko, S. Kim, S. Park, J. Park, "Implementation of a similarity analysis tool to prevent Python code theft," *한국컴퓨터정보학회 학술발표논문집*, 2024. [DBpia](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11926165) — 선행 연구 (k-gram 기반)

## 라이선스

[AGPLv3](LICENSE) — 원본 저장소 [xorren/python-code-plagiarism-checker](https://github.com/xorren/python-code-plagiarism-checker)의 라이선스를 따릅니다.
This program comes WITHOUT ANY WARRANTY; see <https://www.gnu.org/licenses/> for details.
