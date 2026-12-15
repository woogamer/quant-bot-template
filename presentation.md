# quant-bot-template 발표자료

## 프로젝트 소개

KIS(한국투자증권) 모의투자 자동매매 봇 템플릿입니다.
퀀트 스터디에서 각자 전략을 코드로 구현하고, 실제로 돌려볼 수 있도록 만들었습니다.

핵심 컨셉: **파일 하나(my_strategy.py)만 수정하면 나만의 자동매매 봇이 완성됩니다.**
API 연동, 주문 실행, 텔레그램 알림은 모두 구현되어 있습니다.

---

## 왜 만들었나?

### 수동 매매의 한계
매일 차트를 보고 판단하는 건 시간도 많이 들고, 감정에 휘둘리기 쉽습니다.
규칙 기반으로 자동화하면 일관된 매매가 가능합니다.

### 퀀트 학습 목적
데이터 기반 매매 전략을 직접 코드로 구현하고 검증하면서 퀀트를 배웁니다.
이론만 공부하는 것보다 직접 돌려보는 게 훨씬 효과적입니다.

### 안전한 모의투자
실제 돈이 아닌 KIS 모의투자 환경에서 안전하게 전략을 테스트합니다.

---

## 동작 흐름

봇이 실행되면 다음 과정이 10분마다 반복됩니다 (장 시간 09:00~15:30에만 동작):

1. **main.py 실행** → config.yaml 읽기 → KIS 인증 (자동)
2. **WATCHLIST 종목의 현재가 조회** → market_data로 전달
3. **계좌 잔고 조회** → account_data로 전달
4. **generate_signal(market_data, account_data) 호출** ← 여기가 우리가 작성하는 전략!
5. **반환된 시그널대로 매수/매도 주문 실행** → 텔레그램 알림 전송

---

## 프로젝트 구조

```
quant-bot-template/
├── my_strategy.py        ← 수정 가능 (이 파일만 수정!)
├── main.py               ← 수정 금지 (봇 실행 진입점)
├── config.template.yaml  ← 설정 템플릿
├── config.yaml           ← 내 설정 (git에 올라가지 않음)
├── requirements.txt
├── Dockerfile
├── compose.yaml
└── core/                 ← 수정 금지 (인프라 모듈)
    ├── kis_api.py        ← KIS API 래퍼 (토큰 자동 발급/갱신)
    ├── telegram_bot.py   ← 텔레그램 알림
    └── logger.py         ← 로깅
```

**수정 가능한 파일은 my_strategy.py 단 하나**입니다.
core/ 폴더와 main.py는 건드리지 않습니다.

---

## 입출력 데이터

### 입력 1: market_data (관심 종목의 현재가)

```python
{
    "005930": {"현재가": 71000, "전일대비": -500, "등락률": -0.70},
    "000660": {"현재가": 123000, "전일대비": 1000, "등락률": 0.82},
}
```

### 입력 2: account_data (계좌 잔고)

```python
{
    "예수금": 1000000,
    "보유종목": [
        {"종목코드": "005930", "종목명": "삼성전자", "수량": 10, "평균단가": 70000},
    ],
}
```

### 출력: 시그널 리스트

```python
[
    {
        "ticker": "005930",   # 종목코드 (6자리 문자열)
        "action": "BUY",      # "BUY" 또는 "SELL"
        "qty": 1,             # 주문 수량 (정수)
        "price": 0,           # 지정가 (0이면 시장가)
    },
]
```

매매할 게 없으면 빈 리스트 `[]`를 반환합니다.
price가 0이면 시장가 주문, 숫자를 넣으면 지정가 주문입니다.

---

## 현재 구현된 전략: 외국인 순매수

외국인이 사고 개인이 파는 종목을 따라 매수하는 전략입니다.

### 매수 조건 4가지

1. **외국인 순매수 > 0** — 외국인이 사고 있음
2. **개인 순매수 < 0** — 개인이 팔고 있음 (역발상)
3. **미보유 종목** — 이미 가진 종목은 스킵
4. **예수금 >= 현재가** — 살 돈이 있어야 매수 가능

