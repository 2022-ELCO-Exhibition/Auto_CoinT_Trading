# Auto CoinT Trading

강화학습(A2C) 에이전트가 주가 차트를 보고 매수·매도·관망을 스스로 결정하도록 학습시키는 자동매매 실험입니다. 2022년 국민대학교 전자공학부 학술소모임 ELCO 전시회에 출품했습니다.

> **출처**
> 이 프로젝트는 Quantylab의 오픈소스 [RLTrader](https://github.com/quantylab/rltrader)(MIT License, Copyright (c) 2019 Quantylab)를 기반으로 합니다. 신경망, 학습 루프, 시각화 등 핵심 구조는 원본 코드이며, 이 저장소는 전시회 시연에 맞게 구성을 줄이고 설정을 바꾼 버전입니다. 원본 라이선스는 `CoinTrading/LICENSE`에 그대로 두었습니다.

> 학습과 연구를 위한 코드입니다. 실제 투자 판단의 근거로 쓰지 마세요.

## 동작 방식

```
일봉 데이터(CSV) ─▶ 전처리(비율 지표 15개) ─▶ 환경(Environment)
                                                  │ 관측
                                                  ▼
                          가치 신경망 ◀── 에이전트(Agent) ──▶ 정책 신경망
                          (행동의 가치)   매수 / 매도 / 관망   (행동 확률)
                                                  │
                                                  ▼
                              포트폴리오 가치 변화 ─▶ 보상 ─▶ A2C 학습
```

- **환경**: 종목의 일봉(시가·고가·저가·종가·거래량)을 하루씩 넘기며 관측값을 제공합니다.
- **에이전트**: 초기 자본금 1억 원으로 매수·매도·관망 중 하나를 고릅니다. 거래 수수료 0.015%와 거래세 0.25%를 반영합니다.
- **상태**: 차트에서 만든 지표 15개에 에이전트 상태 3개(주식 보유 비율, 현재 손익, 평균 매수 단가 대비 등락률)를 더합니다.
- **학습**: A2C(Advantage Actor-Critic)로 가치 신경망과 정책 신경망을 함께 학습합니다. 탐험 비율(epsilon)은 에포크가 진행될수록 줄어듭니다.

### 입력 지표 (v1)

| 구분 | 지표 |
|---|---|
| 가격 | 전일 종가 대비 시가·종가 비율, 종가 대비 고가·저가 비율 |
| 거래량 | 전일 거래량 대비 비율 |
| 이동평균 | 5·10·20·60·120일 이동평균 대비 종가 비율, 거래량 비율 |

## 원본과 달라진 점

원본 RLTrader와 파일을 비교해 확인한 내용입니다.

| 항목 | 원본 RLTrader | 이 저장소 |
|---|---|---|
| 강화학습 방법 | DQN, PG, AC, A2C, A3C | A2C만 사용 |
| 신경망 | DNN, LSTM, CNN | DNN 사용 (`num_steps = 1`) |
| 학습 데이터 버전 | v1 ~ v4 | v1만 사용 |
| 학습 에포크 | 1,000 | 100 |
| 최소 단일 매매 금액 | 10만 원 | 100만 원 |
| 패키지 경로 | `quantylab/rltrader` | `lab/trader` |
| 실행 스크립트 | 저장소 루트 | `seek/` 폴더로 이동 |

`environment.py`, `settings.py`, `utils.py`, `visualizer.py`, `networks/`는 원본과 같습니다.

## 폴더 구조

```
CoinTrading
├── main.py                  # 실행 진입점 (train / test / update / predict)
├── lab/trader
│   ├── environment.py       # 차트 데이터를 하루씩 제공하는 환경
│   ├── agent.py             # 매매 행동, 잔고·포트폴리오 관리
│   ├── learners.py          # 강화학습 루프 (A2C)
│   ├── data_manager.py      # CSV 로드와 지표 전처리
│   ├── visualizer.py        # 에포크별 학습 결과 그래프
│   └── networks/            # PyTorch / Keras 신경망
├── models/                  # 학습된 가치·정책 신경망 (종목 000270)
├── notebooks/               # 데이터 수집과 지표 계산 노트북 (원본 제공)
├── seek/                    # 실행 스크립트(.cmd)와 requirements
└── FileLoc, fileLocation/   # 학습 실행 기록 (파라미터)
```

## 실행

Python 3.9, PyTorch 1.10.1 기준입니다.

```bash
cd CoinTrading
pip install -r seek/requirements_pytorch.txt

# 학습
python main.py --mode train --name 000270 --stock_code 000270 \
    --rl_method a2c --net dnn --start_date 20180102 --end_date 20220504

# 학습한 모델로 다른 기간 테스트
python main.py --mode test --name 000270 --stock_code 000270 \
    --rl_method a2c --net dnn --start_date 20220505 --end_date 20221031
```

학습 데이터는 `CoinTrading/data/v1/<종목코드>.csv`에 있어야 합니다. 열 순서는 날짜, 시가, 고가, 저가, 종가, 거래량이고 헤더는 없습니다.

## 저장소에 들어 있는 실행 기록

| 종목 코드 | 기간 | 설정 |
|---|---|---|
| 000290 | 2018-01-02 ~ 2022-05-04 | A2C, DNN, lr 0.0001, 할인율 0.7, 자본금 1억 원 |
| 000660 | 1996-12-26 ~ 1997-01-09 | 위와 같음 |

`models/`에는 종목 000270으로 학습한 가치·정책 신경망이 들어 있습니다.

## 알려진 제약

- **학습 데이터가 없습니다.** `data/` 폴더가 저장소에 포함되지 않아 그대로는 실행되지 않습니다. 일봉 CSV를 직접 넣어야 합니다.
- **학습 결과 수치가 없습니다.** 로그 파일에는 실행 파라미터만 남아 있고, 에포크별 수익률이나 그래프는 저장소에 없습니다.
- `main.py`의 `os.environ[''] = ''` 줄은 운영체제에 따라 오류가 날 수 있습니다. 실행이 안 되면 이 줄을 지우세요.
- `seek/`의 `.cmd` 스크립트는 원본 그대로라서 이 저장소에서 지원하지 않는 옵션(`--ver v3`, `--net lstm`, `a3c`)을 씁니다. 위 실행 예시를 사용하세요.
- `agent.py`의 평균 매수 단가 계산식 한 줄이 원본과 다릅니다(`trading_unit` 곱이 빠짐). 의도한 변경인지 확인이 필요합니다.
- 이름은 CoinTrading이지만 코드는 국내 주식 종목 코드와 일봉 데이터를 기준으로 작성되어 있습니다.

## 라이선스

MIT License. 원저작자는 Quantylab입니다. 자세한 내용은 [`CoinTrading/LICENSE`](CoinTrading/LICENSE)를 참고하세요.
