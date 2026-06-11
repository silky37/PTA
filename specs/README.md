# PTA Development Specs

이 디렉토리는 PTA 서비스 개발 과정에서 코드, 데이터 생성기, evaluator, gateway policy가 직접 참조해야 하는 **개발 명세**를 둔다.

`docs/`가 조사·설계·근거 정리용 문서라면, `specs/`는 구현 시 고정 계약으로 취급할 항목을 관리한다.

## 문서 목록

| 파일 | 목적 |
|---|---|
| `services/01_service_input_contract.md` | v0.1 대상 서비스 5종, user input contract, service/domain/slice enum, hard negative 기준 |

## 작성 원칙

- 구현에서 enum, schema, validation rule로 옮길 수 있는 형태로 쓴다.
- 아직 논의 중인 항목은 `TBD` 또는 `pending`으로 명시한다.
- 조사 배경이나 긴 근거 설명은 `docs/`에 두고, 이곳에는 개발 판단에 필요한 확정 조건만 둔다.
- label set은 별도 config로 주입될 수 있게 하고, service contract에는 서비스·입력·slice 기준만 고정한다.
