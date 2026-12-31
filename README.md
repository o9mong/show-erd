# SHOW ERD

SHOW ERD는 SQL 학습과 데이터베이스 설계, 업무 편의를 돕기 위해 누구나 무료로 이용할 수 있도록 운영하는 비상업적 공개 서비스입니다. 광고, 유료 기능 및 기타 수익화는 운영하지 않습니다.

**서비스:** https://show-erd.vercel.app

## 주요 기능
- 테이블, 관계, 기본키·외래키·고유키·검사조건 등 ERD 표현
- SQL 가져오기 및 내보내기, 테이블 명세서 CSV 다운로드
- 설계 검사, 브라우저 로컬 저장, 반응형 화면 및 PWA 지원
- 서비스에서 테이블 생성 개수를 제한하지 않습니다. 실제 사용 가능 규모는 기기 성능과 브라우저 저장 공간에 따라 달라집니다.

## 소스 코드
[show-erd-source.zip](show-erd-source.zip)은 전체 소스입니다. 다운로드하고 압축을 푼 다음 프로젝트 폴더에서 Node.js와 npm으로 실행할 수 있습니다.

```bash
npm ci
npm run dev
```

배포용 빌드: `npm run build`

## 오픈소스 및 라이선스
[DrawDB](https://github.com/drawdb-io/drawdb)를 기반으로 수정한 프로젝트입니다. 원본 저작권 및 GNU AGPL-3.0 라이선스를 유지하며, SHOW ERD 수정분에도 같은 라이선스를 적용합니다. 비상업적 운영 방침은 서비스 운영에 관한 것으로, AGPL-3.0에 따른 소스 코드 이용 권리를 제한하지 않습니다.

- [라이선스](LICENSE)
- [저작권 및 출처](NOTICE)
- [수정 내역 및 서비스 안내](SHOW-ERD.md)
- [원본 커밋](UPSTREAM_COMMIT)

Copyright © 2026 Usagi (SHOW ERD modifications). Original and third-party copyright notices remain applicable.

문의: ax260929@gmail.com
