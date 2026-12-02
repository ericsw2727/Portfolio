[← Portfolio](../../README.md) &nbsp; / &nbsp; [학습 노트](../README.md) &nbsp; / &nbsp; 00 교육과정

<p>
  <img src="../../assets/readme/strips/learning-foundations.svg" width="100%" alt="Learning note · 00 교육과정" />
</p>

# 크롤링: 받은 HTML과 브라우저가 그린 화면은 다르다

- 날짜: 2026-09-08 ~ 2026-09-09 (교육과정 실습)
- 환경·버전: Python 3.13, requests 2.32.3, BeautifulSoup 4.12.3, Chromium 156 (2026-12-02 재실행, 수업용 로컬 실습 서버)
- 참고 자료: 교육과정 크롤링 실습(requests·BeautifulSoup·Selenium)

## 학습 질문

같은 주소를 열었는데 requests로는 명언이 하나도 안 잡히고, 브라우저로 열면 보이는 이유는 무엇일까?

## 핵심 개념

- **requests**는 서버가 보낸 HTML 글자만 받습니다. 그 안의 JavaScript는 실행하지 않습니다.
- **브라우저(Selenium)**는 JavaScript까지 실행한 뒤의 화면(DOM)을 봅니다.
- 그래서 먼저 "원하는 내용이 받은 HTML 안에 있는가"를 확인하고, 없을 때만 브라우저 자동화를 씁니다. 브라우저는 느리고 무겁기 때문입니다.
- 여러 페이지는 페이지 번호를 짐작하지 않고 `li.next > a` 링크를 따라가며, 요청 사이에 `time.sleep`을 넣어 서버 부담을 줄입니다.

## 직접 실행한 예제

```python
import requests
from bs4 import BeautifulSoup

for url in ("http://localhost:8000/", "http://localhost:8000/js/"):
    soup = BeautifulSoup(requests.get(url).text, "html.parser")
    print(url, len(soup.select("div.quote")), len(soup.find_all("script")))
```

| 페이지 | requests로 찾은 `div.quote` | 브라우저에서 찾은 `div.quote` |
|---|---:|---:|
| `/` (서버가 HTML을 그려서 보냄) | 5 | 5 |
| `/js/` (JS가 화면을 그림) | **0** (`<script>` 1개, "불러오는 중..." 문구만 있음) | **3** |

## 헷갈렸던 부분

**한글이 깨진 것도 requests 때문이었습니다.** 실습 서버는 `Content-Type: text/html`만 보내고 문자 인코딩을 알려 주지 않습니다. 이때 requests는 `ISO-8859-1`로 해석해서 제목이 `JS ë ëë§...`처럼 깨집니다.

```python
r = requests.get("http://localhost:8000/js/")
r.encoding            # 'ISO-8859-1'
r.apparent_encoding   # 'utf-8'
r.encoding = r.apparent_encoding   # 이후 r.text 가 "JS 렌더링 명언"
```

**"CSS로는 부모로 올라갈 수 없다"는 말은 절반만 맞았습니다.** 수업 메모에는 '희망' 태그가 달린 명언의 저자를 찾으려면 XPath를 써야 한다고 적었습니다.

```text
//a[text()='희망']/ancestor::div[@class='quote']//small   → 키케로
```

다시 확인해 보니 지금 브라우저는 CSS `:has()`로 부모 쪽 조건도 걸 수 있었습니다(`div.quote:has(a.tag[href*="희망"]) small.author` → 키케로). 다만 CSS는 **글자 내용**으로 고를 수는 없어서, 이번에는 링크 주소에 태그 이름이 들어 있었기 때문에 가능했습니다. 글자로만 구분되는 경우는 여전히 XPath가 필요합니다.

## 프로젝트 적용

[SportsCompass](../../projects/sportscompass/case-study.md#사용-기술) 팀 서비스의 외부 연동에 requests·BeautifulSoup가 쓰였습니다. 제 담당은 수집이 아니라 정제·분석이었으므로, 이 노트는 그 도구의 기초를 익힌 기록입니다.

Selenium 자체는 이번에 다시 실행하지 않았고, 렌더링 결과는 Chromium 브라우저에서 같은 페이지를 열어 확인했습니다.

## 확인할 내용

- [ ] `robots.txt`와 요청 간격을 기준으로 수집 범위를 정하는 규칙 정리
- [ ] 브라우저 없이 JS 페이지가 부르는 데이터 주소(API)를 직접 찾는 방법

---

[← 학습 노트 목록](../README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