KIS API의 투자자별 매매동향 데이터를 활용합니다.

### WATCHLIST (모니터링 종목)

```python
WATCHLIST = [
    "005930",  # 삼성전자
    "000660",  # SK하이닉스
    "035420",  # NAVER
    "005380",  # 현대차
    "051910",  # LG화학
]
```

여기에 등록된 종목만 모니터링됩니다.

---

## 전략 예시 모음

### 예시 1: 단순 지정가 매수

```python
# 삼성전자가 7만원 이하면 1주 시장가 매수
samsung = market_data.get("005930")
if samsung and samsung["현재가"] <= 70000:
    signals.append({"ticker": "005930", "action": "BUY", "qty": 1, "price": 0})
```

### 예시 2: 등락률 기반 매수 (역추세)

```python
# 전일 대비 3% 이상 하락한 종목 매수
for ticker, data in market_data.items():
    if data["등락률"] <= -3.0:
        signals.append({"ticker": ticker, "action": "BUY", "qty": 1, "price": 0})
```

### 예시 3: 수익률 기반 매도

```python
# 보유 종목이 평균단가 대비 10% 이상 수익이면 매도
for h in account_data["보유종목"]:
    ticker = h["종목코드"]
    current = market_data.get(ticker, {}).get("현재가", 0)
    if current > 0 and current >= h["평균단가"] * 1.10:
        signals.append({"ticker": ticker, "action": "SELL", "qty": h["수량"], "price": 0})
```

이 외에도 이동평균 돌파, RSI 과매도, 볼린저 밴드 등 다양한 전략을 generate_signal() 안에서 자유롭게 구현할 수 있습니다.

---

## Claude Code 연동

프로젝트 폴더에서 `claude`를 실행하면 슬래시 명령으로 도움을 받을 수 있습니다.

| 명령 | 설명 |
|------|------|
| `/setup` | 처음 시작할 때. API 키 발급부터 첫 실행까지 단계별 안내 |
| `/new-strategy` | 새 매매 전략 만들기. 원하는 전략을 말하면 코드로 구현 |
| `/check` | config.yaml과 환경이 제대로 설정되었는지 검증 |
| `/deploy` | 서버에 Docker로 봇 배포하기 |

예시: "삼성전자가 5일 이동평균선 아래로 내려가면 매수하고, 10% 수익이 나면 매도하는 전략으로 바꿔줘"라고 말하면 코드를 생성해줍니다.

---

## 시작하기 (5분)

### 사전 준비

- Python 3.10 이상
- KIS 모의투자 API 키 (API포탈에서 모의투자 신청 후 앱키 발급)
- Telegram Bot 토큰 (@BotFather에서 봇 생성)

### 설치 및 실행

```bash
# 1. 클론 및 설치
git clone https://github.com/woogamer/quant-bot-template.git
cd quant-bot-template
pip install -r requirements.txt
cp config.template.yaml config.yaml

# 2. config.yaml에 본인 정보 입력
#    - KIS 앱키, 시크릿키, 계좌번호
#    - 텔레그램 봇 토큰, chat_id

# 3. 실행
python main.py
```

텔레그램으로 시작 알림이 오면 성공입니다.

### 서버에서 24시간 돌리기

```bash
docker compose up -d --build     # 시작
docker compose logs -f           # 로그 확인
docker compose restart bot       # 전략 수정 후 재시작
docker compose down              # 중지
```

---

## 주의사항

- 이 봇은 **모의투자** 환경에서 동작합니다. 실제 돈은 안 나갑니다.
- config.yaml에는 API 키가 포함되어 있으므로 절대 GitHub에 올리지 마세요.
- 장 운영시간(09:00~15:30) 외에는 전략이 실행되지 않습니다.
- 실행 주기는 config.yaml의 bot.interval_minutes로 설정합니다 (기본 10분).
